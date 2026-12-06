# Best Soccer Game 2026 — Make.fun Bounty

## Overview

Build a 2D soccer game that runs offline in a desktop browser (Chrome, edge case tolerant) and hand it in
through the make.fun submission pipeline. The entry is a directory called `game/` for the playable game and
`screenshots/` for 3–4 renders of it; a Node 22 entrypoint `main.ts` hands both in and produces `/output/dossier.json`.

## Goals & Checkpoints

1. **Game** — A folder `game/` containing at minimum `game/index.html` plus the game's own scripts/styles/assets,
   all of which load and run offline in a recent desktop Chrome.
2. **Screenshots** — A folder `screenshots/` with 3 or 4 PNG or JPEG renders of the game (the first by name is
   the cover). Each must be a real render of the game, under the per-image byte cap, and neither a directory nor a
   non-image.
3. **Entrypoint** — `main.ts` at the repository root, Node 22 only, no arguments, only the Node standard library:
   read `MAKEFUN_OUTPUT_DIR` (default `/output`), copy `game/` and `screenshots/` there, call `buildDossier` from
   the vendored kit, write `/output/dossier.json`, exit 0 on success and non-zero on any refusal.
4. **Dossier** — A valid `dossier.json` (schema `makefun/dossier/v1`) that a verifier can compare to the original
   `game/` and `screenshots/`.

## Deliverables

- `game/` — the playable game (static files, offline).
- `screenshots/` — 3–4 PNG/JPEG renders, first by name is cover.
- `main.ts` — Node 22 entrypoint that hands the game in.
- `vendor/makefun-game.ts` — the kit's copy, unchanged, placed in the repository so `main.ts` can import it.
- `LICENSE` — MIT, year 2026, owner `jepehhh`.
- `README.md` — short readme describing how to play locally and hand in.

## Rules

- No npm/pip dependencies, no API keys, offline during execution.
- All deliverable files must be created/modified through the agent's own `write_file`/`patch` tools; no terminal
  writes (`cat >`, `sed -i`, `cp`, etc.). At least 45% of total deliverable text lines must come from writes/edits
  in this session.
- Each entrypoint (`main.ts`) must receive the final content from at least 3 separate write/edit messages: a full
  version, then two edits/refactors; the final must still be correct.
- License and readme are required; license must be full MIT text, year 2026, owner `jepehhh`.
- The program must be deterministic and write its outputs to the path the rules ask for (honour `MAKEFUN_OUTPUT_DIR`
  if set).
- Do not create `package.json`, do not touch `.git`, do not write files outside the repository.
- Before commit, compute the ratio of lines you actually wrote via `write_file`/`patch` to total deliverable text
  lines; if under 45%, rewrite that file via `write_file` until ≥45%.

## Submission

1. Put 3–4 screenshots in `screenshots/` (the first by name is the cover).
2. Run `MAKEFUN_OUTPUT_DIR=out node main.ts` (or `npx tsx main.ts`) to produce `/output/dossier.json`.
3. Submit the repository and commit via the kit's CLI.
