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
