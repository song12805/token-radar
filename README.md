# Token Radar — pre-token protocols ranked by implied value

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/song12805/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/song12805/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A web dashboard that reads a sealed DefiLlama snapshot of every protocol, ranks the
ones that record no token by what their launch would be worth, and gives each one a
concrete farm plan. Built for make.fun's **Build the best token launch radar**
bounty (`token-radar-01`, $1,325).

## The model (radar-2)

The starter prices every protocol at one flat 0.25× TVL. This radar prices each
category from the snapshot itself: the peer multiple is the median market-cap-to-TVL
ratio of the tokenized protocols in that category, shrunk toward the global median
when a category has few peers, and clamped to 0.05×–1.50× so one outlier cannot set
a category's price.

```
implied = round(tvl_usd × peer_multiple(category)
              × (1 + clamp(change_7d, -60, 120) / 100 × 0.5)
              × (0.6 + min(age_days, 1095) / 1095 × 0.4))
```

No protocol name is special-cased: the same function scores every row, and the
dashboard prints the peer table the model used. "Records no token" means DefiLlama
carries no market cap, CoinGecko id or symbol for the protocol — a record, not
proof that it has none.

## What it hands in

- `main.ts` — Node 22, standard library only. Reads `/input/snapshot.json`,
  writes `board.json` (200 rows: the 40-protocol watchlist plus the 160 pre-token
  protocols below the floor with the most TVL), `data.js`, and copies
  `dashboard/` and `screenshots/` to `/output`, then writes `dossier.json`
  with `vendor/makefun-board.ts`.
- `lib/model.ts` — the peer-multiple model, the farm plans and the board checks.
- `dashboard/` — a static page, no network: sortable and filterable board,
  detail view per protocol with its model breakdown and farm plan, a live-token
  view kept apart with market caps shown as facts, and the methodology with the
  peer table.
- `screenshots/` — the board, a protocol detail view and a filtered view.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json|directory>
```

Then check it with the kit CLI:

```sh
node <kit>/cli/makefun.mjs check --kit <kit> --repo . --transcripts transcripts.tar.gz
```

## Prior work

The entry follows the shape of the kit's own starter (`main.ts`, `lib/model.ts`,
`vendor/makefun-board.ts`, `dashboard/`) — the vendor library is the kit's file,
byte for byte, as the scorer requires — but the model, the farm plans and the
dashboard are written fresh for this entry. No open-source dashboard base fit the
kit's sealed-snapshot harness: the airdrop trackers and DeFi dashboards found on
GitHub (e.g. AirDrop-Checker, solana-monitor) all need live APIs and cannot run
on a sealed snapshot with no network, so nothing was adapted from them.

## License

MIT. See `LICENSE`.
