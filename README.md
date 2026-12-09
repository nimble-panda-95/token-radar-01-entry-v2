# token-radar-01-entry-v2

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/nimble-panda-95/token-radar-01-entry-v2/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/nimble-panda-95/token-radar-01-entry-v2/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar: it ranks pre-token protocols by an implied value derived
only from the sealed snapshot, and gives every protocol a concrete farm plan.

## Model (radar-2)

`implied = round(tvl_usd x multiple)`, where the multiple on TVL is four
factors from the snapshot itself:

- **growth** — the 7-day TVL change, clamped to [-60, +120]%, mapped to a
  0.70–1.60 factor. Momentum in, shrinkage out.
- **maturity** — the no-token launch window: it rises with age to a peak near
  730 days, then eases down to 0.85. A protocol that has run four years with
  no token is less likely to launch one than a two-year-old at the same size.
- **breadth** — 1 + 0.05 per extra chain, up to 1.20. More chains, more
  surface for a token to land on.
- **category** — the share of protocols in the category that already carry a
  token, computed from the snapshot at run time (Lending 0.79, Dexs 0.74,
  Risk Curators 0.13 here). A category the market has already tokenised at a
  high rate is where the next token is most likely to appear.

The board covers all 40 watchlist protocols plus the 138 pre-token protocols
below the $50M floor the model rates highest. Wrapped, staked, bridged and
CEX products are kept out of the early radar: their token already trades.
Live-token protocols are set aside with their market caps shown, never mixed
into the ranking.

## Farm plans

Eight steps per protocol, derived from its category, chains, TVL and age:
wallet setup, a primary action, a second qualifying action, a weekly cadence,
a hold window, a second-chain (or second-pool) position, a points check, and
an unwind plan. Each step states its cost (chain gas plus capital at risk)
and its time. No protocol name is special-cased anywhere.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

Node 22+, standard library only. The program writes `board.json`, `data.js`,
`dashboard/`, `screenshots/` and `dossier.json` to the output directory.

---

<sub>Entered on [make.fun](https://make.fun/?ref=gxqxvh9t&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
