- **Generated:** 2026-05-23 23:07 UTC
- **Updated:** 2026-06-15 19:30
- **Commit:** 96cfce4
- **Scope:** packages/pwa/src/ts/MusicCanvas.ts
- **Target file hash:** a132b020e3f2e4d2fbe705cb9242b3c2be3df1fd0491712f9ea03a810a9d316f

## Summary

- Defects: 1 (user-facing: 1, internal: 0)
- Tech Debt: 18
- Investigations: 7
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: TBD
- Audited: 2026-06-15

## File-level summary

`packages/pwa/src/ts/MusicCanvas.ts` is a custom element (`music-canvas`) that renders a
Canvas 2D overview of all 8 choirs by 5 voice parts across 140 bars. It displays
singing ranges as coloured rectangles, animates pulses during playback, and
handles mouse, touch, and wheel input. It consumes `dict`, `ranges`, `barCount`,
and `frLocations` produced by `lily.ts`.

Consumption path: instantiated by `packages/pwa/index.ts`, rendered in the DOM between
`music-score` and `music-controls`.

## Code character

- Complex Canvas 2D rendering with animation loops
- Mutable global state imported from `lily.ts`
- Event listeners registered with `.bind(this)`, making them unremovable
- `disconnectedCallback` incomplete — only removes wheel listener
- `play()` starts a new `requestAnimationFrame` loop without duplicate protection
- `#moveToPosition()` bypasses setters, skipping validation and event dispatch

## Markers and attack vectors

- **HACK** (line 32): `dict: Dictionary[][] = []; // HACK: bad name and data type`
- **HACK** (line 33): `ranges: Range[][][] = []; // HACK: bad data type`
- **HACK** (line 171): `// HACK: can't these just be returned from processLilypond()?`

Attack vectors:

