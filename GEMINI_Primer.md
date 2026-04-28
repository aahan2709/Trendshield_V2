# WolfpackTrend LLM Primer

You are helping me, an NC State Financial Math masters student, modify a systematic trend-following equity strategy called **WolfpackTrend**. The strategy is built on **QuantConnect's LEAN engine** and written in Python. I will be making a specific modification to the codebase and backtesting it on QuantConnect's cloud platform.

Your job is to help me understand the code, plan my changes, write correct QuantConnect-compatible Python, and interpret my backtest results. Always preserve the existing CSV logging functionality — the strategy writes detailed data to ObjectStore that research notebooks depend on.

---

### What is LEAN / QuantConnect?

- **LEAN** is an open-source algorithmic trading engine: https://github.com/QuantConnect/Lean
- **QuantConnect** (https://www.quantconnect.com) hosts LEAN in the cloud with free backtesting and market data
- Algorithms inherit from `QCAlgorithm` and use a framework of pluggable models: Alpha (signals), Portfolio Construction (sizing), Execution (order placement), and Risk Management
- The standard import is `from AlgorithmImports import *`
- **LEAN CLI** is a command-line tool for pushing local code to QuantConnect cloud and running backtests
- API reference: https://www.quantconnect.com/docs/v2/writing-algorithms/api-reference

---

### Strategy Overview

WolfpackTrend is a **long/short trend-following strategy** on a static universe of 30 DOW stocks. It:

1. **Generates signals** using 3 Simple Moving Averages (20/63/252 day) measuring price distance from each SMA, normalized by ATR(14)
2. **Sizes positions** to target 10% annualized portfolio volatility
3. **Scales into positions** over 5 trading days (not all at once)
4. **Executes with tiered limit orders** — stronger signals get tighter limits, weaker signals get wider limits
5. **Logs everything** to ObjectStore CSVs for post-backtest analysis in Jupyter notebooks

---

### Code Architecture (Atomic Structure)

The code follows a layered "atomic structure" pattern. Lower layers never import from higher layers.

```
COMPOSITION ROOT (main.py)
    ↓ wires together
ORGANISMS (signals/, risk/, execution/, loggers/)
    ↓ use
MOLECULES (core/math_utils.py, core/formatting.py)
    ↓ use
ATOMS (config.py, core/data_types.py, shared/universe.py)
```

**File map:**

```
WolfpackTrend 1/
├── main.py                  # Entry point. QCAlgorithm subclass. Wires all models together.
├── config.py                # TEAM_ID, signal weights, temperature, min magnitude
├── shared/
│   └── universe.py          # EQUITY_UNIVERSE list (30 DOW tickers)
├── signals/
│   ├── alpha.py             # CompositeTrendAlphaModel — generates Insight objects
│   └── trend.py             # Trend calculation helpers
├── risk/
│   ├── portfolio.py         # TargetVolPortfolioConstructionModel — sizes positions (MAIN LOGIC)
│   ├── constraints.py       # Re-export of constraint functions from core/math_utils.py
│   ├── scaling.py           # Re-export of scaling functions from core/math_utils.py
│   └── vol_estimator.py     # Rolling volatility estimation
├── execution/
│   ├── execution.py         # SignalStrengthExecutionModel — places orders AND cancels stale orders (MAIN LOGIC)
│   ├── cancellation.py      # Small helper: should_cancel_signal_aware / should_cancel_legacy decision functions
│   └── pricing.py           # Re-export of compute_limit_price from core/math_utils.py
├── loggers/
│   ├── portfolio_logger.py  # Main logger orchestrator
│   ├── csv_writer.py        # CSV buffer utility
│   └── (other loggers)      # order_event, position, signal, slippage, snapshot, target
├── core/
│   ├── math_utils.py        # Pure functions: signal math, vol estimation, constraints
│   ├── data_types.py        # Shared data structures
│   ├── formatting.py        # Output formatting helpers
│   └── universe.py          # Universe re-export
├── models/
│   └── __init__.py          # Re-exports for LEAN framework compatibility
├── templates/
│   └── strategy_config.py   # Template configuration
├── research/                # Jupyter notebooks for analyzing backtest results
└── docs/                    # Documentation
```

---

### Signal Generation (Alpha Model) — `signals/alpha.py`

The alpha model computes a composite trend score for each stock:

**Step 1: ATR-normalized distances**
```
dist_short  = (price - SMA_20)  / ATR_14
dist_medium = (price - SMA_63)  / ATR_14
dist_long   = (price - SMA_252) / ATR_14
```

**Step 2: Direction agreement filter**
- All three distances must be the same sign (all positive = bullish, all negative = bearish)
- Mixed signals → no trade for that stock

**Step 3: Weighted composite score + tanh activation**
```python
score = 0.2 * dist_short + 0.5 * dist_medium + 0.3 * dist_long
magnitude = tanh(score / 3.0)  # bounded to (-1, +1)
```

**Step 4: Minimum threshold**
- If `|magnitude| < 0.05`, the signal is discarded

**Rebalance cadence:**
- Fresh signals computed every 5 trading days
- On non-rebalance days, cached signals are re-emitted daily to drive the scaling pipeline

The pure signal math lives in `core/math_utils.py:compute_composite_signal()`:
```python
def compute_composite_signal(price, sma_short, sma_medium, sma_long, atr_value,
                              weights, temperature, min_magnitude):
    atr_clamped = max(atr_value, 1e-8)
    dist_short = (price - sma_short) / atr_clamped
    dist_medium = (price - sma_medium) / atr_clamped
    dist_long = (price - sma_long) / atr_clamped

    all_positive = (dist_short > 0 and dist_medium > 0 and dist_long > 0)
    all_negative = (dist_short < 0 and dist_medium < 0 and dist_long < 0)
    if not (all_positive or all_negative):
        return None

    w_short, w_medium, w_long = weights
    score = w_short * dist_short + w_medium * dist_medium + w_long * dist_long
    mag = math.tanh(score / temperature)

    if abs(mag) < min_magnitude:
        return None
    return mag
```

---

### Portfolio Construction — `risk/portfolio.py`

**Volatility targeting:**
- Targets 10% annualized portfolio volatility
- Uses diagonal approximation: `port_vol = sqrt(sum(w_i^2 * var_i)) * sqrt(252)`
- 63-day rolling returns for variance estimation

**Position scaling (5 trading days):**

| Signal Strength | Scaling Curve | Day 1 Fraction |
|-----------------|---------------|----------------|
| Strong (>= 0.7)  | Front-loaded (sqrt) | ~45% |
| Moderate (0.3-0.7) | Mild front-load | ~30% |
| Weak (< 0.3) | Linear | 20% |

**Exposure constraints (applied in this order):**
1. Per-name cap: each weight clipped to [-10%, +10%]
2. Gross exposure cap: if sum(|w_i|) > 150%, scale all down
3. Net exposure cap: if |sum(w_i)| > 50%, scale all down

---

### Execution Model — `execution/execution.py`

| Tier | Signal Threshold | Order Type | Offset |
|------|-----------------|------------|--------|
| Strong | >= 0.70 | Limit at market price | 0.0% |
| Moderate | >= 0.30 | Limit with offset | 0.5% |
| Weak | < 0.30 | Limit with offset | 1.5% |
| Exit | any | Market order | n/a |

**Offset is side-aware:** Buy limit = `price * (1 - offset)` (below market to get a better fill). Sell limit = `price * (1 + offset)` (above market). See `core/math_utils.py:compute_limit_price()`.

Stale limit orders are cancelled when they belong to a previous rebalance cycle (identified by `week_id` tag).

---

### Key Parameters — `config.py`

```python
TEAM_ID = "production"                    # ObjectStore namespace (change to your team name)
ALPHA_SIGNAL_WEIGHTS = (0.2, 0.5, 0.3)   # short / medium / long horizon weights
ALPHA_SIGNAL_TEMPERATURE = 3.0            # tanh divisor
ALPHA_MIN_MAGNITUDE = 0.05               # minimum signal to trade
```

**Constructor parameters in `main.py`:**
- `target_vol_annual=0.10` — portfolio vol target
- `max_gross=1.50` — max gross exposure
- `max_net=0.50` — max net exposure
- `max_weight=0.10` — max per-name weight
- `scaling_days=5` — days to scale into position
- `rebalance_interval_trading_days=5` — signal recalculation frequency
- `rebalance_dead_band=0.015` — tolerance before rebalancing
- SMA periods: `short_period=20, medium_period=63, long_period=252`
- ATR period: `atr_period=14`
- Execution thresholds: `strong_threshold=0.70, moderate_threshold=0.30`

**Backtest defaults:** 2022-01-01 to 2024-01-01, $100k starting cash, 252-day warmup, SPY benchmark, zero commissions.

---

### ObjectStore CSV Logging (DO NOT BREAK)

The strategy writes 7 CSV files to ObjectStore at the end of each backtest. Research notebooks read these files. **Always preserve this logging functionality when modifying code.**

| File | Content |
|------|---------|
| `<TEAM_ID>/daily_snapshots.csv` | Daily NAV, exposures, PnL, estimated vol |
| `<TEAM_ID>/positions.csv` | Per-symbol daily position snapshots |
| `<TEAM_ID>/signals.csv` | Alpha signals with indicator values |
| `<TEAM_ID>/slippage.csv` | Per-fill slippage measurement |
| `<TEAM_ID>/trades.csv` | Realized P&L from closed positions |
| `<TEAM_ID>/targets.csv` | Daily per-symbol scaling target state |
| `<TEAM_ID>/order_events.csv` | Full order lifecycle events |

The logging is orchestrated by `loggers/portfolio_logger.py`, a facade that delegates to focused sub-loggers (`snapshot_logger.py`, `position_logger.py`, `signal_logger.py`, `slippage_logger.py`, `order_event_logger.py`, `target_logger.py`).

**Who calls what:**
- **`main.py`** calls `logger.log_daily()` (which internally logs snapshots, positions, targets, and trades), `logger.log_order_event()`, `logger.log_slippage()`, and `logger.save_to_objectstore()`
- **`signals/alpha.py`** calls `logger.log_signal()` directly after computing each signal
- **Target and trade rows** are produced inside the logger facade: `target_logger.py` pulls state from the PCM via `pcm.get_daily_target_state()`, and `position_logger.py` detects closed positions to generate trade rows

The `save_to_objectstore()` call in `main.py:OnEndOfAlgorithm()` writes all buffered data at the end of the backtest.

**Important:** When you add new features, make sure all logger calls across these files still work. If your change adds new data worth logging, extend the existing logger rather than replacing it.

---

### The Stock Universe — `shared/universe.py`

```python
EQUITY_UNIVERSE = [
    "AAPL", "AMGN", "AXP", "BA", "CAT", "CRM",
    "CSCO", "CVX", "DIS", "DOW", "GS", "HD",
    "HON", "IBM", "INTC", "JNJ", "JPM", "KO",
    "MCD", "MMM", "MRK", "MSFT", "NKE", "PG",
    "TRV", "UNH", "V", "VZ", "WBA", "WMT",
]
```

This is a static 30-stock training universe based on a legacy snapshot of the Dow Jones Industrial Average. Some tickers (e.g., WBA, INTC, DOW) have since been replaced in the actual DJIA index, but the list is kept fixed for backtesting consistency.

---

### Workflow: How to Backtest Changes

```bash
# 1. Change your TEAM_ID in config.py to your team name (e.g., "team_3")
# 2. Make your code changes
# 3. Activate your environment (adjust the path to wherever your QuantConnect workspace lives):
cd <your-quantconnect-workspace>
source venv/bin/activate
cd MyProjects
# 4. Syntax-check before pushing:
python -m py_compile main.py
# 5. Push to QuantConnect cloud and run backtest:
lean cloud push --project "<YourProjectName>" --force
lean cloud backtest "<YourProjectName>" --name "Description of change"
# 6. View results via the URL in the output
# 7. Run research notebooks to analyze ObjectStore data
```

---

### Pure Functions in `core/math_utils.py`

These are the core math functions. They take plain inputs and return plain outputs (no QuantConnect objects):

- `compute_composite_signal(price, sma_short, sma_medium, sma_long, atr_value, weights, temperature, min_magnitude)` → float or None
- `build_scaling_schedule(scaling_days, front_load_factor)` → list of cumulative fractions
- `estimate_portfolio_vol(weights, rolling_returns_lists, min_obs)` → float or None
- `apply_per_name_cap(weights, max_weight)` → dict
- `apply_gross_cap(weights, max_gross)` → dict
- `apply_net_cap(weights, max_net)` → dict
- `compute_limit_price(price, quantity, offset_pct, tick_size)` → float

---

### Rules for Making Changes

1. **Respect layer boundaries** — atoms don't import from organisms, molecules don't import from the composition root
2. **Parameters live in two places** — `config.py` holds shared signal parameters (weights, temperature, min magnitude, TEAM_ID) that are imported by multiple files. Constructor arguments in `main.py` hold model-specific tunables (vol target, exposure caps, scaling days, SMA periods, execution thresholds). Check both when modifying behavior.
3. **Don't break the logging** — the CSV pipeline must continue working
4. **Don't change ObjectStore keys** — notebooks depend on the exact key names
5. **Test with `python -m py_compile <file>.py`** before pushing to catch syntax errors
6. **Change `TEAM_ID`** in `config.py` to your team name so your data doesn't overwrite others'

---

### Presentation Guidelines

For your project presentation, include:

1. **Hypothesis**: What do you expect to happen and why?
2. **Implementation**: What code did you change? (show key diffs)
3. **Results**: Side-by-side performance table (baseline vs. modified)
   - Total Return, Sharpe Ratio, Sortino Ratio, Calmar Ratio, Max Drawdown
4. **Analysis**: Did the results match your hypothesis? What did you learn?
5. **Limitations**: What are the caveats or risks of your approach?

---

### How to Ask Me for Help

When asking me to help with code changes, please:

1. **Tell me which project you're working on** (e.g., "E3 — Adjust Signal Temperature" or "M5 — Drawdown Circuit Breaker")
2. **Paste the current contents of any file you want me to modify** — I don't have access to your files, so I need to see the code
3. **Tell me what you've tried** if something isn't working
4. **Paste error messages or backtest logs** if you're debugging

I will write QuantConnect-compatible Python that fits into the existing architecture and preserves the CSV logging.

---

### Scope Rule

I am working on **one project idea at a time** from a provided project list. Each project has an ID (e.g., "E3", "M5", "H2"), a description, specific files to modify, and suggested research notebooks. I will paste my project description when I start. When I tell you my project, please:
1. List the files that need to change before writing any code
2. Keep changes to the smallest viable diff — don't refactor unrelated code
3. If I ask about a second project, confirm I'm switching before mixing changes


