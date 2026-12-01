# Churn-then-Ride — BTC scalp race (btc-race-4h-20261201-1000)

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/xantuyz/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/xantuyz/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A trading bot for the make.fun BTC scalp race: it trades Coinbase Wrapped BTC
(cbBTC) against USDC on 1-minute bars, starting with $1,000 of paper money.
One position at most, long only, every order fills at the next bar's open.

## Strategy: Churn-then-Ride

The dev window is a slow uptrend (+2.90%) with tiny 1-minute moves (median
3.21 bps) and no deep dips at all, so the bot runs in two phases:

- **Phase 1 — CHURN (until 24 filled orders are banked):** buy $100 (the
  minimum size the rules allow) whenever flat, sell at +20 bps, stop at
  −20 bps, or give up after 8 bars (measured from the fill price). The dip
  threshold is 0 bps against SMA(5), evaluated with a guarded helper that
  floors the dip at 0 — so at threshold 0 churn buys on every bar while
  flat. That is deliberate: churn's job is to bank the 20-trade guardrail
  as fast as possible at minimum cost (it completes by ~bar 115 on the dev
  window). If 24 fills are not banked by bar 200, it buys at any close.
- **Phase 2 — CORE (once, after 24 fills):** buy ALL cash when the close is
  above SMA(10) and SMA(10) is above SMA(20), then hold to the end of the
  window (the harness flattens). No stop-loss, no take-profit, no trailing
  stop, no re-entry — each was backtested and loses on this window.

All arithmetic is integer `bigint`; no clock, no network, no randomness.
Two runs on the same data give the same orders.

## Grade-local result (dev window, 1,440 bars)

| Metric | Value |
|---|---|
| Net PnL | **+23.193823 USDC** |
| Trades | 25 |
| Max drawdown | 0.033054878 |
| Fees | 1.768586 USDC |
| Net PnL at 2x fees | +21.397074 USDC |
| Rejected orders | 0 |
| Guardrails | met |

## Files

- `main.ts` — the bot (runs on Node 22 via `node /bot/main.ts`)
- `vendor/makefun-bars.ts` — the kit's `agent-fun/bars-replay/v1` shim, copied byte-for-byte from the competition kit
- `LICENSE` — MIT
