# HK Sky Flight — V1 Prototype

A stylised 3D endless flight-dodging game over a procedural Victoria
Harbour corridor: auto-forward flight, steer to dodge towers, cranes and
bridge decks, one hit ends the run, distance is your score.

Art direction follows the style study of a certain sky-isles page —
low-poly 3D, soft hand-painted feel, rounded forms with no hard black
outlines, gentle fog — with an original palette (teal sky `#2E9AA6`
grading to a peach horizon `#F2B880`, verdigris `#5FA8A0`, grass green
`#7DBE4A`, cream stone `#E8E0D0`, honey gold `#D9A441`, and a mustard +
scarlet `#C0392B` hero accent). **Every model and texture is generated
in code** (primitives + canvas textures). No external assets are used.

## Run it

```bash
npm install
npm run dev      # http://127.0.0.1:5173
npm run build    # production build into dist/
npm run preview  # serve the build at http://127.0.0.1:4173
```

## How to play

- **Steer:** arrow keys or WASD. On touch screens / with the mouse,
  **drag** to steer. Movement is smoothed and the craft banks into turns.
- **Dodge:** shore towers that jut into the channel, centre spires,
  dock cranes and bridge decks (fly under or over them). Every obstacle
  row leaves a fair gap.
- **Speed:** rises slowly as you fly; the − / + capsule nudges it.
- **Camera:** `V` or the capsule button toggles Quarter / Chase view.
  Scroll widens the lens (FOV).
- **Pause:** `P` / `Esc` or the Pause button. **Hide UI:** `H`.
- **Time of day:** capsule at top-right (or cycle with `T`) — Sunrise,
  Daylight, Golden hour (default), Sunset, Starlight. Starlight brings
  out stars and lit windows.
- **Game over:** shows your distance and best (kept in `localStorage`);
  press Enter or "Fly again" to restart instantly.

## Code structure

| File | Role |
| --- | --- |
| `src/main.js` | Game state machine, input, camera, main loop |
| `src/scene-data.js` | **Replaceable scene-data layer**: corridor config, palette, time-of-day presets, shore-building generator, obstacle row patterns |
| `src/world.js` | Sky dome, lights, harbour water, pooled shore skylines, mountain silhouettes, clouds, time-of-day blending |
| `src/player.js` | Procedural sky skiff + traveller + waving scarf, flight physics, banking |
| `src/obstacles.js` | Pooled obstacle rows (towers / decks / cranes), AABB collision |
| `src/ui.js` | All DOM/HUD wiring (capsule UI, start / game-over screens) |

Everything is pooled and recycled around the player — buildings,
mountains, clouds and obstacle rows are reused, never endlessly created.

## Swapping in real Hong Kong geographic data

The renderer consumes only plain descriptors, so real data slots in at
`src/scene-data.js`:

1. Convert official open data (Lands Department / CSDI / data.gov.hk —
   building footprints with heights, coastline, terrain) into a compact
   JSON of `{ x, z, w, d, h, colourIdx }` records in corridor space.
2. Replace `makeShoreBuilding()` with a loader that streams those
   records by z-window; `world.js` already recycles by z.
3. Replace `OBSTACLE_PATTERNS` with rows derived from real footprints
   that intersect the flight corridor (same `{ dx, w, h, yBase, kind }`
   box shape), and add a terrain mesh for the coastline/hills in
   `world.js` where the silhouette mountains now sit.

## Known limitations (V1)

- Collision is AABB-based; the bridge pylons are decorative only.
- No sound yet; the mute/music layer is a later pass.
- Menu attract mode flies the corridor without obstacles; obstacles
  spawn when a run starts.
- Headless screenshot capture doesn't work in the build VM
  (SwiftShader renderer limits) — verify visuals in a real browser.
  A headless DOM smoke test confirms the app boots and renders its
  first frame (loading screen completes).
