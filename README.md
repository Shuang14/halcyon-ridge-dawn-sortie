# Halcyon Ridge: Dawn Sortie

An original low-poly 3D bush-pilot flight game, built for the
[make.fun flight game bounty](https://make.fun/c/best-flight-game-20261219-1200).

Fly a small bush plane over a dawn-lit mountain valley: take off from a dirt
strip, thread glowing rings, deliver cargo to remote camps, and grease the
landing before your fuel runs dry. The whole game is pure offline ES modules
with a custom canvas 3D renderer — no libraries, no build step, no network
requests.

![Chase view over the valley](screenshots/1-cover.jpg)
![Cockpit view with lit instruments](screenshots/2-cockpit.jpg)
![Title screen](screenshots/3-title.jpg)
![Final approach to the strip](screenshots/4-landing.jpg)

## Features

- Custom perspective-projected, frustum-clipped, painter-sorted 3D canvas
  renderer (no WebGL, no engine)
- 6-DOF aerodynamic flight model: lift, stall, flaps, ground effect, landing
  gear drag, fuel burn, damage
- Chase camera and a full-instrument cockpit view (attitude indicator,
  altimeter, airspeed, heading, vertical speed, fuel)
- HUD with altitude, speed, heading, minimap, and mission objectives
- Three missions: **Ring Run**, **Dawn Delivery** (cargo drops), and
  **Precision Landing**
- Procedural WebAudio engine, wind, and chime sounds — no audio files
- Title, pause, win, and debrief screens

## How to run

Any static HTTP server works. With Node.js 22+:

```sh
node serve.ts
```

Then open <http://localhost:8080> in desktop Chrome.

Or serve the `game/` folder with any static server and open `game/index.html`.

## Controls

- **1 / 2 / 3** — select mission on the title screen, **Enter** — start
- **W / S** (or Shift / Ctrl) — throttle up / down
- **Arrow Down / Arrow Up** — stick back (nose up) / stick forward (nose down)
- **Arrow Left / Arrow Right** — roll
- **A / D** — rudder yaw
- **B** — wheel brakes on the ground
- **F** — cycle flaps (0° / 15° / 30°)
- **G** — toggle landing gear
- **C** — chase / cockpit camera
- **Space** — drop cargo (Dawn Delivery)
- **P / Esc** — pause, **R** — restart mission, **M** — back to title

Mouse is supported for menus; flying is keyboard-first, like a real stick.

## Layout

- `game/` — the game itself (`index.html` + `src/*.js`), fully offline
- `screenshots/` — real in-game screenshots
- `main.ts` — make.fun hand-in script (copies `game/` and `screenshots/` to
  the output directory and writes the dossier)
- `serve.ts` — tiny local static server for development

## License

MIT — see [LICENSE](LICENSE).
