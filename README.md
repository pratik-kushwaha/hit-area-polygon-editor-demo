# Hit-Area Polygon Editor — Live Demo

**▶ Try it here: https://pratik-kushwaha.github.io/hit-area-polygon-editor-demo/**

This repository hosts the pre-built, deployable demo of the Hit-Area Polygon
Editor. It contains **only the production build** (a single self-contained
`index.html`) — the source code lives in the main repository:
[pratik-kushwaha/hit-area-polygon-editor](https://github.com/pratik-kushwaha/hit-area-polygon-editor).

## The problem

2D games and interactive apps often need **precise hit detection** on sprites.
By default, engines like PixiJS, Phaser, and Starling treat a sprite's entire
rectangular bounding box as clickable — so a character with transparent
padding around it responds to clicks and touches in empty space, and
overlapping sprites steal each other's input.

The fix is a **polygon hit-area**: a set of points that traces the visible
silhouette of the image. But engines expect these as raw coordinate arrays,
and hand-authoring them is painful — you end up guessing pixel positions,
reloading the game to check, and re-doing everything whenever the art or its
resolution changes.

## The solution

This tool makes authoring polygon hit-areas visual and fast:

- **Load an image** (drag & drop) and see it on a zoomable, pannable canvas.
- **Trace the silhouette** by clicking to add points, then drag points or
  insert new ones on edges to refine the shape.
- **Export normalized coordinates** — every point is a fraction (0–1) of the
  image's bounding box, so the same polygon works at any render size or
  resolution. `(0, 0)` is the top-left corner, `(1, 1)` the bottom-right,
  and the shape auto-closes from the last point back to the first.
- **Pick your output format**: a flat number array, a TypeScript `const`, or
  JSON — ready to paste into your engine of choice.
- **Work on multiple images** with tabs; your session persists in
  `localStorage` so nothing is lost on reload.

## Running the demo

Just open the link above — or download `index.html` and open it straight from
disk. The build is a single file with all JavaScript and CSS inlined, so it
works offline with no server and no install.
