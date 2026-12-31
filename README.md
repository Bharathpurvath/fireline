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
| `auth.js` | Guest-first identity. A guest needs no account; Google sign-in is a seam that stays off until a Firebase config is dropped in |
| `knight.glb` | The character model, rigged, with its animation clips |
| `GLTFLoader.js`, `SkeletonUtils.js`, `BufferGeometryUtils.js` | Three.js r160 addons, vendored and rewired to the local engine file |
| `three.module.min.js` | Three.js r160, vendored so the game has no external dependency |

The simulation runs on a fixed 30 Hz tick and the renderer interpolates between ticks. Bots use a pure-JS loop in `sim.js`, so a whole match can be played headlessly (`node tools/sim-test.mjs`) without a browser.

## What is not here yet

- Real multiplayer. Everything is local and single-player.
- Google sign-in. Guest play works offline and keeps progress on the device; the Google provider is wired behind a config that has not been switched on yet.
- Art: characters are capsules, props are instanced boxes and cones.
- Sound is synthesised in the browser with the Web Audio API, no samples.

## Credits and licence

- Code: MIT.
- Three.js r160 and its addons: MIT.
- Character model `knight.glb`: KayKit Adventurers Character Pack 1.0 by Kay Lousberg (kaylousberg.com), released under CC0 1.0. The pack's own licence text is kept in `kaykit-LICENSE.txt`. CC0 asks for no attribution; it is credited here anyway.
