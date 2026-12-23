# Sunset Bay GP — Kart Racer

An original single-file kart racer built for the make.fun "Best Kart Racer Game" contest:
https://make.fun/bounty/best-kart-racer-game-20261222-1600

Race 7 AI rivals (PIP, NOVA, BRUNO, MIMI, OTTO, ZARA, FINN) over 3 laps of a sunny
seaside circuit with hills, sweepers and a hairpin. You start 8th on the grid — fight
through the pack, grab item boxes, drift the corners and cross the line first.

## Features

- Pseudo-3D road with curves, hills, rumble strips, start gantry, grandstands, palms and sea
- 8-kart starting grid with countdown lights (3-2-1-GO)
- 7 AI opponents with names, lane changes, mild rubber-banding and bump physics
- Item boxes (★) granting one of three items:
  - 🌶 **Chili Boost** — big speed burst with exhaust flames
  - 🫧 **Bubble Shield** — 6 s of protection (off-road and bumps don't slow you)
  - 🍌 **Peel** — drop it behind you; rivals who hit it spin out
- Drifting: hold SHIFT while steering at speed, release after the sparks turn blue for a mini-boost
- HUD: lap counter, race position (1st–8th), race timer, speedometer, item slot,
  whole-race progress strip with a dot per racer, boost/drift meter
- Title screen, pause, finish screen with full results table and confetti, instant restart
- Tiny WebAudio sound effects (countdown, pickup, boost) — no audio files
- All art drawn in code on canvas; no libraries, no network requests, fully offline

## Controls (desktop keyboard + mouse)

| Input | Action |
|---|---|
| W / ↑ | Accelerate |
| S / ↓ | Brake |
| A D / ← → | Steer |
| Hold mouse left/right of centre | Steer |
| SPACE | Use item |
| SHIFT + steer | Drift (release for boost) |
| R | Restart race |
| P | Pause / resume |
| Enter / click | Start from title or finish screen |

## Run it

Open `game/index.html` in any desktop browser — it works offline from `file://`.
Optional screenshot/demo states: `game/index.html?shot=title|grid|race|finish`.

For the make.fun entry build (Node 22, standard library only):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` into the output directory and writes
`dossier.json` using the vendored `vendor/makefun-game.ts` (unmodified from the kit).

## Layout

- `game/index.html` — the whole game (HTML/CSS/JS, no dependencies)
- `screenshots/` — 4 renders of the game (first by name is the cover)
- `main.ts` — entry builder following the make.fun game-kit pattern
- `vendor/makefun-game.ts` — vendored kit library, unchanged
- `LICENSE` — MIT

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/kkkai334/sunset-bay-gp/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/kkkai334/sunset-bay-gp/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
