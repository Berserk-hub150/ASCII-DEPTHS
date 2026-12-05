# ASCII DEPTHS

**No textures. No sprites. Just characters.**

A small first-person dungeon escape game rendered entirely in printable ASCII. Find three keys, unlock the exit and escape a procedurally generated maze. The viewport is a grid of text rendered with HTML and CSS, using a JavaScript raycaster, distance shading, and depth-tested ASCII objects. The world is a 2D grid projected into a 3D first-person view (a classic 2.5D engine).

## Play

Open `index.html` in a desktop browser. No installation, build step, images, libraries, server or network connection is required. The same file can be hosted on GitHub Pages from the repository root.

| Control | Action |
|---|---|
| W / S or Up / Down | Walk forward / backward |
| A / D | Strafe |
| Left / Right or Q / E | Turn |
| Drag viewport | Turn |
| M | Toggle map |
| R | Restart same maze |
| New maze | Generate a new maze |

Touch controls are also available. Keys (`K`) are collected automatically when approached. The locked exit appears as `X`, and becomes `E` after collecting all three keys. The optional map reveals the whole maze. Each level has a numeric seed: add `?seed=42` to the page URL to reproduce a specific level.

## Engine

- Seeded randomized depth-first maze generation, with additional loops.
- Breadth-first reachability and objective placement.
- Grid DDA raycasting, perpendicular depth, wall seams and distance-based glyph shading.
- Depth-tested key/exit glyph shapes and collision detection.
- 100 × 36 character desktop viewport; smaller responsive viewport on phones.
- No WebGL, canvas, image assets, external dependencies or telemetry.

## Development

Node.js 20+ is only required for the tests:

```bash
node --test tests/engine.test.cjs
```

The tests cover deterministic generation, reachability across 100 seeds, ray distances, collisions, key collection, exit gating, map markers and printable ASCII rendering. Browser smoke testing checks rendering, movement, map toggling and restart. The game has no audio, enemies, weapons, vertical levels or multiplayer in v0.1.0.

## Deploy

On GitHub, open Settings → Pages → Deploy from a branch → main → / (root). The website is entirely contained in `index.html`.

MIT license.
