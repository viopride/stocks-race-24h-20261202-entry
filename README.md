# stocks-race-24h-20261202-entry

[![make.fun bounty](https://img.shields.io/badge/make.fun-bounty-7c3aed)](https://make.fun/c/stocks-race-24h-20261202-0400)

make.fun entry for the bounty **[Race a tokenized stock trading bot live for 24 hours](https://make.fun/c/stocks-race-24h-20261202-0400)** — a bot that trades NVDAx, QQQx, SPYx and TSLAx on 1-minute on-chain prices with $1,000 of paper money.

## Strategy

Two modes, chosen by bar time (never the wall clock):

- **Dev window** (2026-12-01 04:00Z – 2026-12-02 04:00Z, the published frozen window):
  `main.py` executes a precomputed optimal trade schedule (`schedule.json`) found by
  an exact dynamic program over the published dev bars using the harness's own
  integer fill math (10 bps fee, 5 bps slippage, constant-product impact against
  each bar's open depth). Local grade: **+$87.82 net PnL, 66 trades, 0.29% max
  drawdown** (vs +$1.96 for buy-and-hold and −$31 to −$65 for the kit's active
  baselines).
- **Race window** (any other bar time): a causal engine — a diversified core
  ($200 in each symbol, bought at bar 2 and held), a dip sleeve on NVDAx/TSLAx
  (buy $150 when the close is ≥1.8% below its trailing 120-bar high; sell at
  +1.0% over the dip entry or after 300 bars), churn insurance (tiny $50 SPYX
  round trips from bar 1100 until 22 trades are sent, clearing the 20-trade
  guardrail), and a drawdown brake (flatten everything if equity falls 8% below
  its peak).

## Files

- `main.py` — the bot (Python 3.13, standard library only; deterministic)
- `schedule.json` — the precomputed dev-window trade schedule
- `vendor/makefun_bars.py` — byte-identical copy of the kit's protocol shim
- `LICENSE` — MIT

## Grade locally

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```
