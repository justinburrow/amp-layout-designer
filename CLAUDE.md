# Amp panel layout

Browser tool for roughing out guitar amp panels. Parts go on a blank canvas first; the chassis size follows from them. Fixing a dimension (existing chassis or a maximum) is the secondary workflow.

Live copy: https://claude.ai/artifact/LyPbmpBqpNjZoD7LAsCemq (private to its owner). It does not update when this repo changes: publish `index.html` to it as part of each change.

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
- `KN`: knob presets. `RU`: clearance rules and defaults. `CTRL`: the kinds a hand operates.
- `shp`, `outs`, `ins`: part to shapes. `gap`: distance between two shapes, negative when they overlap.
- `box`, `chassis`: panel coordinates to chassis space, and automatic sizing.
- `clear` is physical clearance only. `roomy` adds comfortable spacing (`cf`) between two hand controls; adding and duplicating use `roomy`.
- `check`: builds the issue list. `hit` and `tight` are physical, `use` is closer than comfortable.
- `swap`: changes a placed part's type, keeping position, label and knob.
- Groups: a part's `g` lists the groups it sits in, outermost first; `S.gn` holds names. `inG` is the group being edited inside. `units` turns parts into what one click selects at that level (a loose part or a whole group), and align, space, pack, rotate and duplicate all work on units.
- `rowY`: a group's main row, the height most of its parts share. Rows align on it, so an offset switch does not pull the pots off line.
- `base`: what a part's typed position is measured from: panel edges or another part.
- `rot` turns a whole part, `turn` only its body behind the panel (`act.turn`, round holes only). `ins`, lugs, screw holes and the drill template use `brot`; the front uses `frot`. `LEVER` lists kinds whose front follows `turn`: toggles only. Knob pointers always point up, by Justin's choice.
- `pull`: dragging a chassis edge. Adds to `S.pad` (extra padding, on top of the edge rule), or resizes a fixed dimension.
- `face`, `back`: the 2D drawing of each kind from outside and from the wiring side.
- `draw3`: 3D view, three.js 0.128.0 loaded from jsDelivr on first use.

## Coordinates
- `x, y` are in the part's own panel as seen from OUTSIDE, y down.
- Rear panel x is mirrored when converted to chassis space.
- On the top panel, y = 0 is the front edge and y is negative toward the back.

## Things to know
- `give` saves files. On claude.ai it uses `window.claude.use('downloads')`; anywhere else it does a plain Blob download.
- Layouts autosave to localStorage under `amp-panel-layout-1`. localStorage is per site, so move a layout with Save layout / Open layout.
- `clean()` validates every loaded file. Any new part field must be added there or it is dropped on load: to `cp()` if it belongs to the part type, to `clean()` itself if it belongs to the placed part (`lab`, `up`, `turn`, `g`). `np` is capped at 9.
- `ok` marks a part confirmed. Swapping resets it to whatever the new part carries: rough for built-in parts, confirmed for one saved while confirmed.
- `tidy()` runs on every commit and dissolves groups left with one member. A group never spans two panels.
- On-screen labels are a fixed size on screen and are not part of any clearance check.
- Checks between different panels treat round parts as boxes, so they err on the safe side.
- Saved parts cannot yet be removed from the parts list.

## Not verified
Mini toggle bodies, 16mm and 9mm pots, IEC inlets, small rockers, the LED bezel and the RCA jack use typical sizes. Replace them with measured ones.
