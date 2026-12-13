# token-radar-01-v6

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/Hambaliii/token-radar-01-v6/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/Hambaliii/token-radar-01-v6/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

This entry reads a sealed snapshot of protocols that record no token yet and produces a static dashboard ranking them by expected launch value. Every number — ranking, validation scores, and odds calibration — is computed from that one snapshot at run time. The dashboard is plain HTML/CSS/JS with no external references and renders fully offline. Each board row's detail view carries its pricing equation, priced peers, odds-calibration table, category context, rank neighbourhood, growth/age context, and a concrete farm plan (cost, time, numbered steps, conditions). Traded and pre-token protocols sit in separate, explicitly labelled lanes. The board is sortable/filterable, with the active view state printed on the page.

## Method

**Comparables pricing.** A pre-token protocol is priced at the median market-cap/TVL ratio of traded same-category peers applied to its own TVL. Ratios are winsorized to [0.01, 10]. Below three peers the category median shrinks toward the global median, which is also the fallback when no same-category peers exist.

**Terms kept or dropped.** Momentum, seasoning, and breadth were fitted by grid search on median absolute log10 error and kept only if they beat the simpler model on both walk-forward and leave-one-category-out tests. Seasoning survived at A = 0.5, tau = 450 days; momentum and breadth were dropped.

**Launch odds.** Odds are the share of same-category peers at least as old that record a token, blended with the base rate and calibrated leave-one-out. Expected value = implied value x odds, and the board ranks on expected value.

**Farm plans.** Each plan sets a deposit by TVL band, per-chain gas, setup and weekly minutes, and a horizon in weeks, under a 3% farmer-share assumption, giving an expected value per hour.

**Lanes.** Traded comparables are kept apart as pricing evidence only. Out-of-scope protocols are set aside with reasons recorded. Watchlist coverage is 40/40.

## Run

```
node main.ts --input <snapshot.json> --output <dir>
```

Defaults are `/input/snapshot.json` and `/output`. Outputs: `board.json`, `dashboard/` (with generated `zdata.js`), `screenshots/`, and `dossier.json`. Runs are deterministic — two runs write identical bytes. A board self-check (watchlist coverage, strict rank order, farm-step bounds) fails the run loudly instead of emitting a bad board.

## Validation

As printed by the program: walk-forward median error x1.09 better than category-only and x1.13 better than TVL-only; leave-one-category-out x1.06/x1.06; in-sample x1.04/x1.51. Launch-odds mean absolute calibration error is 0.0704 leave-one-out. The model is fitted on 128 traded protocols; 758 scanned, 198 board rows, 416 traded comparables, 144 set aside.

Built for the [make.fun](https://make.fun/?ref=jjjfbbvm&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) token-radar-01 bounty. Implied and expected values are the board's own model claims from the sealed snapshot, not predictions that a token will be issued.
