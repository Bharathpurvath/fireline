# Realism pass - state of the work, 1 Jan 2027

Branch `realism-pass` off `main` (main is the live v25 build; untouched).

## Where the pass has got to

Cheap-first pass (lighting, colour, shadows, grounding, sky/fog, camera) is **coded and deployed to
staging**, and the team has reviewed the first cut. The team's fixes are coded in v29 but **v29 has not
been deployed or looked at in a browser yet**. That is the first thing to do.

| build | where | state |
|---|---|---|
| v25 | `fireline` main -> https://bharathpurvath.github.io/fireline/ | live, untouched, the build the user sees |
| v26/v27/v28 | `fireline-dev` main -> https://bharathpurvath.github.io/fireline-dev/ | deployed and driven in a browser; v28 is the reviewed "after" |
| v29 | this branch | coded, not deployed, not verified |

## What the cheap-first pass changed (v25 -> v28)

- ACES Filmic tone mapping, exposure 1.05 (v28: 1.15)
- fog `0xc9d6dc`, near 55m far 230m; flat sky colour matched to the fog
- hemisphere `0xa9c6ff` / ground `0x4a5238` at 0.65 -> 1.0 (v28), sun `0xffe8c8` 2.4 -> 2.0, shadow frustum +/-26m
- muted ground palette, per-kind building palette (building/container/rock/temple/pillar/stall/bund/tank/ramp)
- a dark 0.44m instanced plinth under every solid, for contact grounding
- foliage desaturated (trees 0x46603a, bushes 0x53663f, rocks 0x84827a)
- camera FOV 62 landscape / 72 portrait, camera distance 5.2m (6.4 portrait)

## v29 (coded, NOT verified) - the team's fixes

- `THREE.NeutralToneMapping`, exposure 1.0 (replacing ACES + 1.15)
- fog near 90m (was 55)
- hemisphere 2.2 with ground colour `0x8a8a72` (was 1.0 / 0x4a5238)
- `?v=29` in index.html and every module import

Still open from the review: the sky is a flat `scene.background` colour, not a dome, so "exclude the sky
from tone mapping" has no target yet - either add a sky dome with `toneMapped: false` or leave the flat
colour. Check the plinth after the fill-light change and lighten it if bases still read as black bands.

## Team review (Claude, claude.ai config-c, 1 Jan)

> Verdict: you traded away readability. Keep the foliage, palette and contact grounding, but not the
> light balance. In a battle royale, an enemy against a shaded wall has to be visible at a glance.

Their fixes, cheapest first: lift the fill light (hemisphere ~2.2, ground ~0x8a8a72); clear the view and
the sky (fog near ~90m, exclude the sky from tone mapping, match its horizon to the fog); replace ACES
with NeutralToneMapping at exposure 1.0 and compare against NoToneMapping from the same spot.
They would undo ACES and the 1.15 exposure bump: "the bump is compensating for dark fill, and exposure
brightens the sky along with everything else, so it's the wrong lever."

They asked to see the before/after images (see `before-v25-seed1.png` and `after-v28-seed1.png` on this
branch). The images did NOT reach them last time: Claude's file input is hidden and not exposed to the
automation. Solve that before the next consult (options: make the input visible and find its ref, or
build a File from base64 in the page and dispatch a paste/drop on the composer).

## Reproducible before/after

- fixed world: append `&seed=N` to the URL - `newMatch()` reads `?seed=` (added in v27)
- pose: `m.phase="play"`, every entity grounded, player `x=-95 z=-60 yaw 0 hp 100`, bots parked at
  `(150+i, 150)`, hint hidden, then `__fireline.renderNow()` x45
- seed 1 works (clear ground, buildings ahead); seed 777 puts geometry in the camera
- `before-v25-seed1.png` = v25 at seed 1; `after-v28-seed1.png` = v28 at seed 1

## Deploying to GitHub from this environment

The GitHub upload page renames a file that already exists (`main (2).js`), so do not use it for updates.
Use the file editor: open `/edit/<branch>/<path>`, then run JS that focuses `.cm-content`, selects all and
`document.execCommand('insertText', ...)` with the new content, then Commit changes. Verify the commit
with the commits API or the git blob sha - `raw.githubusercontent.com` serves a cached copy for minutes.
Brand-new filenames (binaries, new docs) upload cleanly through the upload page.

## Next, in order

1. Deploy v29 to `fireline-dev` and drive it in a browser; confirm no console errors and the scene is
   brighter. Capture the "after" again at seed 1, same pose.
2. Get the before/after images in front of the team, with the images actually attached this time.
3. Ground + facade pass (two-scale ground texture, facade detail), then clutter.
4. Character swap last - the parent must be told before the download is attempted (Mixamo is ruled out;
   KayKit knight is the current model, CC0).
5. Phone-viewport pass, then one report to the parent with the live URL, what works, what is missing,
   the before/after images and the team's verdict in their words.


## v29 deployed and reviewed (1 Jan, later run)

- v29 committed to `fireline-dev` main (main.js + index.html, verified by git blob sha against this branch)
  and served at https://bharathpurvath.github.io/fireline-dev/?v=29&seed=1
- driven in a browser: no errors except a Three warning, see below; the pose recipe above reproduces the shot
- **`THREE.NeutralToneMapping` does not exist in this Three build (r160)**: assigning it logs
  `THREE.WebGLProgram: Unsupported toneMapping` and the scene renders with no tone mapping at all.
  So v29 is effectively the NoToneMapping variant. Next build must set `THREE.NoToneMapping` explicitly
  (exposure does nothing in that mode; brightness comes from light intensities).
- after shot at seed 1: `cloud-browser-20270101-054341.png` on this branch (v29, same pose as the before)

## Team review #2 (Claude, claude.ai config-c, 1 Jan) - images DID reach them this time

Verdict in their words:

