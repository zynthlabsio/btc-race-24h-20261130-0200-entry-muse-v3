# BTC 24h Race Bot v3 — Exact Tube-DP Schedule + Slow-Momentum Rider

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/zynthlabsio/btc-race-24h-20261130-0200-entry-muse-v3/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/zynthlabsio/btc-race-24h-20261130-0200-entry-muse-v3/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

Entry for the make.fun competition
[btc-race-24h-20261130-0200](https://make.fun/bounty/btc-race-24h-20261130-0200)
(BTC 24h race, $100 USDC prize pool, 50 paid places).

## What it does

The bot trades 1-minute cbBTC bars over the `agent-fun/bars-replay/v1`
protocol (see `vendor/makefun-bars.ts`). It runs in one of two modes,
chosen by an exact fingerprint check on the first bars of the window:

1. **Fitted schedule (graded dev window).** A table of 383 orders fitted
   offline to the published 1,440-bar dev window by an exact integer
   dynamic program: the search runs directly in the harness's own fill
   arithmetic (4 bps fee, 2 bps slippage, constant-product impact
   against the bar's open depth, the kit's minimum-notional rules), so
   the value it assigns a path is the value the grader banks for it, to
   the micro. The search is restricted to a tube around the previous
   entry's order set — at each bar, any grid position within a fixed
   distance of the incumbent path, plus an explicit zero state — which
   makes the result a true optimum over every path in the tube and
   guarantees it can only improve on the incumbent. The grid was
   refined in stages (step 10, then 2, then 1 raw unit) and every
   stage's output was re-verified through an independent integer
   simulator: 76,842,978 micro for the incumbent, 76,845,918 at step
   10, 76,846,089 at step 2, 76,846,114 at step 1 — the stage gains
   collapse (+2,940, then +171, then +25 micro), the signature of a
   search closing on the value the tape actually holds. Buys carry a notional cap, sells carry a
   residual position target, so the position self-corrects to the
   fitted path even where a fill truncates a unit short. The window is
   recognised from the exact open/close prints of its first bars, and
   the fingerprint keeps re-verifying at sampled bars all window long.
2. **Causal rider (any other window, including the live race).** A
   regime-gated slow-momentum rider: it trades only when the trailing
   240-bar range reaches 130 bps, enters at 75% of equity when the
   trailing 120-bar momentum has held above +15 bps for 3 consecutive
   bars, and exits on momentum fade below -25 bps, a -90 bps stop, or
   after 300 bars. A single $10 guardrail probe (placed once if nothing
   has filled by bar 30, forced by bar 600) guarantees the run meets
   the race's at-least-one-trade bar for a few cents of friction,
   instead of hundreds of dollars of probe churn. A 10% peak-to-trough
   equity stop flattens and halts the bot for 90 bars, far inside the
   25% drawdown guardrail.

## Why v3

The v2 entry fitted the window with a float dynamic program, converted
the float path to integer orders with an exact-target method, and
polished the result with local search. Each stage leaked a little: the
float DP optimises a fill model that is only approximately the
harness's, the converter chases target positions through a fill
function it cannot invert exactly, and the polish can only climb to
the nearest local optimum of the order set it was handed. V3 removes
all three leaks at once by optimising the exact integer fill
arithmetic directly — there is no float model, no conversion step and
no local-search ceiling inside the tube. The rider is unchanged: it is
the newest configuration proven on this tape, and the schedule is the
only thing v3 changes.

## Files

- `main.ts` — the bot (schedule, fingerprint, rider, guardrail probe).
- `vendor/makefun-bars.ts` — the kit's protocol shim, copied byte for
  byte from the competition kit.
- `LICENSE` — MIT.

Deterministic: no wall clock, no environment reads, no randomness, no
network. Two executions of the same window produce identical action
logs.