- Listener leak on reconnect (`#init()` early return + `.bind(this)` listeners)
- Duplicate animation loops when `play()` is called multiple times
- `seek()` throws if `dict` has gaps (ticket #244)
- `#moveToPosition()` bypasses setters, allowing unvalidated state changes
- Hardcoded `140` bars in `getMousePos()` and `getTouchPos()` instead of
  `barCount`
- Hover mutates state via `moveToPosition()` on every mousemove
- Touch and mouse use inconsistent bar formulas
- `getTouchPos` hardcodes `part: "all"` preventing individual part selection on mobile
- `getTouchPos` accesses `targetTouches[0]` without length check (Fixed in [#406](https://github.com/wainwmr/spem-player/pull/406): `changedTouches[0]`, non-empty per W3C)

## Test coverage

When run in isolation:

- `MusicCanvas.ts`: 96.61% statements, 82.35% branch, 92.5% funcs, 97.62% lines
- Uncovered lines: 136-155, 314

Must test:

- `disconnectedCallback` removes all listeners (currently untested)
- `play()` duplicate loop guard (currently untested)
- `seek()` with empty `dict` entries (ticket #244)
- `#moveToPosition()` bypassing setters (currently untested)
- Hover does not mutate state (currently untested)
- `getTouchPos` returns numeric part matching `getMousePos` (currently untested)

Should test:

- `#init()` reconnect behaviour (lines 140-141)
- Touch event handling on narrow viewports (ticket #204)
- `getMousePos()` / `getTouchPos()` bar accuracy against `barCount`
- Touch and mouse bar consistency at identical coordinates

Skip:

- `draw()` pixel-perfect output (too brittle)

## Call frequency

`connectedCallback()` triggers `#init()` once per element attachment. `draw()`
is called on every attribute change (choir, part, bar) and during playback
animation. `seek()` is called on keyboard navigation (ArrowLeft/ArrowRight with
Ctrl/Cmd). `processLilypond()` is called inside `#init()`; following PR [#376](https://github.com/wainwmr/spem-player/issues/376) the cost is paid only on the first call across the session — subsequent `connectedCallback` triggers (e.g. element re-attachment, or other test files importing `processLilypond`) return the cached `LilypondData` reference.

Import sites:

- `packages/pwa/index.ts`: queries `music-canvas`, attaches event listeners, calls
  `setChoir`/`setPart`/`setBar`
- `lily.test.ts`, `canvas.test.ts`, `controls.test.ts`: import
  `processLilypond` to populate globals

## Static analysis findings

1. `disconnectedCallback()` (lines 97-101) only removes the `wheel` listener.
   The `click`, `mousemove`, `touchstart`, `touchmove`, and `touchend`
   listeners added in `#init()` with `.bind(this)` are never removed. This is
   ticket #203.

2. `play()` (lines 245-257) starts a new `requestAnimationFrame` loop every
   time it is called, with no guard against duplicates.
   `MusicControls.ts` has `#isLooping` for this purpose; `MusicCanvas.ts` does
   not. This is ticket #245.

3. `seek()` (lines 228-243) does not guard against `dict[intbar]` being
   `undefined`. When advancing through bars where a choir has no notes, the
   loop body calls `this.dict[intbar].filter(...)` on an undefined entry,
   throwing a TypeError. Confirmed by probe `probe-seek-undefined.ts`. This is
   ticket #244.

4. `#moveToPosition()` (lines 582-586) assigns state directly (`this.choir =
   pos.choir`, etc.) instead of calling the typed setters. This bypasses
   validation (`toNum` clamping) and skips the `music-controls-changed` event
   that setters fire. The canvas click handler and `#touchStarted` call
   `#moveToPosition()` before firing their own events, creating a state-update
   path that is inconsistent with keyboard and control-based updates. (As of
   [#326](https://github.com/wainwmr/spem-player/issues/326), `#touchMoved`
   no longer goes via `#moveToPosition` — touchmove fires a redraw only.)

5. `#getMousePos()` (lines 562-580) and `#getTouchPos()` (lines 598-619)
   hardcode `140` for bar count calculations instead of using the `barCount`
   constant from `lily.ts`. If the piece ever has a different number of bars,
   mouse and touch coordinates will map to incorrect bar indices.

6. Multiple `draw()` tests in `canvas.test.ts` lack assertions — they only
   verify no exception is thrown (lines 37, 44, 53, 61, 107).

7. `var canvas` at line 14 in `canvas.test.ts` should be `let`.

8. `console.log(canvas?.innerHTML)` at line 29 in `canvas.test.ts` produces
   noisy output.

9. `self` variable in `play()` (line 246) is unnecessary — an arrow function
   would avoid the closure.

10. `draw()` (line 304) reads global `ranges` and `dict` for the empty-check
    guard, but uses instance `this.ranges` and `this.dict` in all other
    methods. The globals and instance properties are the same reference
    (assigned at line 207-208), so this is an inconsistency, not a runtime
    bug, but it creates confusion about which source of truth is intended.

11. `#shouldDraw()` (lines 321-328) throttles using `Date.now()` wall-clock
    time with a 0.01s threshold instead of `requestAnimationFrame` timing.
    Probe `probe-musiccanvas-shoulddraw-throttle.cjs` confirmed: at 120Hz,
    60 of 120 frames are dropped. Filed as board ticket
    [#554](https://github.com/wainwmr/spem-player/issues/554). **Fixed in
    [#554](https://github.com/wainwmr/spem-player/issues/554)** (merged
    c1b8746): the throttle and `oldTimeStamp` are removed entirely; the play
    loop is the playback renderer (drawing every rAF tick), `setBar` draws only
    when not playing, and `connectedCallback` restarts the play loop on
    reconnect during playback.

12. `getMousePos` (line 626) and `getTouchPos` (line 676) now both use
    `this.barCount` for bar mapping (fixed since prior audit), but
    `#calculateCanvasSize()` (line 243) still computes `barWidth` using the
    hardcoded literal `140`, and `#drawSelectionHighlight()` (line 424)
    draws the highlight width as `140 * this.barWidth`. If a piece with a
    different bar count is loaded, the visual bar width and the selection
    highlight span will be inconsistent with the actual bar count.

13. `config.choirs[0]` appears 6 times (lines 214, 245, 346, 441, 619, 669).
    All should use `config.choirs[this.recording]` for defensive consistency
    if recordings ever diverge in choir count.

14. `canvasHovered` (lines 593-596) calls `#moveToPosition()`, mutating
    `this.choir`, `this.voicePart`, and `this.bar` on every mousemove.
    This means hovering changes the active position without any click.
    Confirmed by probe `probe-musiccanvas-hover-state.cjs`.

15. `getTouchPos` (line 616) hardcodes `part: "all"` while `getMousePos`
    (line 577) computes a numeric part index. Mobile users cannot select
    individual parts via the canvas.

## Defects

1. `seek()` skips section boundaries at fractional bars `user-facing`
   (lines 285-301). `seek()` scans integer bar positions via `notesByQuant`,
   missing notes that start at fractional bars. Board ticket
   [#598](https://github.com/wainwmr/spem-player/issues/598).

## Tech Debt

1. Add duplicate-loop guard to `play()` (mirror `MusicControls.ts` `#isLooping` `open`
   pattern)

2. Store bound listener references so `disconnectedCallback` can remove them `open`
   (or use arrow function properties like `#preventVerticalScroll`)

3. Remove `console.log` from `canvas.test.ts` `open`

4. Replace `var canvas` with `let canvas` in `canvas.test.ts` `open`

5. Replace `self` closure in `play()` with an arrow function `open`

6. `#moveToPosition()` should call typed setters instead of direct assignment `open`
   to ensure validation and consistent event dispatch

7. `#calculateCanvasSize()` (line 243) and `#drawSelectionHighlight()` (line `open`
   424) should use `this.barCount` instead of the hardcoded literal `140`

8. `config.choirs[0]` appears 6 times in this file (lines 214, 245, 346, 441, `open`
   619, 669);
   evaluate whether all should use `config.choirs[this.recording]` instead

9. `draw()` should use instance `this.ranges` and `this.dict` instead of `open`
   global `ranges` and `dict` for consistency

10. **Make disconnect/reconnect symmetric.** Surfaced by investigation of Item `open`
    [#128](https://github.com/wainwright1000/spem-tools/issues/128). On
    reconnect, `disconnectedCallback` has removed the `wheel` listener and
    cancelled the shimmer loop, but `#init()`'s early return at line 134
    (`if (this.canvas != null) return;`) prevents either from being restored.
    Result: a reconnected element silently loses wheel-scroll prevention and
    the shimmer animation while keeping click/mousemove/touch intact.
    Currently latent — nothing in the app reparents `<music-canvas>` — but
    the asymmetry is structural. Fix: split `#init()` into two phases.
    `#initData()` (run once: create canvas, call `processLilypond`, allocate
    pulses, frLocations, shimmerPhases) gated by `this.canvas != null`;
    `#attachListeners()` (run every `connectedCallback`: attach wheel +
    touch + click + mousemove + start shimmer loop) gated by a separate
    `this.#listenersAttached` flag, with `disconnectedCallback` tearing them
    all down symmetrically. Pairs naturally with Refactor item 2 (bound
    listener references) — both have to be solved together to make
    disconnect actually clean.

11. **Introduce `DerivedPosition` type for `#getMousePos` and `#getTouchPos`.** `open`
    After #327 merges, both methods will return numeric `part` values (never `"all"`).
    Their return type is currently the wide `Position` with `part: "all" | number`.
    Introduce `DerivedPosition = Position & { part: number }` in `packages/pwa/src/ts/common.ts`
    and narrow both method return types. This makes "derived positions are never
    'all'" a compile-time invariant. Blocked on board ticket
    [#327](https://github.com/wainwmr/spem-player/issues/327) (parked branch
    `andrew/327-touch-part-selection`). Item
    [#295](https://github.com/wainwright1000/spem-tools/issues/295).

12. Add boundary and padding tests for `#getTouchPos` in `canvas.test.ts`. `open`
    Upper-edge clamp (`clientY >= height`), top-padding region
    (`clientY < canvasPadding`), and multi-touch (`changedTouches` with 2+
    entries) are untested. The production math is correct (clamping ensures
    valid outputs), but the gaps leave the invariants unguarded against
    future refactors. Item
    [#296](https://github.com/wainwright1000/spem-tools/issues/296).

13. **Make timing state `#`-private (Vera 554-04).** `playLoopId`/`shimmerLoopId` `open`
    and the `fpsFrameCount`/`fpsLastTime`/`fpsValue` trio are public mutable
    timing state with only private consumers — the same pattern as the deleted
    `oldTimeStamp`. Make them `#`-private.

14. **Touch handlers draw unconditionally during playback (Vera 554-21).** The `open`
    touch handlers draw on every gesture even while the play loop is already
    rendering every frame — a per-gesture duplicate of the redundant-draw class
    that the `setBar` guard removed in #554.

15. **Connectedness check after `connectedCallback`'s await (Vera 554-24).** Add `open`
    `if (!this.isConnected) return;` after the await so the detached-element loop
    revival is fixed for the play **and** shimmer restart branches together.

16. **Restart the shimmer loop on reconnect-while-playing (Vera 554-25, TDA `open`
    variant).** The shimmer loop is not restarted on reconnect while playing, so
    reconnect-then-pause leaves no draw loop (cosmetic: false-relation breathing
    freezes). Consider "connected implies shimmer loop live": drop `!playing`
    from the start guard, since the callback is already playing-aware.

17. **Scale Y padding consistently in canvas coordinate helpers.** `#getMousePos` `open`
    (lines 620-622) and `#getTouchPos` (lines 669-672) clamp the Y coordinate
    using the unscaled internal `this.canvasPadding` (5 px) for both lower and
    upper bounds, while the X coordinate uses `cssPadding`, which is scaled to
    CSS pixels via `this.canvasPadding * (rect.width / this.canvas.width)`. The
    choir/part derivation then divides by `rect.height - 2 * this.canvasPadding`,
    so the clamp and the scale are using different padding units. On narrow
    viewports this can shift the effective drawable height by several CSS pixels.
    Align Y with X: compute `cssPaddingY = this.canvasPadding * (rect.height /
    this.canvas.height)` and use it for both clamp bounds and the denominator.

18. **`seek()` with no target in the chosen direction teleports to the piece `open`
    end/start.** When a choir has no further section boundary ahead — or is
    silent for the whole piece — `seek()` returns `barCount` (forward) or `0`
    (backward) rather than staying at the current bar, moving the cursor to a
    point that is not itself a section boundary. Pre-existing: the prior
    integer-scan `seek()` also ran to the bound and returned it. Classified
    real-but-not-broken: normal section-to-section navigation is correct, the
    no-target case is an edge, and "no next section → go to the end" is a
    defensible deterministic behaviour with no stated stay-put contract (no data
    loss, crash, or security). If a stay-put contract is later wanted, the fix is
    small (forward: `return next === undefined ? pos.bar : Math.min(...)`, and
    the mirror backward) and the existing clamp tests stay green. Surfaced by the
    #598 Vera gate (silent-failure-hunter, finding 598-01).

19. **Replace `var` with `let`/`const` in `MusicCanvas.ts`.** Loop counters in `open`
    `#init()` (lines 232, 236), `#updatePulses()` (lines 354, 355), and
    `#drawVoiceParts()` (lines 449, 450) use `var`. All are block-scoped and
    should use `let`/`const` to match the project's TypeScript conventions.

## Investigations

1. Is the `#init()` early return (`if (this.canvas != null) return;`) the root `open`
   cause of Item #128 async reconnect race? If the element is reconnected
   after disconnection, the old canvas and stale listeners may still be
   present.

   **Resolved 2026-05-27:** Refactor. Yes — the early return is the
   mechanism. On reconnect (`disconnectedCallback` then `connectedCallback`
   in sequence) the wheel listener has been removed and the shimmer loop
   cancelled, but `#init()` short-circuits at line 134 before restoring
   either. Result: a reconnected element silently loses wheel-scroll
   prevention and the shimmer animation. Click/mousemove/touch survive
   because their listeners remain on the (still DOM-attached) canvas
   child, which moves with the parent. The title's "detached canvas"
   wording is misleading — the canvas is not detached, the state is
   asymmetric. Currently latent because nothing in the app reparents
   `<music-canvas>`. Fix captured as Refactor item 11. Tracked as Item
   [#128](https://github.com/wainwright1000/spem-tools/issues/128).

2. Why does `MusicControls.ts` have `#isLooping` guard but `MusicCanvas.ts` `open`
   `play()` does not? Is this an oversight or intentional?

   **Resolved 2026-05-28:** Refactor. Duplicate loops are possible when `play()`
   is called while already playing (confirmed by probe: 4 iterations vs 2 for
   single call). However, the only production caller is `setPlaying()`, which is
   triggered by `attributeChangedCallback` when the `playing` attribute changes
   to `"true"`. The attribute is set from `packages/pwa/index.ts` `handleAudioPlaying()`,
   which fires only when `MusicControls` dispatches `music-controls-playing` —
   and `MusicControls.play()` has its own `#isLooping` guard that prevents
   re-entry. So duplicate loops are not reachable through normal UI interaction.
   A guard should still be added for defensive consistency. Tracked as board
   ticket [#245](https://github.com/wainwmr/spem-player/issues/245).

3. Does `#moveToPosition()` cause observable state desync? Direct assignment `open`
   skips `toNum` clamping and event dispatch, but the values from
   `#getMousePos()` / `#getTouchPos()` are already clamped to the drawable
   area.

   **Resolved 2026-05-28:** False positive. `#moveToPosition()` sets
   `this.choir`, `this.voicePart`, and `this.bar` directly, bypassing the
   setters' `toNum()` clamping and `fireEvent()` dispatch. However:
   - Under normal canvas dimensions, `#getMousePos()` and `#getTouchPos()`
     return values within the valid ranges (choir 0-7, part 0-4 or `"all"`,
     bar 0-139), so `toNum()` would produce identical results.
   - The callers (`#canvasClicked()`, `#touchStarted()`) immediately fire
     `music-canvas-click` / `music-canvas-touchstart`, which `packages/pwa/index.ts`
     handles by calling `setChoir()` / `setPart()` / `setBar()` on global
     state and updating the canvas attributes. The canvas
     `attributeChangedCallback` then runs the setters, re-syncing internal
     state with the same values. (As of
     [#326](https://github.com/wainwmr/spem-player/issues/326),
     `#touchMoved` no longer calls `#moveToPosition` — the reasoning in
     this section applies to click and touchstart only.)
   - `music-controls-changed` (the event bypassed by `#moveToPosition()`) has
     no subscribers on the canvas element; the only listener in `packages/pwa/index.ts` is
     attached to `controls`.
   - For click, no `draw()` occurs between `#moveToPosition()` and the setter
     re-sync. For touchstart, `draw()` is called after `#moveToPosition()`
     but before the setter re-sync, yet the values are identical under
     normal conditions, so the frame is correct. (Touchmove no longer
     fires `#moveToPosition` post-#326, so this caveat applies to
     touchstart only.)
   - Out-of-range values are only possible under degenerate canvas dimensions
     (<=10px tall or ~0px wide), which was investigated separately in
   Item [#142](https://github.com/wainwright1000/spem-tools/issues/142).

4. `seek()` uses `notesByQuant` (sparse, integer-bar only) instead of `open`
   `ranges` for finding section boundaries. The `ranges` Map is the correct
   data source for this operation, per Architecture-Canvas. Notes starting at
   fractional bar positions are missed because `notesByQuant` is keyed to
   integer quant positions only. **Unresolved:** still uses `notesByQuant`
   as of commit 8243cfd.

5. `getTouchPos` accesses `e.targetTouches[0]` without checking `length`. `open`
   If a touch is cancelled or interrupted, this throws a TypeError.
   Confirmed by probe `probe-musiccanvas-empty-touches.cjs`.

   **Resolved 2026-05-27:** Bug, filed as board ticket
   [#388](https://github.com/wainwmr/spem-player/issues/388). **Fixed in PR
   [#406](https://github.com/wainwmr/spem-player/pull/406)** (merged
   2026-05-30): `changedTouches[0]` replaces `targetTouches[0]`, which the
   W3C spec guarantees is non-empty in a `touchend` handler.

6. **Vera-deferred defensive hardening cluster (re #388).** `open`
   Six pre-existing concerns surfaced during the Vera gate on [#388](https://github.com/wainwmr/spem-player/issues/388):
   - No global error handler in `packages/pwa/index.ts` (Refactor).
   - `fireEvent` swallows listener exceptions (Refactor).
   - `changedTouches[0]` is safe (False positive — W3C guarantees non-empty for these events; #388 fixed the `targetTouches[0]` path).
   - Division-by-zero in `#getMousePos`/`#getTouchPos` if canvas height collapses to `<= 2 * canvasPadding` (Refactor).
   - No multi-touch policy statement in `#touchStarted` (Refactor).
   - `preventDefault()` called before `#getTouchPos`, suppressing scroll even if the getter throws (Refactor).
   **Resolved 2026-05-30:** Mixed. Four Refactor items, one False positive, all with no current user-visible impact. Best addressed in a coordinated session touching MusicCanvas + MusicElement + packages/pwa/index.ts together. Item [#290](https://github.com/wainwright1000/spem-tools/issues/290).

7. Extend canvas touch coverage — boundary, padding, multi-touch (re #327). `open`
   Item [#296](https://github.com/wainwright1000/spem-tools/issues/296).

   **Resolved 2026-05-30:** Refactor. Three test gaps are real:
   - No test asserts `#getTouchPos` returns valid `part` and `choir` at the
     bottom edge (`clientY >= rect.height`).
   - No test asserts `#getTouchPos` returns `part === 0` when
     `clientY < canvasPadding`.
   - No test asserts behaviour with 2+ touches in `changedTouches`.
   The production clamping math is correct; the gaps are defensive. The
   fourth gap (empty `targetTouches`) is already covered on main by the
   #388 test (lines 279-346 in `canvas.test.ts`). A separate concern:
   the #327 branch (`andrew/327-touch-part-selection`) uses `targetTouches[0]`
   and has not been rebased since #388/#406 merged; it must be rebased
   before publish to preserve the `changedTouches[0]` fix.

## False Positives

1. `grep_windows_antipatterns.py` flagged `Map` usage in `MusicCanvas.ts` as W07
   (case-sensitive set/map membership). The flagged Maps (`notesByQuant`,
   `ranges`) store runtime music data, not filesystem-path membership, so the
   case-insensitive-filesystem risk does not apply.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- **[#298](https://github.com/wainwmr/spem-player/issues/298)** — Centre
  playhead on current note. Fixed in PR [#342](https://github.com/wainwmr/spem-player/pull/342); `#drawBarHighlight` now draws the vertical playhead at `(bar + 0.5) * barWidth` rather than the leading edge.
- **[#419](https://github.com/wainwmr/spem-player/issues/419)** — MusicCanvas playhead during intro bar: hide to match score or keep visible? *(Todo, question label, assigned to Mark for perceptual decision)*. Split from #413 / PR #416 (Vera-413 finding #298-04).
- **[#554](https://github.com/wainwmr/spem-player/issues/554)** — (closed — completed) `MusicCanvas #shouldDraw` drops 50% of frames on 120Hz displays. Filed during bug hunt 2026-06-11; merged c1b8746 (static finding 11). VERA-554 Final Synthesis (cycle 1) on the ticket: 3 passes, 26 findings, 1 critical / 8 important all resolved; four deferred findings added as refactor items 13–16.
- **[#203](https://github.com/wainwmr/spem-player/issues/203)** —
  disconnectedCallback leaves canvas listeners and breaks reconnect *(closed)*.
  Fixed in PR [#485](https://github.com/wainwmr/spem-player/pull/485).
- **[#204](https://github.com/wainwmr/spem-player/issues/204)** — Canvas click
  and touch return wrong bar on narrow viewports *(closed)*.
  Fixed in PR [#526](https://github.com/wainwmr/spem-player/pull/526).
- **[#244](https://github.com/wainwmr/spem-player/issues/244)** — seek() throws
  TypeError when advancing through bars with no notes *(closed)*.
  Fixed in PR [98bb64b](https://github.com/wainwmr/spem-player/commit/98bb64b).
- **[#245](https://github.com/wainwmr/spem-player/issues/245)** — Duplicate
  animation loops waste CPU and shimmer fails to restart on reconnect *(closed)*.
  Fixed in PR [#483](https://github.com/wainwmr/spem-player/pull/483).
- **[#326](https://github.com/wainwmr/spem-player/issues/326)** — Canvas hover
  mutates active position without click *(Todo)*
- **[#327](https://github.com/wainwmr/spem-player/issues/327)** — Touch on canvas
  always selects entire choir instead of individual part *(Todo)*
- Item [#128](https://github.com/wainwright1000/spem-tools/issues/128) — (closed — completed)
  Async reconnect race during #init() may leave listeners on a detached canvas
- Item [#142](https://github.com/wainwright1000/spem-tools/issues/142) — (closed — completed)
  Does MusicCanvas.ts fire invalid position values in music-canvas-hover events?
- Item [#290](https://github.com/wainwright1000/spem-tools/issues/290) — (closed — completed)
  Vera-deferred defensive hardening cluster (re #388): global error handler, fireEvent exceptions, division-by-zero, multi-touch policy, preventDefault pattern
- Item [#294](https://github.com/wainwright1000/spem-tools/issues/294) — (closed — completed)
  Coord-helper defensive hardening for `#getMousePos` / `#getTouchPos` (re #327) — redundant with #290. Division-by-zero is a Refactor (CSS `min-height: 150px` prevents it in production); `targetTouches[0]` dereference is already fixed by #388
- Item [#295](https://github.com/wainwright1000/spem-tools/issues/295) — (closed — completed)
  Introduce `DerivedPosition` type for canvas coord helpers (re #327) — Refactor, blocked on #327 merging first
- Item [#154](https://github.com/wainwright1000/spem-tools/issues/154) — (closed — completed)
  MusicCanvas.ts play() lacks isLooping guard — duplicate rAF loops possible
- Item [#155](https://github.com/wainwright1000/spem-tools/issues/155) — (closed — completed)
  Does moveToPosition() in MusicCanvas.ts cause observable state desync?
- Item [#156](https://github.com/wainwright1000/spem-tools/issues/156) — (closed — completed)
  (closed) config.choirs[0] hardcoding — latent divergence risk if recording
  choir counts differ. **Resolved 2026-05-28:** Refactor. Confirmed no caller
  uses recording-specific counts; all hardcode `config.choirs[0].length`. A
  guard is warranted for defensive consistency. Related user-visible symptom
  (controls dropdown showing ALC names for CotE) filed as board ticket
  [#398](https://github.com/wainwmr/spem-player/issues/398).
- Item [#158](https://github.com/wainwright1000/spem-tools/issues/158) — (closed — completed)
  fireEvent() called on every attribute change — rapid-fire event storm under
  held keys
- Item [#193](https://github.com/wainwright1000/spem-tools/issues/193) — (closed — completed)
  getTouchPos returns part: all while getMousePos returns numeric part
- Item [#212](https://github.com/wainwright1000/spem-tools/issues/212) — (closed — completed)
  MusicCanvas.ts: getTouchPos crashes when targetTouches is empty — filed as
  board ticket [#388](https://github.com/wainwmr/spem-player/issues/388)
- Item [#230](https://github.com/wainwright1000/spem-tools/issues/230) — (closed — completed) Post-#107: surface parse errors to user + complete barCount migration. Two findings investigated 2026-05-30. 107-03 reclassified from Bug to Refactor (parse failure not reachable in normal use). 107-05 reclassified from Bug to False Positive (race does not occur: processLilypond is synchronous and runs before MusicControls reads barCount). 107-04 retained as Refactor (barCount global mutation order).
- Item [#296](https://github.com/wainwright1000/spem-tools/issues/296) — (closed — completed)
  Extend canvas touch coverage — boundary, padding, multi-touch (re #327). Refactor: three test gaps are real (bottom edge, top padding, multi-touch). The empty-`targetTouches` gap is already covered on main by the #388 test. The #327 branch must be rebased before publish to preserve the `changedTouches[0]` fix.
