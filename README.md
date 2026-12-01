# BTC scalp race bot — btc-race-4h-20261201-1000

A bot that trades Coinbase Wrapped BTC (cbBTC) on 1-minute on-chain bars
from Orca Whirlpool on Solana, in the make.fun scalp-race format
(`agent-fun/bars-replay/v1`). Simulation only: $1,000 of paper money,
orders fill at the next bar's open, 4 bps fee + 2 bps slippage + price
impact. Node 22, standard library only.

## Strategy

Dip-buying with scale-in and staged exits, long only, max 1 open position:

- Track the highest close of the last 120 bars.
- First dip ≥ 40 bps below that high → buy $150.
- If the dip deepens to ≥ 60 bps while holding → buy another $150.
- Sell half the position at +90 bps vs cost basis, the rest at +150 bps,
  or sell everything at −30 bps.
- All decisions in integer (BigInt) arithmetic; no clock, no env, no
  randomness — fully deterministic.

## Dev-window results (kit harness, frozen 24h, 1,440 bars)

| metric | run 1 | run 2 |
|---|---|---|
| net PnL | **+$6.49** | **+$6.49** |
| trades | 50 | 50 |
| max drawdown | 0.78% | 0.78% |
| fees | $3.48 | $3.48 |
| return | +0.65% | +0.65% |
| win rate | 46.7% | 46.7% |
| constraints | compliant | compliant |
| action_log_sha256 | 6dd0249a340f51f6a775e195fce3229181ac81ac0059f90a8abd5a58df0370e4 | identical |
| result_sha256 | 470ab30af08576d89fa89870ee6f4c048eeb2f1a83719f0fea89199d93577646 | identical |

- **Dev gate: PASS** (net PnL +$6.49 > $0).
- **Determinism: PASS** — two grade-local runs byte-identical.
- House baselines on the same window: buy-and-hold +$25.32 (1 trade),
  momentum +$19.38 (1), hold-cash $0.00 (0, fails gate), ema-cross
  −$74.32 (56), rsi-bollinger −$13.57 (14), adx-momentum −$53.91 (28).
  This bot beats every baseline except buy-and-hold/momentum on PnL,
  while trading 50 times — the only entry-shaped result that is both
  profitable and active.

## Race outlook (honest)

The race guardrail needs ≥ 20 trades on the 4h race window. At the dev
rate (50 trades / 24h) this bot averages ~8 trades per 4h; its busiest
dev 4h block made 14. It clears 20 only if the race window is ~2.5x as
active as the dev average. The old bot's parameters (29 Nov) lose
−$42.30 on this window, so the re-tune was necessary, not optional.

## Files

- `main.ts` — bot (Node 22, erasable TS, stdlib only).
- `vendor/makefun-bars.ts` — byte-identical kit SDK shim.
- `README.md`, `LICENSE` (MIT), `STATUS.md`.
- Dev tooling (exact-fill Python backtester + grid searches) lives in
  `~/workspace/makefun/btc-race-bot-02-dev/` and is NOT part of the entry.

[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![Rank](https://make.fun/badge/btc-race-4h-20261201-1000/forfito10/btc-race-bot-02/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![Reward](https://make.fun/badge/btc-race-4h-20261201-1000/forfito10/btc-race-bot-02/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
