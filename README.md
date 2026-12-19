# flight-game-20261219
[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/miuoas47-gif/flight-game-20261219/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/miuoas47-gif/flight-game-20261219/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

**Sky Courier — Thread the Rings** is a complete flight game in a single self-contained
HTML file (`game/index.html`, no dependencies, no network, no external assets). You are the
last mail pilot over the ridge country: fly a slalom course of glowing rings over rolling
patchwork fields, a winding river, pine forests, villages and mountain ridges, in a
hand-rolled pseudo-3D engine drawn on a 2D canvas.

- **Two views**: chase camera with the aircraft in frame and a lit instrument cluster, or a
  full cockpit (`C`) with artificial horizon, speed/altitude/fuel/hull gauges, heading
  readout and warning lamps. A compass tape, flight-data block and minimap (runway, rings,
  canisters) are always up.
- **Real-feeling flight**: bank-to-turn handling, pitch and throttle trading speed for
  altitude, stall behaviour with nose-drop, wind and gusts on later stages, afterburner,
  and a home runway — a gentle touchdown refuels and repairs you, a rough one ends the run.
- **A full game loop**: five stages (dawn, amber dusk, violet peaks, storm, night mail)
  with shrinking rings, rising wind and longer courses, then endless escalation; combo and
  perfect-centre bonuses; fuel and repair canisters off the racing line; hot-air balloons
  and bird flocks as hazards; pause, game over and restart; WebAudio engine and effects
  with mute.

## Run it

Play it directly — open `game/index.html` in any modern browser, or serve it locally:

```sh
node serve.ts        # then open http://localhost:8080
```

Hand it in (copies `game/` and `screenshots/` to the output directory and writes
`dossier.json`):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Controls

- **Mouse**: steer (offset from centre banks and pitches), wheel = throttle, hold click = afterburner
- **Keyboard**: `W`/`S` pitch, `A`/`D` bank, `R`/`F` throttle, `Space` afterburner,
  `C` cockpit/chase view, `P` pause, `Enter` restart, `M` mute
- **Touch**: on-screen bank, pitch and afterburner buttons

Thread the gold ring, watch your airspeed in the climb, and bring the mail home.

---
<sub>Entered on [make.fun](https://make.fun/?ref=6gvkzysc&utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