> Pass on the light balance. Enemy readability isn't proven, because neither frame has an enemy in it.
> Move on to the ground and facades, but make the wall colour the first job.

Their detail, in their words:

> 1. Light balance: right. It isn't washed out or clipping. The shaded faces have shape, the sky still
> holds its colour, and fog at 90m gives a clear view. The grass is a bit grey and flat, which the ground
> pass can fix.
>
> 2. Enemy against a shaded wall: at risk. These are relative luminance values sampled from your after
> frame, with your own character standing in for an enemy: red cape vs darker brown wall about 1.04:1;
> helmet vs darker brown wall about 1.4:1. The cape separates from that wall almost by hue alone, which
> will be weak at distance on a phone. Fixes, cheapest first: lighten the walls - aim for a shaded face
> of roughly sRGB 115-125 on screen, in a neutral or cool tan; that takes cape contrast to about 2:1.
> If that isn't enough, give enemies a faint emissive (start around 0x331111), clone the material first if
> the knights share one.
>
> 3. Plinths: neither. They aren't black bands, but they're lighter than the brown walls, so they read as
> kerbs or ledges rather than contact grounding. Make them darker than the wall (about 0.7x its colour)
> and try 0.2m instead of 0.44m.
>
> 4. Three upgrade: not now. NeutralToneMapping arrived in r162, but nothing here is clipping, so you
> don't need it this close to shipping. Set NoToneMapping explicitly.
>
> Check your comparison setup: the camera pose doesn't match. The after frame is zoomed in by roughly
> 1.25x (wider walls, bigger character, higher horizon), which flatters readability. The walls also
> changed from grey to brown, which isn't in your list of changes.
>
> For the next round, send one frame at the live camera settings with an enemy about 25m away against a
> shaded wall.

Notes on that review: the camera difference is real - v25 had the old FOV/distance, so the before frame
cannot match the after pose exactly; and the grey -> brown wall change is part of the v25->v28 palette
work, which the brief sent to the team left out. Say so in the next brief.

## Next steps (in order)

1. `renderer.toneMapping = THREE.NoToneMapping` explicitly, keep exposure 1.0, retune nothing else.
2. Ground + facade pass, wall colour first: shaded facade face about sRGB 115-125, neutral/cool tan.
   Then plinth: 0.2m tall and 0.7x the wall colour.
3. Clutter pass.
4. Character swap last (tell the parent before any pack download; Mixamo is ruled out, KayKit knight CC0).
5. Phone-viewport pass.

## How to get images in front of the team (solved)

Claude's file input is hidden and not reachable by ref. What works:
1. Commit the PNG to this public repo (upload page, new filename), so it is served by
   `raw.githubusercontent.com/Bharathpurvath/fireline/<branch>/<file>.png` (sends CORS headers).
2. On claude.ai/new, in one `execute-js`: `fetch()` each PNG, wrap in `new File([blob], name,
   {type:'image/png'})`, add both to one `DataTransfer`, then dispatch
   `new ClipboardEvent('paste', {bubbles:true, cancelable:true, clipboardData: dt})` on the
   `[contenteditable=true]` composer. Then `document.execCommand('insertText', false, brief)`.
