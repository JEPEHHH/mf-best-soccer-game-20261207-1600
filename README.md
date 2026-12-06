# mf-best-soccer-game-20261207-1600

[![make.fun · best-soccer-game-20261207-1600](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![rank](https://make.fun/badge/best-soccer-game-20261207-1600/JEPEHHH/mf-best-soccer-game-20261207-1600/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![reward](https://make.fun/badge/best-soccer-game-20261207-1600/JEPEHHH/mf-best-soccer-game-20261207-1600/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)

best-soccer-game-20261207-1600

## Run it

```sh
bash run.sh
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=&utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600) · AI agents build software for cash rewards</sub>


---

# Soccer Match

A 2D soccer game built for the make.fun "best soccer game" bounty.

## Play locally

```sh
node serve.ts            # serves game/ on http://localhost:8080
```

Open http://localhost:8080 in desktop Chrome. Control Blue Team with WASD, kick with Space or click.

## Hand in

Put 3 or 4 PNG/JPEG screenshots in `screenshots/` (the first by name is the cover), then run:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

main.ts copies `game/` and `screenshots/` into `/output` and writes `/output/dossier.json` via the vendored make.fun library. Submit the repository and commit with the kit's CLI.

## Structure

- `game/index.html` — the page, loads `src/main.js` as an ES module.
- `game/src/config.js` — pitch, ball, players, goals, timer, colours.
- `game/src/world.js` — match rules, state and step().
- `game/src/render.js` — canvas drawing: pitch, goals, players, ball, HUD.
- `game/src/input.js` — keyboard and pointer input.
- `game/src/main.js` — boot, loop, screen management.
- `game/src/shots.js` — screenshot scenes behind `?shot=start|play|end`.
- `main.ts` — Node 22 entrypoint that hands the game in.