# Amp panel layout

Browser tool for roughing out guitar amp panels. Parts go on a blank canvas first; the chassis size follows from them. Fixing a dimension (existing chassis or a maximum) is the secondary workflow.

Live copy: https://claude.ai/artifact/LyPbmpBqpNjZoD7LAsCemq (private to its owner). It does not update when this repo changes.

## Why it exists
- CAD with STEP models is too slow for a first draft. Simple envelopes (hole, front, body, lugs) answer the clearance questions.
- DIYLC shows parts from one side only. This always pairs the outside view with the mirrored wiring side.
- A layout must account for lug access and wiring room, not just how the front looks.

## Working preferences
- Keep the code readable and hand-editable. Adding a part must stay a one-line edit.
- Offer the simpler approach when it meets the goal. Keep replies brief.

## Layout of index.html
Everything is in one file: no build step, plain script. Open it in a browser to run it.
- `LIB`: parts, all in mm. Field meanings are in the comment above it. `src` says whether a size is from a listing or only typical; keep that honest.
- `TREE`: parts-list categories. A part's `k` sets both its drawing and its category.
- `KN`: knob presets. `RU`: clearance rules and defaults.
- `shp`, `outs`, `ins`: part to shapes. `gap`: distance between two shapes, negative when they overlap.
- `box`, `chassis`: panel coordinates to chassis space, and automatic sizing.
- `check`: builds the collision and tight-spacing list.
- `face`, `back`: the 2D drawing of each kind from outside and from the wiring side.
- `draw3`: 3D view, three.js 0.128.0 loaded from jsDelivr on first use.

## Coordinates
- `x, y` are in the part's own panel as seen from OUTSIDE, y down.
- Rear panel x is mirrored when converted to chassis space.
- On the top panel, y = 0 is the front edge and y is negative toward the back.

## Things to know
- `window.claude.use('downloads')` exists only on claude.ai. Outside it, Save layout and Drill template report that downloads are unavailable. A plain Blob download is needed as a fallback.
- Layouts autosave to localStorage under `amp-panel-layout-1`. localStorage is per site, so move a layout with Save layout / Open layout.
- `clean()` validates every loaded file. Any new part field must be added to `cp()` or it is dropped on load. `np` is capped at 9.
- Checks between different panels treat round parts as boxes, so they err on the safe side.
- Saved parts cannot yet be removed from the parts list.

## Not verified
Mini toggle bodies, 16mm and 9mm pots, IEC inlets, small rockers, the LED bezel and the RCA jack use typical sizes. Replace them with measured ones.