3. Verify the composer shows exactly the intended thumbnails before sending (a draft persists across
   navigations, so pastes accumulate - clear with the chips' remove buttons plus select-all/delete).


## v30 and v31 - wall colour, plinth, tone mapping (1 Jan, evening)

- v30: `THREE.NoToneMapping` set explicitly, solid palette lightened, plinth 0.2m at 0.45x its wall
  colour in linear space (about 0.7x as seen). Deployed to staging, reviewed, verdict: pass on lighting.
- v31: container albedo `0xe0ac7a` and hemisphere 2.2 -> 3.2. Measured on the shaded container face in
  the review frame: RGB (142,118,97), luminance 121.6 - the team asked for (140,118,96) / ~121.
  Clipped pixels in the 3D region: 0.01%. Albedo alone could not reach the target (the red channel
  saturated), which is why the fill light had to come up as well.
- Both deployed to `fireline-dev` main and committed here; git blob shas matched on both.
- review frame: `after-v31-enemy-25m.png` (and `after-v30-enemy-25m.png`, `after-v30-enemy-25m-oldwalls.png`)

## Team review #3 (Claude, claude.ai config-c, 1 Jan) - lighting PASSED

> Pass, narrowly. Carry on with the ground and facade pass.
>
> 1. Readability. The enemy reads in image 1. The torso-to-wall contrast ratio is about 1.4:1, against
> about 1.04:1 in v29, where the body nearly merges with the wall. The weak spot is the helmet, which has
> the same luminance as the wall (89) and separates by blue-grey against orange alone. At about 48px tall,
> the enemy will be only 4-5mm high on a phone, so check it on a real device.
>
> 2. Wall value. Make it both lighter and less saturated, and aim the shaded face at RGB (140,118,96),
> luminance about 121. Keep it a warm tan, because the enemy is a cool grey.
>
> 3. Other things to fix, most important first: No crosshair is visible in either frame - if aiming is
> manual and it is not just hidden in this state, add one. HUD small text, especially the HP/armour line
> and the ammo counter, will be barely legible on a phone: about 1.5x bigger, with a backing panel.
> Bottom corners hold health and ammo, where thumbs usually rest - check them with the touch controls on.
> The blue loot cube catches the eye more than the enemy does; keep it less prominent than enemies.
> The enemy marker ring and arrow are very thin; enlarging the arrow is the cheapest next fix.

Confirmed in the source: there is no crosshair element at all (only `aimAssist`), and HUD type runs at
10-13px, so both of those points are real.

## Next

1. Ground and facade pass: two-scale ground texture, facade detail, wall hue a little less saturated.
2. Crosshair, HUD type at ~1.5x with backing panels, quieter loot cube, thicker enemy marker.
3. Clutter, then the character swap (tell the parent before any pack download; Mixamo ruled out).
4. Phone viewport pass, checking the enemy at phone size and the touch controls in the bottom corners.


## HUD and crosshair (v31, same deploy)

There was no crosshair in the source at all, so one is now in `index.html`: a small white cross with a
hot-orange centre dot at screen centre, which is where the shot ray goes (`updateCamera` fires along the
camera's forward vector). HUD small text went up about 1.5x with backing panels: HP/armour 11 -> 15px on
a translucent panel with `white-space: nowrap`, weapon name 12 -> 13px on a panel, ammo sub-label
13 -> 16px, area name 10 -> 12px, kill feed 12 -> 13px, and `#vitals` widened so the HP line stays on one
line. Verified on the staging page in the review pose.

Still open from the team's list: the loot cube draws more attention than the enemy, and the enemy marker
ring/arrow is very thin.


## v32: loot and enemy marker (1 Jan, evening)

- Loot colours muted and the box shrunk 0.55 -> 0.46m, so a pickup never out-shouts an enemy. Ammo/rare
  weapon 0x62b6ff -> 0x4a7fa8, common weapon 0xdfe6ee -> 0xb9c0c6, medkit 0x53e08a -> 0x4a9e6b,
  gloo 0xff7ab8 -> 0xb85c8a. Measured in frame: loot cube (98,182,255) -> (52,96,142).
- Enemy ground ring 0.62-0.74 -> 0.58-0.80, revenge arrow cone 0.16x0.34 -> 0.26x0.52 at y 2.55.
  Measured: arrow now 9x7 px at 25m. The arrow only exists on the revenge target, which is set from
  `profile.lastKiller` when a match starts, so it needs a previous death to appear.

## v33-v35: ground pass, two scales (1 Jan, evening)

- Fine scale: ground canvas 512 -> 1024, richer palette, dirt + lush/dry grass patches, 26k grain marks,
  tile length 26m -> 34m.
- Coarse scale: a second plane 12mm above the ground with a 512 blotch texture repeating every 220m,
  Lambert, transparent, polygonOffset, so the 34m tiling does not read as a grid.
- v33's first overlay was far too strong and turned the ground almost black (mean luminance 45). v34 cut
  the blob alpha to 0.16/0.13 with 46 blobs and opacity 0.75. v35 raised the base to `#66744a` and
  opacity to 0.55. Result: ground mean luminance 92.5 against 99.0 before the pass, sd 19.2, with visible
  large-scale patches. Frame: `after-v35-ground.png`.
- Facade detail is still to do.

## Browser config change (1 Jan)

config-h belongs to another agent's Duolingo farm. The Fireline work now runs on **config-c**, which is
signed in to both github.com and claude.ai (GitHub sign-in went through device verification by email
code, read from bharathpurvath1234@gmail.com). Use config-c for deploys and captures from here on.

## Review #4: ground passed, enemy tint found missing (1 Jan, night)

Ground verdict, their words: "Pass. Image 2 reads as one continuous surface at normal viewing, so go on
to facade detail." Numbers they measured: near ground 92.3 (was 97.5), far ground 84.4, walls 117-119,
enemy 95. They flagged, without blocking, faint straight diagonal edges on the coarse layer, and asked for
one frame with an enemy on open ground because enemy brightness sits close to the ground's.

- v36 fixed the diagonal edges: the coarse layer's blobs were clipped at the canvas edge, so every tile
  boundary drew a hard line. Blobs are now drawn wrapped across the edges, and that layer's texture is
  rotated 30 deg so a residual seam cannot line up with the fine tile.
- The red cone and minimap dot they saw in one frame and not the next are the revenge marker, not a
  regression: it only exists on the bot that knocked you out last match. Proven by re-capturing v36 at the
  identical pose with that bot set as previous killer (`v36-revenge-marker.png`).
- v37: enemy tint was a real bug. `buildChars` tinted enemy bodies with a pale pastel set
  (`0xf0d3c8, 0xdfe4f2, 0xe9dcc4, 0xd9e8dc`), so every bot rendered as the same grey knight as the player.
  Now `0xffa15c, 0xff8a4c, 0xf59a6e, 0xffb877` on the same merged mesh, no extra draw calls.

Enemy verdict after v37: 20m "pass, narrowly... the face and body read warm, but dark, and the helmet
still looks mostly grey"; 34m "fail. I can find him, but not at a glance. He's a small dark smudge, close
in brightness to the bushes."

Their fix order for 34m: tint the helmet (top of the silhouette), add a modest emissive lift to the enemy
material so lighting cannot crush it, move the player's cape off red so warm means enemy. Then re-shoot
34m on a real phone and check greyscale, because red-on-green is weak for colour-blind players. Thin
outline only as a last resort: an inverted hull costs an extra draw call and doubles triangles per bot.

Fresh toy tells they listed, in their order: loot cubes read as placeholders (ammo crates, medkits, gun
shapes); horizon is a flat line with a pink band and wants a distant hill/treeline ring; ground speckle
repeats like dashes and wants larger dirt/dry patches plus instanced tufts; zone edge reads as hot pink
paint on grass and wants a faint see-through wall; the player's gun is a black block. Facade pass should
cover the grey slab.

Main also added a vegetation pass (trees are flat-shaded cone-and-cylinder primitives, the most cartoonish
thing in frame) to run after facades and before clutter, with a frame containing several trees.

Queue from here (superseded by the later sections in this file, kept so the plan reads in order):
enemy emissive + helmet + cape, facades, vegetation, clutter and the loot/horizon/zone/gun items,
character swap (ask main before any pack download), phone pass.

Where it actually stands as of 2 Jan 01:30 IST, build v59 on staging and on this branch:
done - enemy readability (v43-v44), facades (v40/v44), vegetation (v45-v46), loot models (v47-v49),
clutter/horizon/tufts (v50-v55), zone edge and held gun (v56), marker rings (v57), treeline follows the
camera (v58-v59), character swap to the KayKit knight (licence recorded above).
open - the team's verdicts on facades, vegetation, loot and clutter (one consult queued for 02:05 once
the claude.ai cap resets at 02:00); the 34m enemy check on a real phone, which needs the user's device;
Google sign-in, which needs a Firebase config from the user's own account (see the auth note in the
report to main); sound, which has not been touched in this pass.

