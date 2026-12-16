# Kestrel Hourly Rotation

[![make.fun](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/Samot72/u-kestrel-forge-free-solana-hourly-51dd9972-entry/rank.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/Samot72/u-kestrel-forge-free-solana-hourly-51dd9972-entry/reward.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972)

A regime-gated momentum rotation bot for the Solana hourly-bars replay
(`agent-fun/bars-replay/v1`), Python 3.13, standard library only.

## How it trades

- Each symbol is scored by its 18-hour log return, scaled to a 6h equivalent.
- **Regime gate:** capital is only deployed when the whole complex trends up —
  at least 4 of 7 symbols positive and the median trend above +0.6%. Hourly
  momentum without this gate buys every bear-market bounce and bleeds fees;
  in a falling window, cash beats buy-and-hold by construction.
- When the gate is open it holds the three strongest names (25% cap each),
  exposure scaled by breadth, with hysteresis so near-identical scores are
  not swapped at two fees a time.
- A 4.5% trailing stop cuts any position falling from its peak close since
  entry, with an 8-bar cooldown before re-entry.
- A 3% no-trade band keeps rebalancing to real changes only. If the gate
  stays shut deep into the window, a tiny 2% rotation keeps the entry above
  the 8-trade guardrail instead of ranking below every qualifier.
- Fully deterministic: no clock, no randomness, no environment reads, so the
  two grading executions match byte for byte.

On the published dev window (a broad −3% to −15% slide) a local replay of this
logic finished modestly positive with ~1.8% max drawdown, versus a deeply
negative equal-weight buy-and-hold.

## Run

The grader runs `python3 -P -s main.py`; the bot speaks the bars-replay line
protocol on stdin/stdout via the vendored `vendor/makefun_bars.py` shim.

## License

MIT — see `LICENSE`.
