# Polar Night Rotation

[![make.fun](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
[![rank](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/Hasanrdp/u-gentle-badger-68-polar-night-sol-c2a96242/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)
[![reward](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/Hasanrdp/u-gentle-badger-68-polar-night-sol-c2a96242/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242)

Entry for the make.fun bounty **Polar Night SOL Hourly Sprint**
(`u-gentle-badger-68-polar-night-sol-c2a96242`): a paper-trading bot on the
house hourly Solana bars template. Nothing trades for real.

## Strategy

The final window is three unseen UTC days with no warm-up, so the bot builds
history from bar zero and starts rotating as soon as twelve closes exist:

- Once a day, score each of the seven symbols by the mean per-hour log
  return over the 12/24-bar lookbacks that history already supports.
- Hold the top three at 24.5% of equity each, just under the 25% weight cap.
- When the median score drifts below about -0.1% per hour, hold only the
  single strongest symbol instead of three.
- Exits and trims go out on the rebalance bar; replacement buys go out one
  bar later, once the sale proceeds are cash.

The shape was chosen on cold-start 72-bar windows cut from the dev
recording and checked with the kit's own grader on the full dev window,
where it finished ahead of both the buy-and-hold and the house momentum
baselines. Faster rotation was tried first and discarded: the fees and
whipsaw cost more than the extra responsiveness earned.

## Layout

- `main.py` — the bot (Python 3.13, standard library only)
- `vendor/makefun_bars.py` — the kit's bars-replay shim, copied unchanged
- `LICENSE` — MIT