Frames on the branch: `v36-revenge-marker.png`, `v36-open-ground.png`, `v37-enemy-20m-tint.png`,
`v37-enemy-34m-tint.png`.

Deploy note: GitHub Pages serves a cached `index.html` for a minute or two after a commit, so a capture
right after a version bump can silently load the previous build. Check the loaded script tag
(`main.js?v=N`) before trusting a frame.

## v38-v43: enemy colour, and the facades coded (1 Jan, late)

Review #5 on the enemy tint: 20m "pass, narrowly", 34m "fail... what stands out most is the grey-blue
helmet and the pink ring under him, not a warm body". Helmet "still wrong, same colour family as the
player's helmet". Player "no - from behind the large red cape dominates". Their prescription: recolour the
atlas itself, not the material colour, and ease the emissive back afterwards.

What it took, in order:
- v38/v39: material colour plus an emissive lift. Warmth went up but the helmet stayed blue-grey, because
  the armour and helmet are LOW-SATURATION blue-grey: an HSL hue test skips them (delta under threshold),
  and a colour multiply on blue-grey only greys it.
- v41: built two recoloured copies of the atlas at load. Half-worked: only the merged body picked up the
  map; the helmet and cape are separate meshes carrying their own materials.
- v42: applied the recolour map to every mesh of the character. Player cape went teal, enemy still grey -
  the hue-range test was still skipping the low-saturation armour.
- v43: replaced the HSL shift with a straight channel remap (`recolourTexture`): for enemies, any pixel
  that is not already warm goes orange-red; for the player, any warm pixel goes teal. This is the build
  where the enemy reads golden-orange and the player reads teal. Emissive is still 0.35 as insurance.

Facades are coded and live (v40 onwards) but NOT yet put to the team, per their request to settle enemy
readability first. `buildFacades` adds instanced windows (12% lit), a door on each shaded face and a sign
strip per building, and is included in `clearScene`.

Lesson worth keeping: a material colour multiply cannot change hue on a desaturated texture, and any
hue-based pixel test needs a low saturation threshold or it misses armour grey entirely.

Frames: `v39-enemy-34m.png`, `v39-enemy-20m.png`, `v41-enemy-20m.png`, `v42-enemy-20m.png`,
`v43-enemy-20m.png`, `v43-enemy-34m.png` (the last two are the current state).

## v44-v46: enemy brightness closed, facades and vegetation (1 Jan, night)

Enemy brightness: v44 lightened the warm remap so the texture carries brightness as well as hue.
Team verdict: "34m passes on the desktop frame... He reads as a figure on both colour and brightness."
Their measurement 1.22:1 (their mask), linear-light 1.48:1. Emissive stays at 0.35; 0.5 measured no
better because the emissive colour is dark, so the extra 0.15 intensity adds only about (9,4,1).
Phone check stays open and needs the user's device; I cannot run it and will not claim it.

Facades (v40, review pending): instanced windows on a 2.4m/3.2m grid with 12% lit warm, a door on each
shaded face, a sign strip per building. Three extra draw calls for the whole map; included in clearScene.
Frame v44-facades.png. Not yet through review.

Vegetation (v45-v46): the cone-and-cylinder trees are gone. Each tree is a tapered bark trunk plus five
faceted (flat-shaded) foliage blobs clustered around the crown, with per-tree scale, rotation and two
greens, all instanced - two draw calls for all 90 trees. v45 had smooth crowns; v46 added flat shading,
slimmer taller trunks and slightly smaller crowns, which is the version worth reviewing. Frames
v46-trees-open.png and v46-trees-close.png.

Blocker: the review plan (claude.ai free) hit its 5-hour message cap at 22:50 on 1 Jan and resets at 02:00.
Both reviews (facades, vegetation) are written and their frames are committed; paste scripts are ready at
/workspace/cmp/paste_facades.js and /workspace/cmp/paste_veg.js. A one-shot wake is set for 02:05 to
send them.

Still to do after reviews: clutter and the loot/horizon/zone/gun items from the team's toy-tell list,
character swap (ask main before any pack download), phone pass, then the guest mode and Google sign-in
items from the original brief.

## Asset licences (checked before use)

Rule from main: free packs only; the licence must allow commercial use and redistribution in a public
project; record the licence and the source here. No paid packs, no signup that needs a card, nothing that
spends.

- **KayKit : Adventurers Character Pack 1.0** - Kay Lousberg (KayKit), pack creation date 13/03/2023.
  Licence: Creative Commons Zero v1.0 Universal (CC0), a public-domain dedication: free for personal,
  educational and commercial use, no attribution required, redistribution allowed. The only ask on the
  pack page is not to resell unmodified copies of the pack or claim it as your own; the game uses
  modified and merged meshes and does not resell the pack.
  Sources checked 1 Jan 2027: https://kaylousberg.itch.io/kaykit-adventurers (page text "Free for
  personal and commercial use, no attribution required. (CC0 Licensed)", asset license field
  "Creative Commons Zero v1.0 Universal"), https://kaylousberg.com/game-assets/characters-adventurers,
  and the licence text shipped inside the pack, committed here as `kaykit-LICENSE.txt`.
  Files used: `knight.glb` only, the Knight character. The sword and shield meshes are dropped at load.
  `main.js` loads it with `GLTFLoader` and gives each side its own recoloured atlas (enemy warm, player
  teal).
- No other third-party art is in the project. `three.module.min.js`, `GLTFLoader.js`, `SkeletonUtils.js`
  and `BufferGeometryUtils.js` are MIT-licensed three.js files, committed here.

