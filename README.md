# Skybound Circuit

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/recx82-ship-it/best-flight-game-20261219/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/recx82-ship-it/best-flight-game-20261219/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

Entry for [make.fun best-flight-game-20261219-1200](https://make.fun/bounty/best-flight-game-20261219-1200). Run: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`, or open `game/index.html` directly.

An original arcade flight game in a single self-contained HTML file — no
assets, no network requests, no build step. Open `game/index.html` in a
desktop browser (Chrome recommended) and fly.

## The game

You take off from a small island airfield, thread **8 golden target rings**
in sequence around the island's coast and hills, then come back and land
gently on the runway to finish. The world is a procedural island with
shaded terrain, beaches, sea, pine trees, hangars, a control tower, drifting
clouds and a sun — all rendered in real time with a 3D projection on a 2D
canvas, with a detailed chase-view aircraft (or a cockpit view) and a lit
instrument panel.

- **Score** — 1,000 points per ring plus a centre-accuracy bonus, and a
  time bonus for a fast clean landing. Best score is kept locally.
- **HUD** — altimeter, airspeed, attitude indicator, heading gauge,
  compass tape, throttle bar, vertical speed, score / rings / timer,
  a minimap with the course, and an objective arrow with ring distance.
- **Flight model** — throttle, drag, pitch/roll, banked turns, stall
  warning, ground roll, take-off and touchdown detection. Fly into the
  terrain or the sea, or land too hard, and you crash.
- **Sound** — engine, wind, ring chimes and touchdown thuds synthesised
  with WebAudio oscillators (no audio files).

## Controls

| Input | Action |
| --- | --- |
| **Shift / Space** | Throttle up |
| **Ctrl / X** | Throttle down (brake on the ground) |
| **← →** or **A / D** | Bank left / right to turn |
| **↓** or **S** | Pull back — climb |
| **↑** or **W** | Push forward — dive |
| **Mouse** | Move to steer, wheel adjusts throttle |
| **C** | Chase ⇄ cockpit view |
| **P / Esc** | Pause |
| **R** | Restart |
| **H** | Help overlay |
| **M** | Mute |
| **Enter / click** | Start / fly again |

## How to play

1. Hold **Shift** to build speed down the runway, then pull back (**↓ / S**)
   to lift off.
2. Follow the gold ring, the objective arrow and the minimap. Rings must be
   flown through **in order** — the next one is gold, upcoming ones are cyan,
   cleared ones turn green.
3. After ring 8, line up with the runway from the south, descend gently
   (watch vertical speed), touch down and brake with **Ctrl / X** to stop
   and win.

## Demo / screenshot scenes

Deterministic scene states render real gameplay poses, e.g.
`game/index.html?scene=flight`, `?scene=ring`, `?scene=landing`,
`?scene=cockpit`, `?scene=title`. Adding `?demo=1` lets the autopilot fly
the course hands-free.

## Licence

MIT — see `LICENSE`.
