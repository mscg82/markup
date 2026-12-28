# Project instructions: Markup (serverless image-annotation web app)

These instructions are for Claude Code working in this repository. If the repository has a `CLAUDE.md`, it should only
contain `@PROJECT_INSTRUCTIONS.md` so this file stays the single source of truth. `README.md` is the user-facing
documentation; this file is the developer reference. Where this file and the code disagree, the code wins: fix this
file.

## Goal

Maintain and extend "Markup", a fully client-side web app for drawing over a background image. Static hosting only; all
logic and state live in the browser. Primary target: Chrome (desktop and Android, including an old Chrome 106 tablet
without a hardware keyboard); it must also work on other mobile browsers (Firefox on Android tablets included).

## Working rules (owner's conventions)

### Versioning

The current application version is stored in the variable `APP_VERSION` in `js/markup.js`.
When the owner announces that a new development cycle has begun, create a new branch, out of branch `origin/main`, named
as the current application version incremented by one. In the new branch, change the values of `CACHE` in `sw.js` and
`APP_VERSION` in `js/markup.js`, incrementing both together.
Push the branch to `origin` soon after the version has been updated.

When the owner announces that a new development cycle has finished, create a pull request to merge the current version
branch into `origin/main` and switch back to branch `main`.

### Pull requests (opened by the bot account)

The owner reviews and approves pull requests with their own account, so they must be opened by the bot account, not with the
session's own GitHub sign-in (in Claude's cloud sessions every GitHub API call is signed in as the owner, whatever token
is sent). Push the branch as usual, then dispatch `.github/workflows/open-pr.yml` (it must be on `main`) with
`mode=open` and `head`, `base`, `title`, `body`; it opens the PR with the `BOT_PR_TOKEN` Actions secret, assigns the
owner and requests their review. `mode=check` only verifies the token (see the run summary). Then find the new PR in the
repository's pull request list.

### Rollback points (git)

- "Create a rollback point" = create a git tag `rollback/<short-name>` (or a branch, if the owner asks for one) on the
  current commit, after making sure the working tree is committed. Tell the owner the name.
- "Rollback to the rollback point" = restore the files to that tag, in a new commit (do not rewrite published history),
  and say what was undone.
- "You can delete the rollback point" = delete that tag (local and, if it was pushed, remote). Never delete one on your
  own initiative.
- Do not create a `rollback/` folder in the working tree.

### Making changes

- Edit the existing files; do not rewrite them. Say which files changed.
- One feature or fix per commit, with a clear message. Do not commit or push unless asked.
- Keep `README.md` (user-facing features and limits) and this file (developer notes) current in the same change as the
  feature.
- Do not guess when the decision is the owner's: if a request is ambiguous in a way that changes behaviour (a threshold,
  whether to revert only a version number or a whole change), ask one short question. Otherwise decide, and say what you
  decided.
- Say plainly what was not tested on a real device. Automated checks (headless Chromium with the mouse) do not cover
  touch, a real clipboard from another application, or the on-screen keyboard; the owner tests on real devices.
- Unreleased data formats need no migration code, but formats that were already published (status/snapshot `version:1`,
  legacy `markup.prefs`) must keep importing.
- Do not re-add features the owner had removed (for example initialising the save file name from the opened image's
  name: on Android the picker returns a numeric media ID, so it was dropped; and the attempt to hide Chrome's suggestion
  bar on text inputs, which cannot be done).

### Code and text conventions

- When converting a value to a number with unary plus in an assignment, always write `a=(+b)`, never `a=+b`, so it is
  not mistaken for `+=`.
- All user-visible text lives in `locale/*.json`: never hard-code text in HTML or JS. Add a key to `locale/en.json` and
  use `data-i18n*` attributes or `t()`. `locale/en.json` and `locale/it.json` must keep **identical key sets**. Do not
  retranslate existing Italian strings on your own (the owner set several: "Stencil", "Segno a X", the confirmation
  messages).