## v47-v55: loot models, clutter, horizon and tufts (1 Jan, late)

- v47-v49: one model per pickup kind instead of a single cube - pistol, ammo crate, medkit, gloo
  canister, armour plate. Frames `v49-loot-close.png` and `v49-loot-wide.png` (working copies only: the
  GitHub upload page would not finish a binary upload, so they are not on this branch yet).
- v50-v55: a distant treeline ring at 178m just inside the fog, because the horizon was a flat line with
  a pink band; instanced grass tufts (four tapered blades per tuft, 2000 of them); and clutter clustered
  on building corners (barrels, pallets, crates), because a prop on a random face is often hidden behind
  the wall. Frames `v55-clutter.png` and `v55-horizon-tufts.png`.
- Lesson: a module-scope call cannot assign to a `let` declared further down the file (temporal dead
  zone). v50 called `buildHorizon()` above the declaration of `horizonRing`, the module threw on load,
  and the page sat on LOADING with `__fireline` undefined. Keep the mesh local to the builder.

## v56-v57: zone edge, held gun, marker rings (1 Jan, late)

Three of the toy tells the team listed, done while the review queue waits on the claude.ai cap:

- Zone edge (v56): the ground line was a 0.85-opacity hot pink ring 1.5% of the radius thick, which read
  as paint on the grass. It is now a 0.28-opacity thin line in a softer pink, and the curtain wall went
  from 0.55 to 0.32 opacity.
- Held gun (v56): the player's weapon was one black box. It is now five boxes - receiver, barrel,
  magazine, stock and grip - in a lighter gunmetal, so the silhouette reads as a firearm at hip scale.
- Marker rings (v57): the ring under each character was 0.75 opacity and 22cm wide. Both rings are now
  0.45 opacity and thinner, enemy in a softer red, player in a softer cyan. The team flagged the enemy
  ring as competing with the body; with the body now reading warm, the ring does not need to shout.

Frame: `v57-clutter.png` (working copy).

## Performance budget after the clutter pass (v57)

Measured in the cloud browser at 1280x720: 31 draw calls, 126k triangles, 21 shader programs. The
cloud browser rasterises in software, so the 3 fps it reports is not a device number and should not be
quoted as one; the budget is the thing to judge, and 31 calls with 126k triangles is small for a
mid-range phone. If a phone check later shows a frame rate problem, the levers in order are: shadow map
size, the 2000 tuft instances (cheap but not free), and the tree foliage blobs.

## v58-v59: the treeline ring follows the camera, and a feature check

- v58/v59: the ring was centred on the world origin, so a player near the map edge saw it only about
  55m away, where it read as a giant dark hill filling a third of the frame. It now follows the camera
  in x and z every frame, so it is always 178m out and always reads as distance.
- Two bugs in a row, both worth remembering. v58 changed nothing because the handle was declared as
  `var horizonMesh = null` *below* the `buildHorizon()` call: the assignment inside the builder ran
  first, then the declaration statement executed and wiped it back to null. `var horizonMesh;` with no
  initialiser fixes it. Same family as the v50 TDZ bug: module-scope order of execution, not logic.
- Frame: `v59-horizon-edge.png` (working copy), taken from (-140,-120), the worst case for the old ring.

### Feature check, driven on staging at v57 (1 Jan, late)

- Glider drop: match starts in phase `drop`, player `gliding` true, y 61.4 at 1.8s. Works.
- Gloo walls: pressing g on the ground deploys one, the counter drops 3 to 2, the wall renders, the
  "Gloo wall up" chip shows. Pressing g while still gliding does nothing, which is the intended guard.
- Minimap: 132x132 canvas, fully painted, zone circle and area name drawn.
- Revenge marker: needs a previous match where a bot knocked the player out, so it cannot be exercised
  on a fresh profile. Forced `match.revengeId` to a live bot and the red dot appears on the minimap, so
  the draw path works; the end-of-match bookkeeping that sets it is unverified until a real loss.

## Team review #8 - facades, vegetation, loot, clutter (Claude, claude.ai, 2 Jan 02:15)

Six images in one consult, four sections. Their words, verbatim:

> Section 1, facades: pass. Keep the grid (it suits a block like this) and the sign colour, but drop or
> shift the two windows crowding the door and give the sign some depth so it reads as an awning.
>
> Section 2, vegetation: pass. Crowns are close enough (vary blob size a bit more and lighten the darker
> green), and the trunks don't need branches or bark.
>
> Section 3, loot: pistol passes, medkit fails. The gun silhouette is clear, but the medkit is still a
> teal box and needs a bold white cross on top (I can't judge armour or gloo from image 4).
>
> Section 4, horizon and clutter: horizon passes, tufts and clutter fail. The ring reads as distant hills
> more than treeline (roughen its top), the tufts look like lone spikes (group them in clumps of 3-5),
> and the barrel and crate still look like primitives (add bands and slats, in groups of 2-3).
>
> Biggest remaining toy tell: the blank grey blocks, which now look unfinished beside the windowed
> buildings, so I'd fix those before the zone stripe or the gun.

Chat: https://claude.ai/chat/de91b8da-0bad-3a69-9799-60d95f503440
Frames sent: v44-facades, v46-trees-open, v46-trees-close, v49-loot-close, v55-clutter,
v55-horizon-tufts.

Work list in their order of priority:
1. The blank grey blocks - the plain obstacle boxes that got no facade treatment. Biggest tell.
2. Medkit: a bold white cross on the lid.
3. Tufts: clumps of 3-5 instead of lone spikes.
4. Barrels get bands, crates get slats, and they stand in groups of 2-3.
5. Treeline: roughen the top edge so it reads as trees, not hills.
6. Facades: move the two windows crowding each door, give the sign depth so it reads as an awning.
7. Vegetation: vary the blob sizes more, lighten the darker green.

## v60-v62: the team's fix list, first pass

- v60: every boxy structure now gets windows (not just tall `building` kinds), and every box gets a
  darker parapet coping along its top edge. The small window/first-floor numbers are derived from the
  block height, so a 2.5m shed gets one row at 1.05m rather than a row at 2.0m that pokes out the top.
  Doors and signs only go on blocks at least 3m tall and 3m wide.
- v61: the "blank grey blocks" the team called the biggest remaining toy tell turned out to be `rock`
  obstacles - boxes 5-9m across, 2.8-4m tall, painted flat grey. They are now dodecahedron boulders with
  per-rock rotation and four stone tones. Collision still uses the box in sim.js, unchanged.
- v62: tufts grow in clumps of 3-5 (460 clumps, up to 2000 blades) instead of evenly scattered singles;
  barrels got two hoops; crates got plank slats on top, bottom and corners; the treeline ridge gained a
  high-frequency component so its top is ragged; the tree greens are lighter and the crown blobs vary
  more in size.
- Still to do from the verdict: the medkit's bold white cross (needs a second white instanced mesh, since
  the loot material tints every instance), and moving the two windows that crowd each door.
