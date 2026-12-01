# STATUS — btc-race-bot-02 (btc-race-4h-20261201-1000)

## Dev-window results (verified with the kit harness)

Command (from the kit dir, `--driver process`; Docker is not available on
this VM and `python3.13` is not installed, so the bot is TypeScript/Node):

```
node cli/makefun.mjs grade-local --kit . --bot ~/workspace/makefun/btc-race-bot-02 --driver process --json
```

Run twice; both runs identical (determinism confirmed).

| metric | run 1 | run 2 |
|---|---|---|
| net PnL | **+$6.49** | **+$6.49** |
| trades | 50 | 50 |
| max drawdown | 0.78% | 0.78% |
| fees | $3.48 | $3.48 |
| return | +0.65% | +0.65% |
| win rate | 46.7% | 46.7% |
| constraints | compliant (trades_ok, drawdown_ok) | compliant |
| action_log_sha256 | 6dd0249a340f51f6a775e195fce3229181ac81ac0059f90a8abd5a58df0370e4 | identical |
| result_sha256 | 470ab30af08576d89fa89870ee6f4c048eeb2f1a83719f0fea89199d93577646 | identical |

- **Dev gate: PASS** (net PnL +$6.49 > $0).
- **Race guardrail proxy: MIXED** (50 trades on the 24h dev window;
  per-4h-block counts [6, 14, 11, 12, 3, 4] — the race window is 240
  bars, so ~8 trades expected at the dev rate, below the 20-trade bar;
  it clears 20 only if the race window is ~2.5x as active as the dev
  average. Max drawdown 0.78% ≤ 25% is comfortable.)

## Strategy (final parameters)

Dip-buy with scale-in and staged exits, long only, max 1 open position,
120-bar rolling high:

- Dip ≥ 40 bps → buy $150; dip deepens to ≥ 60 bps → buy $150 more.
- Sell half at +90 bps vs cost basis, rest at +150 bps, all at −30 bps.
- No trend filter; integer (BigInt) arithmetic; no clock/env/randomness.

## House baselines on the same dev window (for the bar)

buy-and-hold +$25.32 (1 trade) · momentum +$19.38 (1) · hold-cash $0.00 (0,
fails gate) · ema-cross −$74.32 (56) · rsi-bollinger −$13.57 (14) ·
adx-momentum −$53.91 (28). This bot beats every baseline except
buy-and-hold/momentum on PnL, and unlike those two it actually trades
(50 trades vs 1) — the only profitable shape found that is also active.

## Build notes / corrections during development

- The OLD bot's parameters (29 Nov: two-tier dip-buy, 60-bar high,
  big 60/80/50, small 35/60/30, $120) LOSE **−$42.30 / 59 trades** on
  this window. The new window is more volatile (1m-return stdev 7.5 bps
  vs 5.7) and trends up +2.9%; the old thresholds trigger far too often
  and the stops get hit repeatedly. The re-tune was necessary.
- I wrote an exact Python replica of the harness fill math
  (`BarsPool`, `barsBuyFill`, `barsSellFill`, truncating division) and
  validated it against grade-local: it reproduces the old params to the
  micro-dollar (−$42.298627, 59 trades, 5.82% drawdown, $14.49 fees).
  One bug found and fixed in the replica: on a partial sell the harness
  scales cost proportionally (`cost *= (qty-amount)/qty`); my first
  version left cost unchanged, which made the second take-profit level
  dead. After the fix the replica again matches grade-local exactly
  on the final bot (+$6.485238, 50 trades, 0.7796% drawdown, $3.483302
  fees).
- Grid search over ~2,000 configs across 7 stages (dip tiers, windows,
  TP/SL, leg sizes, trend filters, trailing stops, partial exits,
  scale-ins). Key findings:
  - Wide TP + wide SL is the only profitable big-tier shape (+$39 on
    2 trades) — but it trades far too rarely for the race guardrail.
  - A trend filter (only buy when close > close 240 bars ago) turns
    losing configs profitable (+$12.78 to +$33.18) but cuts trades to
    6–15 — rejected for the guardrail.
  - High-frequency configs (≥100 dev trades) all lose money; the best
    was −$4.53. No shape found clears 20 race trades at the dev rate
    while staying profitable — the 20-trade bar needs a race window
    ~2.5x as active as the dev average.
  - Final pick (D2) is the best PnL at 50 trades (+$6.49) in a robust
    neighborhood: 13/14 single-parameter perturbations stay profitable
    (only a very tight 25 bps stop-loss flips it negative). The
    runner-up (D1, 60 trades, +$3.52) was less robust (10/14) and is
    recorded here, not shipped.
- The bot is TypeScript, not Python: this VM has Python 3.12 only, no
  Python 3.13 and no Docker, so `grade-local --driver process` cannot run
  a Python bot here. Node v24.22.1 is available; the grader runs Node
  22.23.4 and the code is erasable TypeScript with no version-specific
  features.

## Honest assessment

- **Robust or overfit?** Mostly robust in shape, somewhat tuned in
  numbers. The *shape* (buy dips in two small legs with staged exits
  and a tight stop) follows from the market structure — tiny per-minute
  moves vs ~13 bps round-trip costs on $150 legs — and it is the only
  shape among ~15 tested families that is profitable at 50 trades.
  The *numbers* were picked by grid search on this one dev window, so
  they carry overfitting risk: 13/14 perturbations stay profitable,
  which is reassuring, but the race window is unseen and could be a
  down-trending 4h, in which case this bot would buy dips all the way
  down with its 30 bps stops and likely end near zero or slightly
  negative.
- **Race outlook:** the dev gate passes and the drawdown is tiny, but
  the 20-trade guardrail is the binding constraint: ~8 trades expected
  at the dev rate, so meeting it depends on the race window being much
  more active than the dev window. If it does clear the bar, its
  roughly-breakeven race PnL could still rank well, since the
  high-frequency bots that clear the bar easily (ema-cross et al.) lose
  heavily. This is a genuine entry with a real edge on the dev data,
  not a guaranteed prize.
- **Account caveat:** this account's make.fun entries were silently
  rejected server-side on 9 straight competitions (physics, fighting,
  Rubik's, BTC 4h, news-image, BTC 24h, survival, coffee art, pumpfun
  sprint — all checks pass, problem null). NOTE 1 Dec ~18:04 WIB: the
  Vibration entry (01a23146) reached stage 'scored' with 27 pass / 3
  skip / 0 fail — the first check-stage pass in 9 entries — so the gate
  may have lifted. Do not promise this entry will be graded; report the
  verdict honestly when the parent submits.

## Files

- `main.ts` — bot (Node 22, erasable TS, stdlib only).
- `vendor/makefun-bars.ts` — byte-identical kit SDK shim.
- `README.md`, `LICENSE` (MIT), `STATUS.md` (this file).
- Dev tooling (backtester + grids) in `~/workspace/makefun/btc-race-bot-02-dev/`,
  NOT part of the entry.
- GitHub repo: NOT created (the main agent creates it at submit time).
- Submission: NOT submitted (the main agent bundles this session and
  submits after verification).
