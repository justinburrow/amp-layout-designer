# Amp panel layout

Browser tool for roughing out guitar amp panels. Parts go on a blank canvas first; the chassis grows when an added part needs room, and Fit to parts trims it. Fixing a dimension (existing chassis or a maximum) is the secondary workflow.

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
- `#top` is the toolbar for anything that acts on the whole layout; `#set` is its spacing and padding panel. The sidebar (`#side`) is only for the selected part or group. Zoom stays with the view tabs. Pinching over a drawing zooms the drawing, and pinching elsewhere on the page is blocked, because it magnified the whole browser tab. Both side panels collapse to an icon (`folds`, classes `nl` and `nr` on `main`).
- `LIB`: parts, all in mm. Field meanings are in the comment above it. `src` says whether a size is from a listing or only typical; keep that honest.
- `TREE`: parts-list categories. A part's `k` sets both its drawing and its category.
- `KN`: knob presets. `RU`: clearance rules and defaults. `CTRL`: the kinds a hand operates.
- `shp`, `outs`, `ins`: part to shapes. `gap`: distance between two shapes, negative when they overlap.
- `box`: panel coordinates to chassis space.
- Chassis size is stored in `S.box`. Moving, rotating or swapping parts never changes it; `stop` holds dragged and nudged parts at the edge clearance. Only `grow` (add, duplicate), `fit`, `pull`, `respace` and a typed size change it. `need` is what the parts ask for on every panel at once: the smallest size that passes `check`, using `clash` (sizes that bring two panels' parts too close) and `past` (the first size outside those). If you change a clearance in `check`, change `clash` too. `S.lock` marks fixed dimensions. `S.set` is the size without growth caused by spacing, so easing the spacing returns to it.
- Spacing layers: `S.r` is the layout's spacing, `S.gs[id].cf` a group's own (absent: it follows its parent), `S.r0` the proportions `scaled` keeps. `rulesAt(path)` gives the rules of a layer; two parts use the innermost group they share.
- `respace` changes a spacing value and moves placed parts with it; `flow` does one layer. Every sideways gap keeps its slack over the rule, groups move as blocks, heights stay. `hold` (on a part, or in `S.gs` for a group) locks a unit in its layer against this. Dragging still moves it. `reset` unlocks a unit and puts it back on its row at the layer's spacing.
- `clear` is physical clearance only. `roomy` adds comfortable spacing (`cf`) between two hand controls; adding and duplicating use `roomy`.
- `check`: builds the issue list. `hit` and `tight` are physical, `use` is closer than comfortable, `ref` is a schematic ref on more than one part.
- Schematic refs: a placed part's `refs` lists the KiCad references it stands for (RV1, SW2), for a future netlist import. Optional, and a blank one is never flagged. The function `refs` cleans typed or loaded values, `claims` maps each ref to its parts. Swapping and changing panel keep them; a duplicate starts blank.
- `#prob` in the toolbar counts `hit` and `tight` and jumps to the list. A red dot on a tab means a collision on that panel.
- `insert`: a new part goes straight after the selected one and unlocked units to its right slide along, in every group layer. If a locked unit blocks it, nothing moves and the part goes to the first free spot, as it does with nothing selected.
- `table`: the Parts list tab. `tab` is `front`, `rear`, `top`, `3d` or `list`; only the first three are panels, so test `SF[tab]` before using it as one. Table fields carry `data-c`, and each row `data-r1` with the part's id.
- `swap`: changes a placed part's type, keeping position, label and knob.
- Groups: a part's `g` lists the groups it sits in, outermost first; `S.gn` holds names. `inG` is the group being edited inside. `units` turns parts into what one click selects at that level (a loose part or a whole group), and align, space, pack, rotate and duplicate all work on units.
- `rowY`: a group's main row, the height most of its parts share. Rows align on it, so an offset switch does not pull the pots off line.
- `off`: distance from the panel to the body, for chassis blocks (`blocky`). A board sits on standoffs and may pass behind other parts; `zgap` is the distance in depth.
- `S.name`: the layout's name. It also names saved files (`file`).
- `store`: autosave. `#fail` stays up while the browser refuses to save.
- `base`: what a part's typed position is measured from: panel edges or another part.
- `rot` turns a whole part, `turn` only its body behind the panel (`act.turn`, round holes only). `ins`, lugs, screw holes and the drill template use `brot`; the front uses `frot`. `LEVER` lists kinds whose front follows `turn`: toggles only. Knob pointers always point up, by Justin's choice.
- `pull`: dragging a chassis edge. `slack` is the room on a side beyond the edge rule, `push` moves a side.
- `tools`: the icon toolbar for the selection, drawn from `ICON`. The padlock toggles `hold`.
- `face`, `back`: the 2D drawing of each kind from outside and from the wiring side.
- Label view: `view` is `ctl` (Controls) or `lab` (Labels); `labv()` is true while labels are showing. Two views of one panel, not two layouts. Parts are locked in it by Justin's choice, and whole-layout controls that move parts (class `ctl`) are hidden. All of its code sits in one block, from the LABEL VIEW comment to ACTIONS. `lsel` is its selection, separate from `sel`.
- Label styles: `styleAt` layers `DEF`, `S.st[panel]`, each group's `S.gs[id].st`, then the label's own `lb.st`. A missing key follows the layer above. `STY` lists every style key with its check: add a new one there, in `DEF` and in `styleUI`. `scope` is the layer the form edits.
- `marks`: everything printed on a panel with its measured box. Drawing, `checkLabels` and export all use it. Issue type `lab` is a label covered by a part, touching other text or off the panel; it is never counted as a clearance problem.
- `S.items`: text, lines, boxes and artwork that belong to the panel and stay put when parts move. A part's label belongs to the part (`lb`: x, y offset, hide, st).
- `ART`: imported SVGs, kept out of `S` so undo stays small. They autosave under their own key and `full` puts them in saved files. `readSvg` removes scripts and outside links; every SVG goes through it, including ones in opened files.
- `panel`: the plain panel drawing in layers, shared by the Label view and `panelFile` (SVG export). `solid`: the plain drawing of one part, shared with `draw`.
- Fonts: CSS uses any installed font by name. The full list needs the browser's local-fonts permission (`canList`); claude.ai's frame does not pass it on, so there `COMMON` fonts found here are listed and any name can be typed. A copy of `index.html` opened directly in Chrome or Edge can list them all.
- `draw3`: 3D view, three.js 0.128.0 loaded from jsDelivr on first use.

## Coordinates
- `x, y` are in the part's own panel as seen from OUTSIDE, y down.
- Rear panel x is mirrored when converted to chassis space.
- On the top panel, y = 0 is the front edge and y is negative toward the back.

## Things to know
- `give` saves files. On claude.ai it uses `window.claude.use('downloads')`; anywhere else it does a plain Blob download.
- Layouts autosave to localStorage under `amp-panel-layout-1`. localStorage is per site, so move a layout with Save / Open.
- `clean()` validates every loaded file. Any new part field must be added there or it is dropped on load: to `cp()` if it belongs to the part type, to `clean()` itself if it belongs to the placed part (`lab`, `refs`, `up`, `hold`, `turn`, `lb`, `g`). `np` is capped at 9.
- `VER` is the file version. Raise it when an older copy of the page would drop something from a new file; opening a file from a newer version shows a warning.
- `ok` marks a part confirmed. Swapping resets it to whatever the new part carries: rough for built-in parts, confirmed for one saved while confirmed.
- `tidy()` runs on every commit and dissolves groups left with one member. A group never spans two panels.
- Labels in Controls are a fixed size on screen. Real type sizes are in the Label view.
- Checks between different panels treat round parts as boxes, so they err on the safe side.
- Saved parts cannot yet be removed from the parts list.

## Not verified
Mini toggle bodies, 16mm and 9mm pots, IEC inlets, small rockers, the LED bezel and the RCA jack use typical sizes. Replace them with measured ones.