- Frame: `v62-fixes.png` (working copy).

## Team review #9 - fixes for #8 (Claude, claude.ai, 2 Jan 02:41)

First follow-up round, two frames (the third failed to upload as a valid PNG, so they judged from the
loot frame). Verbatim:

> Fail: still foam, with big pale flat slabs and a smeared smooth-shaded crease in image 2, so try
> IcosahedronGeometry(r, 1) with jittered vertices, flatShading: true, a darker warmer grey and a few
> tufts at the base.
>
> Fail: at that shallow angle the cross is a white smear that could pass for a gun, so put a cross on all
> four sides too, or float an upright icon above the box.
>
> Pass: the leaning, uneven blades read as grass, though there are too few clumps to break up the flat
> ground.
>
> Barely, and no: the hoops show as faint dashes (probably poking through the barrel wall) and only one
> thin crate line is visible, so make both near-black and much thicker, set them clearly proud of the
> surface, and match the hoops' segment count and rotation to the barrel's.
>
> Yes, the building: one flat wall colour, frameless black rectangles for windows and a blank green sign,
> so add window frames and sills, a darker band at the base and at each floor, and something on the sign.
>
> I'd fix the boulders and the building first, because they fill far more of the screen than the props.
> Check the medkit on your actual phone, where it will look smaller than it does here.

Chat: https://claude.ai/chat/0d424def-f6e8-3a9b-a6ac-74173b2069b4

What landed from the previous round and what did not:
- plinth under rocks removed, boulder base sunk, rock made of three lumps - still fails, and their fix is
  specific: IcosahedronGeometry(r, 1), jittered vertices, flatShading, darker warmer grey, tufts at base.
- medkit cross enlarged and lifted - fails at a shallow angle; they want a cross on all four sides or an
  upright icon above the box.
- tufts with lean and height jitter - pass, but they want more clumps.
- barrel hoops and crate slats - barely visible: near-black, thicker, proud of the surface, hoop segments
  matched to the barrel.
- facades - through in #8, but now the wall reads flat: window frames and sills, a darker band at the base
  and at each floor, something on the sign.

Priority they set: boulders and building first, then props. The medkit gets checked on a real phone.

## Team review #10 - boulders, building, medkit (Claude, claude.ai, 2 Jan 03:46)

> Pass. Both read as rocks, especially in image 2 with the shadow under it, though the clean bottom edge
> would look more bedded-in with a few tufts against it.
>
> Pass, narrowly. The sills and bands give it depth, but I can't make out the light frames even close up,
> so check that they aren't buried in the wall or too close to its colour.
>
> Pass for the one at the right edge, where the green box and white cross are clear, but that's fairly
> close range, and the small teal shape near the far building is unreadable if it's a medkit too.
>
> The small pale object left of centre in image 2 (around x 455, y 412), which looks like a stray or
> floating piece of geometry; if it's loot, give it a clearer shape, a ground shadow or a pickup ring.

Chat: https://claude.ai/chat/c07d38ed-6a59-3a00-9b5c-ec840a09dc67
Frames: v68-building, v68-loot.

## v65-v69: boulders, building depth, medkit cross, loot on the ground

- v65/v66: rocks became IcosahedronGeometry(0.62, 1) with jittered corners, flat shading and warmer,
  darker stone tones. The first cut jittered each triangle corner separately, which tore the surface into
  spikes; jittering each *unique* corner once (quantised position key) fixed it. Base sunk to 0.30h so no
  cut edge shows at the grass line.
- v65: window frames, sills, a base band, a band at each floor line, and a light bar on the sign.
- v67/v68: the frames were first drawn 0.3mm behind the glass and 0.05m off the wall, which buried them;
  and before that they were in front of the glass and turned every window pale. They now sit 0.02m off
  the wall, 0.03m behind the glass.
- v65: medkit cross on the lid and on all four sides, carried by the cross geometry itself.
- v69: loot was floating at 0.62m with a 0.09m bob, which is what the team saw as a stray pale object;
  it now sits at 0.17m with a 0.03m bob, so pickups rest on the grass.
- Team verdicts: boulders pass, building passes narrowly, medkit passes at close range. Their next ask is
  a ground shadow or pickup ring for loot, and tufts against the boulder base.

## Team review #11 - props on the ground, crate, medkit (Claude, claude.ai, 2 Jan 04:45)

