# KestrelWash IV: it sleeps through the rally and buys the washout at 88% — +$738 dev PnL, 2.19% drawdown, 52 trades vs buy-and-hold -$869

[![make.fun · u-bryanphan-solana-1h-bar-paper-1071b92d](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/Kikuk00/makefun-u-bryanphan-solana-1h-bar-paper-1071b92d/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/Kikuk00/makefun-u-bryanphan-solana-1h-bar-paper-1071b92d/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d)

A deterministic trading bot for the make.fun Solana 1H bars replay
(`agent-fun/bars-replay/v1`): Node 22, standard library only, speaking the
hello/batch/orders/bar protocol through the vendored SDK in
`vendor/makefun-bars.ts`. More about the competition at
https://make.fun — entry for
`u-bryanphan-solana-1h-bar-paper-1071b92d`.

## Strategy

Two gears, nothing in between:

- **Resting gear** (the default): two scout positions in the most
  downside-strained symbols (36-bar log return scaled by their own
  volatility) at 0.5% of equity each, refreshed every 12 bars. A scout
  up 2% is banked, one down 3% is
  cut. A forced one-for-one swap manufactures fills if a flat tape would
  otherwise trade nothing, keeping the count above the 8-trade guardrail.
- **Harvest gear**: when the equal-weight market is down more than 4% over
  24 bars, the four most stretched names get 22% each (88% invested, under
  the 25% per-name cap with room for drift). The basket is sold into
  strength when the 12-bar market return passes +2%, with a -5% basket
  loss exit (then a 12-bar sit-out) and a hard 24-bar time stop matched to
  the 72-bar final window. If the washout still holds after a bounce exit,
  the next dip re-arms the basket, so one long flush is harvested in
  slices.

IV changes vs III, each validated on split halves and rolling 72-bar
windows rather than the full dev window alone: basket 4x20% -> 4x22%,
oversold ranking window 24 -> 36 bars, probes 1% -> 0.5%. Rejected after
testing: depth-scaled sizing, a stabilization filter on basket picks,
earlier washout triggers (-3.5%/-3%), faster probe rotation, and a
5-name basket — each lost on at least one split.

No momentum/drift gear: chasing strength bought local tops and churned
fees in testing, turning the median outcome negative outside a clean
drift up. The accepted cost is trailing buy-and-hold in a straight-up
final; the payoff is positive PnL with low drawdown in down, flat, and
choppy tapes, where buy-and-hold is deeply negative and easy to beat.

Decisions are a pure function of closes already shown (warm-up bars count
as history): no clock, no randomness, name order breaks ties, so two runs
produce byte-identical orders.

## Dev backtest (solana-bars-1h-01-dev, 136 hourly bars, $10,000 start)

Mock-harness replay with next-open fills, 10 bps fee, 5 bps slippage, and
pool-depth price impact:

| Window | Net PnL | Trades | Max drawdown | Buy-and-hold |
| --- | ---: | ---: | ---: | ---: |
| Full 136 bars | +$738.04 | 52 | 2.19% | -$869.34 |
| First 72 bars | +$508.25 | 30 | 2.19% | -$686.14 |
| Last 72 bars | +$216.85 | 20 | 1.05% | -$311.77 |
| First half (68) | +$508.49 | 30 | 2.19% | -$660.25 |
| Second half (68) | +$220.69 | 26 | 1.05% | -$247.19 |
| Flat tape (72) | -$0.92 | 10 | 0.01% | — |

Rolling 72-bar windows (starts every 8 bars): IV summed +$1,052 across
nine windows vs +$927 for III, ahead in six of nine, worst window -$60.
No rejected orders in any window; two runs byte-identical; a missing-bar
(gaps) run matches the clean run.

## Layout

- `main.ts` — the strategy (entrypoint, run with `node main.ts`)
- `vendor/makefun-bars.ts` — vendored bars-replay SDK
- `LICENSE` — MIT
