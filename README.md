# Token Radar — radar-2

[![make.fun](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![make.fun rank](https://make.fun/badge/token-radar-01/anggiajeng001/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01)
[![make.fun reward](https://make.fun/badge/token-radar-01/anggiajeng001/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01)

A token launch radar: 175 pre-token protocols from the sealed DefiLlama
snapshot (2026-11-14), ranked by implied value.

## The model (radar-2)

`implied = round(tvl_usd x category multiple x growth multiplier x maturity multiplier)`

- **Category multiple**: the median market-cap / TVL of the live-token
  protocols in the same category (at least 3 of them, else the 0.30
  fallback, clamped to 0.08–1.20). Computed from the snapshot at run time.
- **Growth multiplier**: `1 + clamp(change_7d, -60, 120) / 100 x 0.75`.
- **Maturity multiplier**: `0.55 + min(age_days, 1460) / 1460 x 0.45`
  (age unknown: 365 days).

The board covers all 40 watchlist protocols plus 135 pre-token protocols
below the $50M floor. Live-token protocols are set aside at market value.

## Run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

Writes `out/board.json`, `out/data.js`, `out/dashboard/`,
`out/screenshots/` and `out/dossier.json`.

## Dashboard

Static page, no network. Board with search, category/chain filters,
watchlist-only toggle, sortable columns, a detail view per protocol with
the model breakdown and a 7-step farm plan, a live-token view, a
comparables table, and a model sandbox that re-scores the board live.
