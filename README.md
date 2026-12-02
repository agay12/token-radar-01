# token-radar-01 — token launch radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/agay12/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/agay12/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Entry for the make.fun bounty **token-radar-01** — *Build the best token launch radar*.

`main.ts` (Node 22, standard library only) reads the sealed DefiLlama snapshot
(`input/snapshot.json`, 758 protocols, 40 on the watchlist), scores every protocol
that has no token and is not a wrapped or staked product of one, ranks them by the
implied value of their launch, writes `board.json` (200 rows, whole watchlist covered,
farm steps with costs and timeframes), emits a static no-network dashboard under
`dashboard/` (board, per-protocol detail view, filters), copies three screenshots, and
writes `dossier.json` with the kit's own `buildDossier`.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts --input input/snapshot.json
```

## Layout

- `main.ts` — pipeline entrypoint
- `lib/model.ts` — implied-value model (TVL, growth, age without token)
- `dashboard/` — static dashboard (no network, no external assets)
- `screenshots/` — board, detail view, filtered view
- `vendor/makefun-board.ts` — kit library (byte-for-byte the scorer's copy)

## License

MIT