- Never use the browser's `confirm()`, `alert()` or `prompt()`: use `askConfirm()` and `showAlert()` (see below).
- License: GPL-3.0-or-later (`LICENSE` holds the verbatim GPLv3 text). Every source file (`js/*.js`, `css/style.css`,
  `sw.js`, `index.html`) starts with the GPL notice ("Copyright (C) 2026 Giuseppe Miscione", "either version 3 of the
  License, or (at your option) any later version") and `SPDX-License-Identifier: GPL-3.0-or-later`; give new source
  files the same header. The JSON locale files and the manifest cannot hold comments, so they have none.
- Keep the UI compact and touch-friendly (minimum 36 px tap targets), and working on narrow screens.
- Always wrap `localStorage` access in try/catch and warn the user if saving fails.

### Testing approach

- Serve the folder (`python3 -m http.server 8123`) and drive it with headless Chromium through Playwright.
  `js/markup.js` is wrapped in `i18n.ready.then(()=>{...})`, so nothing is global: test through the UI and read
  `localStorage` (`markup.bg`, `markup.ops`, `markup.prefs`, `markup.settings`, `markup.snapshots`, `markup.names`,
  `markup.toolbar`).
- Two quick taps at about the same spot start the temporary-zoom gesture and pop the first tap's op: wait about 1 s
  between clicks in tests.
- Stencil geometry is in image pixels; make the boxes really overlap when testing Murdoku. Set Murdoku mode on after
  placing the setup stencils.
- The width box lives in a popup at narrow widths: test the left toolbar at a wide, tall viewport.
- To test the app's own boxes, check `#msgDlg` and click its buttons; no native dialog must appear.

## Files

`index.html` (markup), `css/style.css`, `js/markup.js` (app logic), `js/colorpicker.js` (custom color picker),
`js/i18n.js`, `js/diag.js` (optional touch diagnostics), `locale/languages.json` (selectable languages) and
`locale/*.json` (strings), `sw.js` (service worker, must stay in the root for scope), `manifest.webmanifest`, `img/`
(favicon.ico/svg, icon-48/96/144/192/512, icon-maskable-512, apple-touch-icon), `LICENSE`, `README.md`.

## Architecture rules

- No backend, no build step, no external dependencies. Keep the structure: markup in `index.html`, styles in
  `css/style.css`, logic in `js/markup.js`.
- The background is an unmodifiable canvas (downscaled to max 2400 px). Drawing goes on a separate transparent layer
  canvas.
- History = list of vector operations
  `{t: pen|brush|airbrush|line|arrow|rect|circle|star|erase|fill|frame|scale|crop|stencil, c, w, points...}`. Undo pops the last op and
  replays the rest. The eraser is an op using `destination-out` on the drawing layer only. A fill is stored as seed +
  tolerance and recomputed on replay.
- Zoom/pan = scale + offset (s, ox, oy) applied at render time. Pointer events for mouse/touch/pen; two-finger pinch
  zooms and pans; Move tool, Space, right/middle mouse and arrow keys also pan.
- Clear button: click = clear drawing (keeps the resize/frame/crop ops in the history; only non-resize ops are removed),
  long press (700 ms) = also remove the background; both ask for confirmation and are not undoable.
- Export: merge background + layer at full resolution to JPEG (`mergedCanvas()`).
- `localStorage` keys: `markup.bg` (JPEG data URL), `markup.ops` (operations JSON), `markup.prefs` (color, colors,
  widths, sharp, fillMode, pin), `markup.settings`, `markup.snapshots`, `markup.names` (last file names for Save JPEG / Export status;
  forgotten when the canvas is cleared or replaced), `markup.toolbar`.
- Offline: `sw.js` uses stale-while-revalidate. When a cached file is added, add it to `ASSETS`. After a deploy users
  must reload twice to get the new version.
- Icons: Firefox Android ignores SVG for shortcuts, so keep raster icons and `favicon.ico` declared before the SVG in
  `<head>`.

## Feature notes

### Snapshots

Stored in `localStorage` `markup.snapshots` (array of `{id,name,created,enc,data}`; `data` = deflate+base64 of JSON
`{operations,preferences}`, `enc` 'deflate', or plain JSON with `enc` 'json' when `CompressionStream` is missing). The
background is NOT stored: it is always `markup.bg`, valid because every action that replaces the background calls
`resetSnapshots()` (Open image, Paste, Empty image, Clear short/long, Import status). Restoring a snapshot only replaces
ops/preferences and replays. Entries in older formats are dropped at load.

### Touch diagnostics and palm rejection

- `js/diag.js`: optional touch-diagnostics panel, enabled by `settings.diag`. It listens on `window` in the capture
  phase (passive) and never changes events. `markup.js` tells it about changes with the `markup:diag` event; its close
  button fires `markup:diag-closed`.
- Palm rejection lives in `js/markup.js` (`palmOn`, `palmDown`, `palmUp`, `palmReset`; `settings.palm` default false,
  `settings.palmMs` default 250). Every hook is guarded by `palmOn` first so the off state costs one boolean test;
  rejected pointers are kept in `palmRej` and never enter `ptrs`. Size ratios (0.6, 1.8) and the 1 s after-window are
  constants, not settings.

### Resize operations, crop and spotlight

- Resize operations are `frame`, `scale` and `crop` (`{x,y,w,h}`); `isResizeOp()` lists them and `bgStep(b,o)` computes
  the background after one of them. They can only precede drawing marks. `replay()` starts from `bgCache` (the
  background after the leading run of resize ops, valid while `bg0` and those op objects are unchanged), so drawing-time
  replays never redo resizes; call `syncBgCache()` after applying a resize op directly. Crop mode state is the `crop`
  variable (cleared by replay/setBackground/render without bg).
- Resize background: the 'scale' op carries `s` (0 legacy bicubic, 1 normal, 2 strong = Lanczos-3 + clamped unsharp).
  **Never change what `s=0`/missing produces**, because saved histories replay it. The resampling is plain function
  declarations (`lanczos`, `cubic`, `cubicWeights`, `unsharp`, `resamplePixels`, with no outside dependencies) so
  `resampleAsync()` can build a Web Worker from their `toString()`. `applyScaleDialog()` shows the `#busy` overlay
  (spinner + Cancel), runs the worker, stores the result in `scaleCache` and then applies the op, which finds it cached.
  Without Worker support it falls back to the synchronous `resampleCanvas()`. Replaying a history that contains a scale
  op uses the worker too (startup restore, Import status, snapshot restore, undo and redo: see Background replay).
- Spotlight: the crop selector (`crop` object, `startSelect(kind)` with `cropKind` 'crop'|'spot') also creates the
  spotlight; the floating box is `#spot` (`spotBox`/`spotCv`, state `spot`), created by `createSpot()`, a live view (not
  a picture): `drawSpot()` redraws it from `bg`/`L` (scheduled by `render()`), and `spotRect()` shifts its region
  through the frame ops in the history (`resizeChain()`) so it follows Resize frame and its undo/redo; any scale/crop op
  or a new `bg0` closes it via `dropSpot()`. Never stored in ops/status/snapshots. The global `canvas` CSS rule is
  overridden for `#spot canvas`.
- Drawing through the spotlight: `onDown`/`onMove` (the canvas pointer handlers) are also attached to `#spotCv`;
  `viaSpot` (set at the top of each handler) switches `toImg()` to the box's mapping (`spotRect()`), `spotId` is the
  pointer drawing through it. Gestures (pinch, pan, temp zoom/move, eraser outline) stay canvas-only.

### Stencils

- Op `{t:'stencil',k:'x'|'circle'|'tri'|'square'|'char',ch?,lt?,c,w,cx,cy,d?}`; the box is a square of side `w` centred
  on (cx,cy); stroke thickness is a fraction of `w` (`ST_X`, `ST_RING`, `ST_TRI`) so the filled/empty ratio stays
  constant.
- Two letter stencils: menu items `data-k="char"` (Letter 1) and `"char2"` (Letter 2). Both create ops with `k:'char'`
  (the saved format is unchanged); Letter 2 has `lt:2`, Letter 1 has no `lt` (`validOp` accepts `lt` only as 2 on a
  char). The UI keys `stencil.char` and `stencil.char2` give each its own width and color. The typed character
  (`stencilChar`) is shared. The character input asks for capitals with `autocapitalize="characters"` (a hint only).
- Deletion: any erase op or stencil op may carry `d:[indices of stencil ops]` it deleted. When such an op is drawn (live
  commit, `replay()`, redo) `wipeStencils(d)` redraws those stencils with `destination-out`, 1 px wider
  (`drawStencil(c,o,g)`), BEFORE `drawOp`, so the deletion happens at its own place in the history: earlier fills and
  strokes saw the stencil, later ones do not, and whatever the stencil covered is cleared too. `deadStencils()` collects
  `d` from every op (plus the live one) so already deleted stencils are not hit again. Deletion, undo and redo are one
  history step. `validOp` accepts `d` on erase and stencil ops.
- Murdoku mode (`settings.murdoku`, checkbox `#setMurdoku`): when a stencil is committed in `end()`, `murdokuHits(o)`
  lists the stencils to delete and stores them as `d` on the stencil op. Nothing is deleted while dragging (the preview
  is on the overlay only). Rules (overlap = strict, `|dx|<(w1+w2)/2` and the same for y):
    - X mark: every live non-X stencil whose box overlaps it.
    - Letter 1: every live stencil of any kind whose box overlaps it (X marks and other Letter 1 included), plus every
      live Letter 2 with the same `ch` anywhere.
    - Letter 2 and other stencils: no side effects.

### Multi-tool buttons (Freehand, Shapes, Stencils)

- `SUB_GROUPS` lists the groups (`pens`, `shapes`, `stencils`); the elements are `#<group>Btn`, `#<group>Icon`,
  `#<group>List` and `#<group>Menu`. `dropMenu(group)` drives each of them. A click opens the menu only when a sub-tool of the group is in use
  or none was ever chosen; otherwise it selects `lastSub[group]`. A long press (`longPress()`, 600 ms) always opens the
  menu. A click with the menu open closes it.
- `lastSub` is set by `selectToolButton()`. `lastSub.pens` starts as the pencil and `lastSub.shapes` as the line, whose icons the buttons show;
  `lastSub.stencils` starts as null. It is not saved, so a reload starts again from there.
- Selecting a letter stencil this way reuses `stencilChar` without the dialog; the menu item still asks.

### Brush and airbrush

- Ops `{t:'brush'|'airbrush',c,w,r,p}`: like `pen`, plus `r`, the integer seed of the stroke's random numbers.
  `strokeStart()` paints the first point and returns the state, `strokeStep()` paints one segment. Live drawing (state in
  `liveStroke`) and `drawOp()` make the same calls, so a replay gives the same pixels. **Never change what a given op
  produces** (order of the `rnd()` calls included), because saved histories replay it.
- Everything depends on the distance travelled, not on time: no timers, and a still airbrush adds nothing.
- All the paint is opaque, so the joints between segments do not show. The brush shades stay close to the chosen color.
- `isFreehand(o)` = the ops drawn on the layer while the pointer moves (pen, brush, airbrush, erase).

### Fill modes

- `fillMode` is 'all' (whole image) or 'view' (visible area only); a long press on `#fillBtn` calls `toggleFillMode()`,
  which also selects the tool. `syncFill()` sets the button's icon (`FILL_ICONS`) and labels, so they are not in
  `index.html`. It is saved as `fillMode` in `markup.prefs` and in the `preferences` of the exported status and of the
  snapshots; when it is missing (older saves) the current mode stays.
- A fill made in 'view' mode carries `v:[x0,y0,x1,y1]` (whole image pixels, end excluded), taken by `visiblePart()` at
  pointer down; through the spotlight it is the part its box shows. `applyFill()` treats that rectangle as the whole
  image, so the result does not depend on the zoom at replay time. `v` is left out when the whole image is visible.
  Fills without `v` must keep giving what they always gave.

### Per-tool widths and colors

- `widths[key]` with `WKEYS` = pen, brush, airbrush, line, arrow, rect, circle, star, erase, stencil.x, stencil.circle, stencil.tri,
  stencil.square, stencil.char, stencil.char2 (`wkey()` gives the current tool's key; `WMAX` 200 for stencils, 80
  otherwise). `colors[key]` for `CKEYS` = WKEYS without erase, plus fill; `ckey()` gives the current tool's color key
  (null for erase/pan); `curCKey` is the tool the color controls edit; `loadToolColor()` runs when a tool is chosen,
  `colorChosen(c)` when the user picks a color, `syncColor()` shows `colors[curCKey]`. The hidden `#color` input always
  mirrors the current tool's color, so drawing code keeps reading it.
- Persistence: `markup.prefs` `{color,colors,widths,sharp,fillMode,pin}`; exported status is `version:2` with
  `preferences:{color,colors,widths,fillMode,pin}`; snapshots store the same. `applyWidths(w,leg)` and `applyColors(c,leg)` also read
  the legacy single values (prefs `draw`/`erase`/`stencil` widths and single `color`; status/snapshot `drawWidth`/
  `eraseWidth`/`stencilWidth`), applied to every tool of the group before the per-tool values. Keep that backward
  compatibility.

### Pin color

- `pinned`/`pinColor`; `toolColor()` is the color in use (the pinned one, or `colors[curCKey]`). `colorChosen()` writes to
  `pinColor` while pinned, so `colors` never changes in that mode. `togglePin()` pins the color shown, or goes back to the
  tool's color; a shape not placed yet keeps its color. `syncColor()` also updates both buttons and the badge.
- Saved as `pin:{on,color}` in `markup.prefs`, the exported status and the snapshots; `applyPin()` ignores a missing or
  invalid one, so older saves leave the current state.
- Two buttons, one visible at a time: `.cp-pin` inside the popup, below the palette (`createColorPicker({onPin})`,
  toolbar picker only: owner's choice), and `#pinBtn` in the toolbar where the palette `#sw` is outside the popup. Both use
  `PIN_ICON` (icon approved by the owner). The badge is `.cp-badge` on the color button, shown by `picker.setPinned()`.
- Where the popup shows the palette, the toolbar picker's square (`.cp-sv`) stretches to the height of the palette + pin
  column; elsewhere, and in the dialog pickers, its height is fixed.
- `MIN_INLINE_WIDTH` is 208 (it was 250) to make room for `#pinBtn` without moving the window width (1269 px) from which
  the inline slider is shown in a one-row toolbar.

### Pipette (color pick-up mode)

- Only the toolbar picker has it: `createColorPicker({onPipette})` adds the button (`.cp-pick`) beside the hex field; the
  dialog pickers do not pass it. Keep it that way (owner's choice). The button is disabled without an image (`ui()`).
- `startPick()` shows `#pickLayer`, a transparent layer over the stage that takes every pointer event (so no hooks are
  needed in `onDown`/`onMove`/`end`) and holds the message `#pickHint`. `pickId` is the picking pointer; further pointers
  are ignored, so there is no pinch in this mode, while the wheel still zooms.
- While the pointer is down `picker.set()` only previews the color; `pointerup` commits it with `colorChosen()` and
  `savePrefs()` and leaves the mode; `pointercancel` drops the preview. `cancelPick()` (Escape, a press on the toolbar
  except the zoom buttons, no background) restores the shown color with `markSw()`.
- `colorAt()` reads one image pixel from `bg` + `L` + `pending`, not from the screen canvas, so zoom smoothing, the crop
  dimming and handles do not alter it. Over the spotlight box it uses the box's mapping (`viaSpot`).

### Left toolbar controls

- `layoutWidth()` adds `vexp` to the header when the toolbar is on the left and the expanded controls fit
  (`header.scrollHeight <= clientHeight`). In `vexp` the `.gw` group is a 2-column grid: left the color button `#cp`
  (its popup keeps square/hue/hex only; the palette inside it is hidden) with the quick palette `#sw` below it (2
  columns of 28 px circles) and `#pinBtn`; right `#wv` above the width slider `#width` (inside `.wslot`), rotated -90deg (a transform,
  which works in old Chrome, unlike vertical range inputs) and as tall as the palette plus `#pinBtn` (296 px, fixed in the CSS). If it does not fit, `vexp` is
  removed and `wpop` added (buttons with popups). Top toolbar: unchanged (`wpop` only when the inline slider is shorter
  than `MIN_INLINE_WIDTH`).
- `layoutWidth()` returns at once while `#wv` or `#wvPop` has the focus (the on-screen keyboard shrinks the window and
  would collapse the controls under the user's fingers); a blur listener re-runs it afterwards.

### Clipboard (Copy / Paste)

- Menu items `#miCopy` (disabled without an image) and `#miPaste`, below New and a separator. `copyImage()` writes
  `mergedCanvas()` with `navigator.clipboard.write`, JPEG first and PNG as the fallback (Chrome only accepts PNG for
  images). Ctrl/Cmd+C in the keydown handler calls it (not in dialogs, text inputs or with a text selection).
  `pasteImage()` uses `navigator.clipboard.read()` then `openImageFile(blob,true)`.
- Ctrl/Cmd+V is handled by the window `paste` event, not the keydown handler: the `#file` change handler and the paste
  listener both call `openImageFile(f,pasted)`, which warns first when there is work (`confirm.openImage`, or
  `confirm.pasteImage` for a paste), then sets the background and restarts history, names and snapshots. The paste
  listener ignores events while a `<dialog>` is open or `#busy` is shown, and only reacts to clipboard items of kind
  file with an `image/*` type.

### Alert and confirm boxes

`await askConfirm(text)` (true = Continue) and `showAlert(text)` (OK only) show the `#msgDlg` modal `<dialog>`; its
`::backdrop` is the semitransparent layer that blocks the page below, even another open dialog (a plain fixed `div`
would sit below top-layer dialogs). Escape cancels; Continue is focused so Enter confirms; calls are queued. Functions
that ask are therefore async (`clearWork`, `openImageFile`, `createEmptyImage`, `restoreSnapshot`, `deleteSnapshot`,
`closeSpot`, the import reader). Strings: `common.ok`, `common.continue`, `common.cancel`, `confirm.*`.

### Busy overlay

`showBusy(text,cancel,late)` / `hideBusy()` show `#busy` (spinner + Cancel, Escape cancels) over the whole page so nothing
can change the history during a background job; the window keydown handler and the paste listener ignore input while it
is shown. Without `cancel` the Cancel button is hidden and Escape does nothing. With `late` (class `late`) the overlay
blocks input at once but fades in only after 0.3 s, so quick jobs do not flash it. Used by Resize background, the
startup restore, Open image and paste, Import status, snapshot restore, and slow undo/redo.

### Opening an image

`openImageFile(f,pasted)` (Open image and paste) asks first, then shows `#busy` (`busy.opening`, no Cancel, `late`),
loads and `decode()`s the image off the main thread, and only then replaces the work (`setBackground`, history, names,
snapshots). `persistBg()` saves like `persist(true)` but encodes the `markup.bg` JPEG with `toBlob` (off the main thread)
instead of `toDataURL`, falling back to `toDataURL`; Import status uses it too. Still on the main thread: the downscale to
`MAXDIM` in `setBackground()` (`drawImage`, about 160 ms for a 48 MP photo in headless Chromium). `createImageBitmap`
with resize options was not used because its EXIF orientation handling differs from `<img>` in older Chrome.

### Background replay (startup restore, Import status, snapshot restore, undo and redo)

`restore()` (async, called at the end of startup) shows `#busy` (`busy.restoring`, no Cancel, `late`), loads and decodes
`markup.bg`, then runs `replayAsync()`. `replay()` is a thin loop over the generator `replaySteps()`, which yields `null`
after each drawn op and `{b,o}` just before each scale op; `replayAsync()` drives the same generator, resamples scale ops
in the worker (`resampleAsync()`, result into `scaleCache`, so `scaleBg()` finds it) and pauses for a frame every ~40 ms
of drawing so the spinner keeps turning. Keep any change to the replay inside `replaySteps()` so both paths stay equal.
A single fill or op longer than a slice still blocks for its own duration. `restoreStatus()` (Import status, `busy.importing`)
and `restoreSnapshot()` (`busy.snapshot`) are async too and use the same overlay (no Cancel, `late`) and `replayAsync()`.
Undo, Redo, undo-all and redo-all (async) call `replayBusy()`: `replayAsync(onSlow)` starts at once and calls `onSlow`
(which shows `#busy` with `busy.replaying`) only when it has to pause, i.e. when the replay is not over after the first
`UNDO_SLICE` (150 ms, owner's choice); a quick undo runs to the end in the same task without the overlay. Later slices are
40 ms. Redo of a scale op whose result is not in `scaleCache` resamples it with `prepScale()` (worker)
behind the overlay. Other `replay()` calls (cancelled strokes, tap gestures, Clear) stay synchronous.

`layerCopies` holds up to `LAYER_MAX` (3) copies of the layer, each after the first `n` ops, and `replaySteps()` starts from
the nearest good one (`nearestCopy()`), so undo, cancelled strokes (a pinch that starts) and `undoTapOps()` draw at most the
few ops after it. `saveLayer()` makes a copy before every new mark and decides which old one to drop (copies 3 marks
apart); a replay makes them again 1, 3 and 6 marks from the end (`LAYER_BACK`), so after an undo that went past the oldest
copy (a full replay) the next ones are quick again. A copy is good while `bg` and its last op are the same objects: new
code that draws a mark on the layer must call `saveLayer()` first, ops must not be changed once they are in the history,
and the history may only grow and shrink at its end. Each copy takes 4 bytes per image pixel.

## Ideas not yet done

Fill option for shapes, remembering the selected tool, a text tool, an offline-update notification.