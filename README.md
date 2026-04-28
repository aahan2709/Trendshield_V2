# TrendShield_V2

A regime-aware, risk-managed equity trend-following strategy built on QuantConnect LEAN.

Trades the 30 Dow Jones stocks using multi-horizon momentum signals, filtered by a SPY regime filter, with a drawdown circuit breaker for downside protection.

---

## Strategy Overview

| Feature | Detail |
|---|---|
| Universe | 30 DJIA stocks (daily resolution) |
| Signal | Composite trend score across 20, 63, and 252-day SMAs, normalized by ATR |
| Regime Filter (M7) | SPY 200-day SMA — longs only in bull regime, shorts only in bear regime |
| Circuit Breaker (M5) | Flattens portfolio if drawdown hits -10% from peak, resumes next day |
| Position Sizing | Target 10% annualized portfolio volatility |
| Constraints | Max 10% per name, 150% gross exposure, 50% net exposure |
| Rebalance | Every 5 trading days with 5-day scale-in |
| Execution | Signal-strength tiered limit orders |

---

## Project Structure

```
main.py           — Algorithm entry point (TrendShield_V2)
config.py         — Signal parameters and team ID
signals/
  alpha.py        — Composite trend alpha model + SPY regime filter
risk/
  portfolio.py    — Target-vol portfolio construction + circuit breaker
execution/
  execution.py    — Signal-strength tiered execution model
core/
  math_utils.py   — Signal math, vol estimation, constraint utilities
loggers/          — CSV logging (signals, positions, trades, slippage)
models/           — Compatibility adapters for LEAN framework
shared/
  universe.py     — DJIA equity universe definition
```

---

## Setup

**Prerequisites**
- Python 3
- QuantConnect account + API credentials

**Install LEAN CLI**
```bash
python3 -m venv venv && source venv/bin/activate
pip install lean
lean login
```

---

## Running a Backtest

```bash
lean backtest "WOLFPACK_TREND_2026"
```

Set the date range in `main.py`:
```python
self.SetStartDate(YYYY, MM, DD)
self.SetEndDate(YYYY, MM, DD)
```

Results are saved to `backtests/` and the terminal prints:
- Final NAV
- Total Return
- Total Trades
- Calmar Ratio

---

## Key Parameters (`config.py`)

| Parameter | Value | Description |
|---|---|---|
| `ALPHA_SIGNAL_WEIGHTS` | (0.2, 0.5, 0.3) | Weight for 20/63/252-day SMA signals |
| `ALPHA_SIGNAL_TEMPERATURE` | 3.0 | tanh compression sharpness |
| `ALPHA_MIN_MAGNITUDE` | 0.05 | Minimum signal threshold to emit insight |

---

## Risk Controls

**Regime Filter** — SPY 200-day SMA gate in `signals/alpha.py`:
- SPY above SMA → only long signals allowed
- SPY below SMA → only short signals allowed

**Circuit Breaker** — 10% drawdown gate across `main.py` and `risk/portfolio.py`:
- `OnData()` tracks peak NAV and detects -10% drawdown
- Sets `drawdown_multiplier = 0.0` and passes it to the PCM
- PCM zeroes all target weights → portfolio goes flat
- Resets next day with fresh peak NAV reference