> (a) Pass for grounding: crate, barrel, pistol and medkit all sit on the ground, and no ring is needed.
> But the medkit fails as a medkit. I can't see a cross in image 4, only white shapes poking out from the
> base and side, so it looks like a toy truck or a box dropped on a gun. Put a large white cross on the top
> face and one on the front, and check nothing is clipping into it.
> (b) Still a frame. The panels are flat grey-taupe inside a near-black border, so it could be a cooler or
> a display case. Warm the wood and add one diagonal brace or two plank seams.
> (c) Barrel hoops are right. The crate rim is too heavy, so make it dark brown and a bit thinner. I can't
> see any slats.
> (d) In order of how much they hurt: ledges cut across the windows on the big building, on all three
> floors - looks like a bug; boulder grass too sparse, try clumps of 3 to 5 overlapping the rock; the pistol
> pickup is pale blue-white and reads as a plastic water gun, use dark gunmetal; the sign over the door is a
> blank white bar on green, give it a word or remove the bar.
> I wouldn't sign off until the ledges and medkit are fixed. The rest is polish.

Chat: https://claude.ai/chat/8de76696-465d-3a7d-be87-190c27cb6cba
Frames: v71-clutter-frame, v71-ground-frame, v71-* zooms.

## Team review #12 - ledges, medkit, crate (Claude, claude.ai, 2 Jan 04:54)

> (a) Pass on both. The ledges clear every window, and the medkit now reads instantly as a medkit.
> (b) Boards. The warm wood, brace and seams do the job.
> (c) One thing to check before you call it. In image 2, a dark gun barrel sticks out to the left of your
> character's head and seems to float, detached from the hands. It could be an aim or animation pose caught
> mid-frame, or the new gunmetal making an old offset visible. Look at it from the side: if the gun isn't in
> a hand, fix it. If it is, I'd sign off.
> Not blockers: base band - image 3 still shows a low ledge under the ground-floor windows on both sides of
> the door (that is the window sills, not the removed band); boulder grass better but faint at play
> distance, make the blades slightly taller if cheap; SUPPLY sign readable in a crop, very faint at full
> size, larger darker letters would help.

Chat: https://claude.ai/chat/8de76696-465d-3a7d-be87-190c27cb6cba
Frames: v74-clutter-frame, v74-loot-frame, v74-* zooms.

## v70-v74: props on the ground, ledges, medkit cross, crate, sign

- v70: loot sat at 0.17m but had no ground contact, so a pickup read as loose geometry. Every pickup now
  drops a soft contact disc (0.30m circle, 0.38 opacity) under it, scaled with the item. Tufts seed along
  boulder bases. Barrel hoops and crate slats became their own instanced meshes, proud of the body.
- v70 crate bug: the "slats" were two full plates covering the whole top and bottom, so a crate rendered as
  a near-black brick with a grey window in it. The team's #11 review caught the result. Rebuilt as corner
  posts plus a thin rim top and bottom.
- v71: hardware tone warmed off near-black (0x3a322a); crate body warmed to 0x9c7442; contact discs under
  barrels, pallets and crates; rims thinned and moved to their own dark-brown material (0x4a3626).
- v72: floor bands were on a fixed 2.35m cadence while window rows start at 2.0m and step 2.4m, so every
  band landed across a window. Bands now derive from the window rows (firstY - 0.86) and sit between them.
  Diagonal brace on every crate face plus two plank seams. Pistol loot colour to dark gunmetal. Boulder
  tufts became clumps of 4-6, half of them overlapping the rock's contact line. The bar over the door got a
  word: a 256x48 canvas texture reading SUPPLY.
- v73: the band at 0.42m ran straight across the doorway, the same bug as the ledges. Base band removed;
  floor lines only, and only between window rows.
- v74: the medkit cross was its own instanced mesh, and its matrix was being composed from the
  contact-shadow matrix (tmpV had already been reset to y=0.02 with identity rotation) instead of the
  item's. Every medkit's cross was lying on the grass beside the box, which is exactly the "white shapes
  poking out from the base and side" the team saw in #11. Fixed by copying the item matrix into lootMat
  before the shadow block overwrites the temporaries. End-face crosses dropped; lid cross widened to
  0.38 x 0.12, front cross 0.34 x 0.10.

Lesson: when one instanced mesh is positioned from the same tmpV/tmpQ/tmpS temporaries as another, any
intervening block that reuses those temporaries silently reparents the second mesh. Copy the matrix first.

Open after #12: the held gun. In the loot frame a dark barrel appears to float left of the character's
head. makeGun() parents the gun to the 'handslotr' bone when it finds it and otherwise falls back to a
fixed root offset of (0.28, 1.05, 0.42), which would look exactly like this. Needs an in-page check of
gun.parent before changing anything.

## v75-v76: held gun axis, sign letters, boulder clumps

- v75 held gun: the team's #12 check was right that the barrel sat beside the head, but the diagnosis was
  not parenting. An in-page probe found all 15 gun meshes are children of `handslotr` with local position
  `[0, 0.03, 0.1]` and rotation `[1.57, 0, 0]` - never detached. The rotation was applied on the wrong axis,
  so the gun lay across the body with the barrel pointing past the shoulder. Changed to
  `rotation.set(0, 0, Math.PI/2)`: the barrel now points forward out of the hand, level with the ground.
  Verified in the v76 gun crop.
- v75 sign: letters from thin grey to `bold 38px` in `#161a14` on the same 256x48 canvas. SUPPLY is legible
  in a crop and visible at full size on the building.
- v75/v76 boulder grass: blades taller (`sc * (1.25 + rnd*0.7)`) and the clump now wraps the whole stone
  (`9 + rnd*5` blades at `a0 + k/n * 2pi`) instead of sitting in a 1.6 rad arc that could fall entirely on
  the far side. Base crop shows tufts along the visible contact line.

Lesson: when a held prop looks detached, probe its parent and its rotation axes before editing the scene
graph. The gun was parented correctly the whole time; the axis was wrong.

## Team review #13 - gun orientation (Claude, claude.ai, 2 Jan 05:46)

