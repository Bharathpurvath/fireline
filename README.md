# FIRELINE

A small 3D battle royale you play in the browser. Third-person, 15 players (you and 14 bots), a zone that keeps closing, loot, three weapons, and one survivor.

Built with Three.js r160, plain ES modules, no build step, no external assets, no server.

## Play

Open the GitHub Pages link for this repo on a phone or a laptop:

- **Phone:** left thumb moves, drag the right side of the screen to look, hold FIRE. MED uses a medkit, RELOAD refills the magazine.
- **Laptop:** WASD to move, mouse to look (click the canvas to capture the mouse), click to shoot, R to reload, E to use a medkit.

## How it is put together

| File | What it does |
| --- | --- |
| `index.html` | Shell, HUD, start and end screens |
| `sim.js` | The whole simulation: world generation, zone, movement, hitscan combat, bot AI. No Three.js, no DOM, so it runs in node for tests |
| `main.js` | Rendering (Three.js scene, instanced meshes, camera), input, HUD wiring, fixed-timestep loop |
| `three.module.min.js` | Three.js r160, vendored so the game has no external dependency |

The simulation runs on a fixed 30 Hz tick and the renderer interpolates between ticks. Bots use a pure-JS loop in `sim.js`, so a whole match can be played headlessly (`node tools/sim-test.mjs`) without a browser.

## What is not here yet

- Real multiplayer. Everything is local and single-player.
- Accounts and leaderboards.
- Art: characters are capsules, props are instanced boxes and cones.
- Sound is synthesised in the browser with the Web Audio API, no samples.

## Licence

Code: MIT. Three.js: MIT.