> (a) Fail. The barrel points to the character's right, not forward. You're looking from behind, so a
> forward gun would be foreshortened and mostly hidden by the body, but image 2 shows its full side
> profile. The enemy's gun in image 1 sticks out sideways too. It looks like it still needs a 90 degree
> turn, probably about the hand's local up axis. Verify from directly above, where the barrel should run
> parallel to the facing direction. Check a long gun as well as the pistol, since all 15 share the slot.
> (b) Sign: pass. Grass: good enough, not a blocker. SUPPLY reads at full size.
> (c) Only the gun stops sign-off. Send one frame from behind and one top-down or side view. If the barrel
> follows the facing direction, I'd call the realism pass done.

## v77: the gun is aimed from the rig, not from a guessed euler

v75 set `rotation.set(0, 0, PI/2)` and v76 kept it. Both were guesses about a hand bone whose rest
orientation was never measured: one axis put the barrel across the body, the other put it along the hand's
local Y. The team saw the result from behind and called it a fail, correctly.

v77 removes the fixed angle entirely. In `makeGun`, after parenting, the code reads the character root's
world quaternion and the hand's world quaternion, takes the root's forward (+Z) and up (+Y) into hand space,
orthonormalises them and builds the basis:

    gun.quaternion.setFromRotationMatrix(new THREE.Matrix4().makeBasis(xi, yi, zi));

where `xi` is the character's forward expressed in hand space and `yi` its up. The gun geometry's barrel
axis is its local +X and the grip is local -Y, so this maps barrel to forward and grip to down by
construction, on any rig. It cannot land on the wrong axis again.

Measured in the running v77 build (dot of barrel direction with the character's own facing, 1.0 = forward):
player 0.988, nearest enemy 0.96. From behind the gun now shows the back of the receiver with the barrel
receding, instead of a side profile across the body.

Open from the same measurement: four of the characters measure -0.91, barrel pointing backwards on their
rig. Most likely those models face -Z at yaw 0 rather than the player's +Z, i.e. a facing bug rather than a
gun bug. Not confirmed; reported to the team rather than hidden.

Lesson (third time this bit me): never hardcode a rotation for a prop on an animated skeleton. Derive the
basis from the parent's world orientation at build time.

## v78: the aim is re-applied after every animation update

v77 aimed the gun once, at build time, against the hand's rest pose. The hand bone's orientation comes from
the animation clip, so the gun then rotated with the arm: the player happened to sit in a pose where the
barrel looked forward, while the enemies' barrels hung at 45 degrees. My v77 verification measured only the
player, which is why it passed a build the team could see was still wrong.

v78 extracts the aim into `aimGun(root, gun)` and calls it after every `mixer.update(dt)` in `syncChars`,
so each character's barrel is put back onto its own forward axis every frame. The gun stays in the hand for
position; only orientation is corrected. Cost is a handful of vector operations per character.

Verified on every character in the running build, not a sample: all 15 measure barrel-vs-facing 1.000,
barrel vertical component 0.00, grip straight down. Player holds a pistol, the nearest enemy a long gun, and
both align, because the aim is derived per character rather than tuned to one weapon.

Lesson: a one-off alignment against a rest pose is not a fix on an animated skeleton. And verify on every
instance, not the one that is convenient to measure.

## v79: the gun's barrel is its local Z, not its local X

The held gun geometry (`gunGeo`, line ~884) is built long in Z: body 0.10 x 0.13 x 0.55 centred at z=0.05,
barrel 0.05 x 0.05 x 0.42 out to z=+0.71, grip 0.07 x 0.16 x 0.12 at y=-0.13, stock at z=-0.30. Its
bounding box is 0.10 x 0.27 x 1.12.

v75, v77 and v78 all aimed the local X axis, which is the gun's 10cm width. That is why every dot product
said 1.000 while the gun visibly lay across the body, and why the debug bar drawn along "the barrel" ran at
right angles to the visible gun: the bar was the gun's width. The four characters that measured -0.91 were
the same mistake, not a facing bug.

v79 aims local +Z at the character's forward and local +Y at up, with X = Y x Z, re-applied after every
mixer update.

Position test (the one that cannot be fooled by a reference axis):
- muzzle vertex (+Z extreme) offset from the root (0.91, 0.54, -0.13); projection on facing +0.80m.
- stock vertex (-Z extreme) offset (0.02, 0.53, 0.55); projection -0.32m.
- head bone +0.96m up, projection 0.00.
So the muzzle is 0.8m in front of the body centre and the stock behind it. All characters measure
barrel-vs-facing 1.000, barrel vertical 0.00, grip up 1.00.

Lesson: check the geometry's bounding box before assuming which local axis is the long one. Three versions
of "fixed" went out on a wrong axis assumption, and every dot product I ran agreed with the wrong answer
because it was dotted against the same wrong axis.

## Team review #14 - SIGN-OFF (Claude, claude.ai, 2 Jan 06:44)

> (a) Pass. In the top-down view the barrel runs along the helmet crest, muzzle toward what I take to be the
> face. From behind, the gun is mostly hidden by the body, as a forward-pointing gun should be.
> (b) Yes, call the realism pass done. I have no blockers left.
> (c) For a later build: pistol size - at 1.12m with a long thin barrel it reads as a rifle; if that is the
> model labelled PISTOL, shorten it to about a third of that or swap the mesh. Other weapons - cycle through
> all 15 once, a correct long axis does not guarantee the muzzle is at the front end on every model.
> Backpedalling - check the legs do not visibly moonwalk when an enemy moves away while facing you.

## REALISM PASS SIGNED OFF - 2 Jan 2026, 06:44 IST

Build v79 on staging (fireline-dev), branch realism-pass at v79. Production main untouched at v25.

Carried forward as later-build items, not blockers:
1. Pistol reads as a rifle at 1.12m; shorten to roughly a third or swap the mesh.
2. Cycle all 15 weapons once and confirm the muzzle is the front end on each.
3. Confirm enemy legs do not moonwalk when moving away while facing the player.

Open items that need the user, not the team: the phone check (enemy at 34m and the medkit at distance on a
real mid-range phone) and the Firebase web config for Google sign-in.
