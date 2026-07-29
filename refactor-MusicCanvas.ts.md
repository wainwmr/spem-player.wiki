- **Generated:** 2026-06-23 08:01 UTC
- **Updated:** 2026-07-18 00:00 UTC (eight-reviewer re-hunt, VERA; the #1382 pilot)
- **Commit:** f5e7a74
- **Scope:** packages/pwa/src/ts/MusicCanvas.ts
- **Target file hash:** bdacbe7a60278e54edd093d477b460b5048b44d1b84f09b5737cfc45dd3eea63 (unchanged; the file is byte-identical since 92d6b37 -- the 3 commits to HEAD are chore/docs and do not touch it)
- **Reviewers:** spawned: spem-code-reviewer, spem-code-simplifier, spem-comment-analyzer, spem-type-design-analyzer, spem-pr-test-analyzer, spem-silent-failure-hunter, spem-performance, spem-domain (2026-07-18, VERA, all eight, each a fresh-context subagent fenced from `wiki/` and from any git history past the snapshot; closes the four-reviewer gap of the 2026-07-08 cell, which ran only code-reviewer/pr-test-analyzer/silent-failure-hunter/type-design-analyzer; spem-domain first run on this file).

## Summary

- Defects: 1 (user-facing: 1, internal: 0)
- Tech Debt: 35
- Investigations: 0
- False Positives: 7
- Known / Yeah-We-Know: 1
- Bugs filed: 0
- Tech debt filed: 1
- Audited: 2026-07-18
- BT-v2 reclassified: 2026-06-17
- bh3 lens/reviewer pass: 2026-06-17 (CLAUDE) — 7 new Tech Debt (3 surfaced ticketable-TD), 2 new FP; 0 bugs
- 2026-06-23 proof-hunt (TELE, blind 5-reviewer pass): surfaced the #704 pulse-quant defect (3 of 5 reviewers caught it blind — the prior passes had missed it); 0 new tickets (deduped to #704); F2-F6 confirm existing Tech Debt items / tickets #650/#651
- 2026-07-18 eight-reviewer re-hunt (VERA, #1382 pilot): file byte-identical since 92d6b37, 100% line coverage, 0 markers. 0 new broken defects (all 8 reviewers; spem-domain deep-cleared grid-drift/boundary/lifecycle). One new ticketable-TD, the covered-but-unasserted test-hardening cluster, filed as [#867](https://github.com/wainwmr/spem-player/issues/867). #816 (below) reconciled from tech-debt into an open Defect. Reconnect-shimmer TD10 got a third independent confirmation (spem-domain + spem-code-reviewer). See the dated pass section below.

## File-level summary

`packages/pwa/src/ts/MusicCanvas.ts` is a custom element (`music-canvas`) that renders a
Canvas 2D overview of all 8 choirs by 5 voice parts across 140 bars. It displays
singing ranges as coloured rectangles, animates pulses during playback, and
handles mouse, touch, and wheel input. It consumes `dict`, `ranges`, `barCount`,
and `frLocations` produced by `lily.ts`. Coordinate and draw logic share three
helpers extracted in #650/#651: `#projectToPosition` (clamp-and-project, both
`#getMousePos` and `#getTouchPos`, padding scaled on both axes), `#drawFalseRelationGlow`
(the 3-stop radial-gradient idiom), `#partRowCenterY` (the part-row Y formula), and
`#attachListeners` (the six event-listener registrations, called from both `#init` paths).

Consumption path: instantiated by `packages/pwa/index.ts`, rendered in the DOM between
`music-score` and `music-controls`.

## Code character

- Complex Canvas 2D rendering with animation loops
- Mutable global state imported from `lily.ts`
- Event listeners registered with `.bind(this)` (now stored as fields and removed symmetrically)
- `#moveToPosition()` bypasses setters, skipping validation and event dispatch

(BT-v2 2026-06-17: two former character risks are resolved — `disconnectedCallback`
is now complete and `play()` has a duplicate-loop guard; see Resolved.)

## Markers and attack vectors

- **No code markers remain** (verified 2026-06-17, `grep HACK|TODO|FIXME|XXX` = 0). The three
  HACK markers prior reports listed (old lines 32/33/171) are gone: the `dict`/`ranges` "bad
  type" HACKs were removed when those globals became `notesByQuant: Map`/`ranges: Map` (#105/#106),
  and the `processLilypond` return HACK was resolved by the cached-data refactor (#376).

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

When run in isolation (re-measured 2026-06-17, `vitest run --coverage src/test/canvas.test.ts`, 40 tests pass):

- `MusicCanvas.ts`: 96.75% statements, 83.33% branch, 93.18% funcs, 97.68% lines
- Uncovered lines: 136-155 (`#preventVerticalScroll`, `setChoir`/`setPart` draw path), 344 (`play()` loop stop branch) — **now covered by tests added in [#676](https://github.com/wainwmr/spem-player/issues/676)** (merged PR #681); coverage % refresh at next audit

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

**BT-v2 note (2026-06-17):** this is the original hunt record; several findings
have since been fixed (line numbers are pre-#631 and stale). For current
classification status see Defects, Tech Debt, and Resolved below — in particular
findings 1, 2, 3, 10, and 11 are now Resolved.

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

`user-facing` — **`#getHotspotLightness` inverts the light-mode false-relation hotspot emphasis** [#816](https://github.com/wainwmr/spem-player/issues/816). `#getHotspotLightness` (`:720-731`) returns `(baseLight + 50) % 100`. In light mode the selected part's hotspot lands at lightness 95..83 (distance 5..17 from the white background, near-invisible) while an unselected part wraps via `% 100` to 30..18 (distance 70..82, dark and prominent), so the emphasis is inverted: the part the user selected is the one they cannot see. Dark mode is correct, which is why it went unnoticed. Reachable on the normal play-and-practise path by any light-mode user who selects a choir/part containing a false relation. Filed and specified 2026-07-13 (YASMIN), surfaced during the #706 re-gate; the recommended fix is a mode-aware contrast direction (dark glow on the light theme). **This supersedes the "comment the magic formula" tech-debt framing** of the 2026-06-17 comment-analyzer pass (item 5 below) and the 2026-07-08 FR_PULSE discussion: the `% 100` wrap is a defect to fix, not an intended contrast to annotate. The dead `FR_PULSE_*` constants stay #816's explicitly-deferred scope (ride with the pulse-path change). Confirmed still present at `:730` on 2026-07-18.

**Resolved since the last pass.** The #790 and #791 canvas hit-test defects are fixed in PR [#857](https://github.com/wainwmr/spem-player/pull/857) (commit `a8b9455`); see Resolved. The #704 pulse-quant defect below is **fixed on `main`** by `95e7c883`: `:392` now reads `Math.floor(this.bar * 128) / 128`, the producer's grid. Retained here for the record; see Resolved.

`user-facing` — **`#updatePulses` drops 16th-note onsets off the 1/16 quant grid** [#704](https://github.com/wainwmr/spem-player/issues/704). `#updatePulses` (line 392) looks up note onsets at `Math.floor(this.bar * 16) / 16` (a 1/16-bar grid), but `lily.ts processLilypond` keys `notesByQuant` at the native `sfths/128` (1/128-bar) resolution. A note onsetting off the 1/16 grid — the second 16th of a pair onsets at +1/32, and the figure `a16 \ficta bes a8` is in the shipped score (`Hugh Keyte/spem.ly` ~bar 1237) — is keyed in the map but the lookup never produces that key, so `get()` returns `undefined` and the note silently never pulses on the canvas during playback. Fix: quantise to the producer's grid (`Math.floor(this.bar * 128) / 128`). Same producer/consumer grid-mismatch class as #598/`seek()` (fixed in #631), but the pulse path was left on the coarse grid — which is why the BT-v2/2026-06-17 passes missed it. **Corroborated 2026-06-23** by a blind has-vera reviewer pass: 3 of 5 reviewers (silent-failure-hunter, pr-test-analyzer, comment-analyzer) independently surfaced it with no hint; probe `probe-pulse-quant-drop.cjs` confirms (onset 0.03125 -> quant 0 -> undefined); silent-failure-hunter ruled out float-drift on on-grid onsets, bounding the fix.

The former user-facing defect (`seek()` skipping section boundaries at
fractional bars, [#598](https://github.com/wainwmr/spem-player/issues/598)) is
**fixed and merged** in [#631](https://github.com/wainwmr/spem-player/issues/631)
(commit e9d552f): `seek()` now walks the half-open edges of `ranges` rather than
the integer `notesByQuant` scan, so fractional-bar boundaries are caught (verified
against `MusicCanvas.ts` lines 285-331; #598 closed). Recorded in Resolved.
**BT-v2 2026-06-17:** verified fixed against `main`.

## Tech Debt

**BT-v2 reclassification 2026-06-17.** Re-judged against current source (740
lines). `MusicCanvas.ts` is a user-facing UI component, so a real-and-broken
finding would be a **Bug** — but none of the items below is broken. **Five former
Tech Debt items are now Resolved** (verified against `main`, moved to Resolved):
old 1 (`play()` duplicate-loop guard — now `if (this.playLoopId) cancelAnimationFrame(...)`
at line 334, tickets #245/#483); old 2 (bound listener references — now stored as
fields 82-86 and removed in `disconnectedCallback` 106-124, tickets #203/#485); old 3
(`console.log` removed from `canvas.test.ts`); old 9 (`draw()` global `ranges`/`dict` —
now uses instance `this.ranges`/`this.notesByQuant` at line 352; the globals are gone);
and old 10 (disconnect/reconnect asymmetry — now symmetric: disconnect tears all
listeners and both loops down, `#init` re-attaches all, `connectedCallback` restarts
the loops; tickets #485/#483/#554). The 14 below stay **RR-only Tech Debt** — defensive refactors,
encapsulation, test gaps and `var`-cleanup, each a small change that rides along
under the worth-the-cost rule (#484). **Surfaced for the coherent-unit gate:**
items 8-11 are the Vera-554 deferred lifecycle/encapsulation cluster and items
1, 14 the `var`/closure cleanup — could bundle, but my verdict is RR-only
ride-along (latent, no current user impact). Item 12 (Y-padding scaling) is the
one with a possible minor user-facing edge (mobile narrow-viewport touch offset);
still RR-only as the offset is a few CSS pixels and not a wrong-result.

1. **Replace `var canvas` with `let canvas` in `canvas.test.ts`** (line 6). RR-only — Q6, trivial.

2. **Replace the `self` closure in `play()` with an arrow function** (line 337). RR-only — Q6 simplify, trivial.

3. **`#moveToPosition()` should call typed setters instead of direct assignment** (lines 667-671) for validation and consistent event dispatch. RR-only — the desync concern was investigated and is a **False Positive** (Investigation 3: `#getMousePos`/`#getTouchPos` already clamp, and the setters re-sync identical values); this is a defensive refactor only.

4.**`config.choirs[0]` is hardcoded ~8 times** (lines 232, 263, 384, 479, 655, 659, 705, 709); evaluate `config.choirs[this.recording]` for defensive consistency. RR-only — Item [#156](https://github.com/wainwright1000/spem-tools/issues/156), latent.

5.**Introduce `DerivedPosition` type for `#getMousePos` and `#getTouchPos`** so "derived positions are never `'all'`" is a compile-time invariant. Blocked on board ticket [#327](https://github.com/wainwmr/spem-player/issues/327); Item [#295](https://github.com/wainwright1000/spem-tools/issues/295). RR-only — blocked.

6.**Add boundary and padding tests for `#getTouchPos`** (upper-edge clamp, top-padding region, multi-touch). The production clamping math is correct; the gaps leave invariants unguarded. Item [#296](https://github.com/wainwright1000/spem-tools/issues/296). RR-only — Q7 test-hardening.

7.**Make timing state `#`-private (Vera 554-04).** `playLoopId`/`shimmerLoopId` (lines 36-37) and the `fpsFrameCount`/`fpsLastTime`/`fpsValue` trio (33-35) are public mutable timing state with only private consumers. RR-only — Q7 encapsulation.

8.**Touch handlers draw unconditionally during playback (Vera 554-21).** `#touchStarted`/`#touchMoved`/`#touchEnded` (721, 732, 738) call `draw()` every gesture even while the play loop already renders every frame — a per-gesture duplicate of the redundant-draw class `setBar` removed in #554. RR-only.

9.**Connectedness check after `connectedCallback`'s await (Vera 554-24).** Add `if (!this.isConnected) return;` after `await this.#init()` (line 94) so a detached element does not revive the play/shimmer loops. RR-only — latent (nothing reparents `<music-canvas>`).

10.**Restart the shimmer loop on reconnect-while-playing (Vera 554-25).** `connectedCallback` (line 95) only restarts the shimmer loop when `!playing`, so reconnect-while-playing then pause leaves no draw loop (cosmetic: false-relation breathing freezes). RR-only.

11.**Scale Y padding consistently in canvas coordinate helpers.** `#getMousePos` (650-653) and `#getTouchPos` (699-702) clamp Y with the unscaled `this.canvasPadding`, while X uses the scaled `cssPadding`; on narrow viewports the effective drawable height shifts by a few CSS pixels. RR-only — possible minor mobile-touch offset, but not a wrong-result; align Y with X (`cssPaddingY = this.canvasPadding * (rect.height / this.canvas.height)`). **Fixed in [#650](https://github.com/wainwmr/spem-player/issues/650)** (merged dd3c6c7): the shared `#projectToPosition` now scales padding on both axes (`cssPaddingX`/`cssPaddingY`), so the row mapping stays consistent on short viewports (the Y-twin of #204); a degenerate zero-area canvas returns the origin rather than NaN. Resolved.

12.**`seek()` with no target teleports to the piece end/start.** With no further section boundary ahead (or a choir silent for the whole piece) `seek()` returns `barCount`/`0` (lines 327, 330) rather than staying put. Confirmed still present in the #631 rewrite. RR-only — real-but-not-broken: normal section navigation is correct, the no-target case is an edge with no stated stay-put contract (no floor defect). Surfaced by the #598 Vera gate (598-01).

13.**Replace `var` with `let`/`const`.** Loop counters and locals in `#init()` (232, 236), `#updatePulses()` (375, 384, 385), `#drawSelectionHighlight()` (441, 496), `#drawVoiceParts()` (479, 480) and `#getTouchPos()` (684) use `var`. RR-only — Q6, matches project conventions.

14.**Symmetric `#detachListeners()` (Vera 651-08 / silent-failure-hunter, deferred from #651).** After #651 the *add* side of the six listeners is centralised in `#attachListeners()`, but the *remove* side stays inline in `disconnectedCallback`. Extracting a mirror `#detachListeners()` called from `disconnectedCallback` would make the add/remove pair symmetric and retire the "change both together" comment. RR-only — Q7 maintainability, out of #651's registration-only scope.

1. **`barWidth` is frozen at the `#barSlots` `?? 139` fallback (Vera 790-01).** `#calculateCanvasSize` runs in `#init` before `lilyData` loads and never re-runs, so `barWidth` is computed from the fallback (140) while the inverse map and guards read the live `barCount + 1`. They invert exactly only because `barCount` is invariantly 139 (closed corpus; the app assumes 140 bars in `config` and the 0-139 range). RR-only, maintainability: real-but-not-broken, a latent decay risk the corpus never triggers. When made dynamic, add the non-139 round-trip test (stub `lilyData.barCount` to a non-139 value and assert the round-trip holds; it fails against the current frozen-`barWidth` design). Q7.

2. **The part precondition is enforced per-caller, not at the choke point (Vera 790-03).** The `partResolver` offset can be exactly 1.0 at the bottom edge, so the mouse resolver must clamp the top part; a future numeric resolver must remember to. Documented in `#projectToPosition`'s signature. Centralising the clamp needs an epsilon or a callback-contract redesign, declined on proportionality. RR-only, maintainability. Q7.

3. **Pointer-path `this.lilyData!` non-null assertions rest on the synchronous-window invariant (Vera 790-08).** Listeners attach before `lilyData` is set, with no `await` between, so an early pointer event cannot interleave. Safe now; pre-existing, not this diff. Worth a one-line comment tying the `!` to the invariant if the file is touched again. RR-only.

### 2026-06-17 bh3 lens/reviewer pass (CLAUDE)

Seven new items from the improvement-lens sweep (step 8) and the toolkit reviewers
(step 9: code-simplifier, comment-analyzer, type-design-analyzer). The prior passes were
defect-only, so these were not previously surfaced. Three are **surfaced ticketable-TD**
candidates (no ticket filed — held for the coherent-unit gate per the hunt instruction);
the rest are RR-only ride-alongs. Each carries lens / #484 qualifier / evidence / tool.

1. **Idle full-scene redraw while paused (perf lens, Q5 — surfaced ticketable-TD).**
    `#startShimmerLoop` (126-134) draws every `requestAnimationFrame` whenever `!playing`, and
    `draw()` (350-366) runs the full pipeline — `#clearCanvas`, `#drawBarHighlight`,
    `#drawSelectionHighlight`, `#drawVoiceParts` (40 choir×part rows, every range segment stroked),
    `#drawDev`, both FR passes — though while paused (the player's common idle state) nothing
    changes except the FR-hotspot sine shimmer. So the static voice-part/highlight layer is
    re-rendered identically ~60×/s indefinitely. Evidence: code path; coverage run confirms the
    draw pipeline. Q5 (ongoing idle CPU/battery — nameable waste, believable without a benchmark).
    **Cheap partial win** (the part that makes it worth a ticket): the breathing shimmer does not
    need 60fps — a low-rate idle throttle, or skipping the loop when `frLocations` is empty, removes
    most idle redraws in ~1 line; the full offscreen-static-layer fix is higher cost/complexity.
    Tool: code read + coverage. (No toolkit reviewer covers performance.) **Filed:** [#649](https://github.com/wainwmr/spem-player/issues/649). **Fixed in [#649](https://github.com/wainwmr/spem-player/issues/649)** (merged PR #680): `#startShimmerLoop` now throttles the paused redraw to ~10fps (`SHIMMER_IDLE_INTERVAL_MS`) via the rAF timestamp and skips entirely when `frLocations` is empty. (Summary count + hash refresh at next audit.)

2. **Extract shared drawing/projection helpers (simplify lens + code-simplifier, Q6 — surfaced
    ticketable-TD).** Three duplications, one coherent extraction (~40 production lines, several
    call-sites collapsed): (a) `#getMousePos` (643-665) and `#getTouchPos` (683-715) share the whole
    clamp-and-project body (~18-20 lines) — only the raw-coord source and `part` (numeric vs `"all"`)
    differ; extracting `#projectToPosition(x, y, partResolver)` also removes the `offsetX` vs
    `clientX-rect.left` inconsistency; (b) `#drawFalseRelationHotspot` (544-582) and
    `#drawFalseRelationPulses` (584-624) share the 3-stop radial-gradient + arc + fill idiom
    (~18 lines); (c) the part-row Y formula `canvasPadding + c*choirHeight + p*partHeight (+ partHeight/2)`
    repeats 3-4× (481-482, 555-557, 592-594) → a `#partRowCenterY(c,p)` helper. Q6 (countable net
    reduction). Tool: code read + code-simplifier (F1/F2/F3). One ticket if taken. **Filed:** [#650](https://github.com/wainwmr/spem-player/issues/650). **Fixed in [#650](https://github.com/wainwmr/spem-player/issues/650)** (merged dd3c6c7): all three duplications extracted — `#projectToPosition` (shared clamp-and-project for `#getMousePos`/`#getTouchPos`, also removing the `offsetX` vs `clientX-rect.left` inconsistency), `#drawFalseRelationGlow` (the shared 3-stop radial-gradient idiom), and `#partRowCenterY(c,p)` (the part-row Y formula). Resolved.

3. **`#init` registers all six listeners twice (code-simplifier, Q6 — surfaced ticketable-TD,
    test-first).** The early-return branch (182-200) and the create branch (206-219) register the
    identical six listeners (~14 duplicated lines). The early-return path is load-bearing — it
    re-attaches listeners on reconnect without re-running `processLilypond` — so a merge
    (`create-if-absent; register once; data-load only on first init`) must be guarded by a
    **reconnect test** first: this is the #554/#485 reconnect path. Q6. Separate from item 16 because
    of the blast radius. Tool: code-simplifier + code read. **Filed:** [#651](https://github.com/wainwmr/spem-player/issues/651). **Fixed in [#651](https://github.com/wainwmr/spem-player/issues/651)** (merged 3fb6957): the six registrations are now in one `#attachListeners(canvas)` helper called from both `#init` paths; the early-return (reconnect) path carries zero non-null assertions, and a reconnect test guards the merge. Resolved.

4. **Collapse parallel arrays into per-element records (type-design-analyzer, Q7 — RR-TD,
    dormant).** `pulses`/`lastNoteStart`/`lastNoteDuration` (`number[][]`, 19-21) and
    `frLocations`/`falseRelationPulses`/`shimmerPhases` (22-27) are parallel arrays whose shared-index
    invariant is enforced only by a one-shot init loop (232-246); a missing cell would feed `NaN`
    into an `hsla()` string (silent visual corruption, not a throw). The reviewer recommended a
    ticket; **classified RR-TD here** because the failure mode is dormant — no code path re-inits one
    array without the others (the lily data is cached for process life), so the guard would protect
    only a bug someone would first have to introduce (YAGNI; Bob-backed against the reviewer). Record
    kept so a future toucher folds it into the per-cell record (`{pulse, lastNoteStart, lastNoteDuration}`
    and `{loc, pulse, shimmerPhase}`). Tool: type-design-analyzer + code read.

5. **Comment two magic formulas (comment-analyzer, Q7 — RR-TD).** No comment is *wrong* (the
    seek/touch/reconnect prose is accurate), but two formulas have no rationale: `#easeOutCubic`
    (281-282) is the Penner `(t, b, c, d)` easing signature with an in-expression `t = t/d - 1` that
    reads as a typo, and its call site (388) passes theme-dependent magic pairs `(0.4, 0.6)` light /
    `(1.6, -0.6)` dark that both settle at 1.0; and `#getHotspotLightness` returns `(baseLight + 50) % 100`
    (640), a lightness inversion (push to the opposite half of the range so the hotspot contrasts the
    part beneath, wrapping at 100). One clarifying line each. Q7. Tool: comment-analyzer + code read.

6. **Remove dead `source` field (simplify lens, Q6 — RR-TD, trivial).** `source: string | null = null`
    (28) is never assigned or read (grep-confirmed; `MusicElement` has no `source`; knip misses
    instance fields). One-line dead-code removal. Tool: grep + code read. **Judged 2026-07-22 by the cold smell-weigher, SUPERSEDING the verdict recorded above:** matched simplify, area weight app; Ticket: Tech Debt, filed as [#888](https://github.com/wainwmr/spem-player/issues/888).

7. **Hoist invariant `transparency = 1` in `#drawVoiceParts` (code-simplifier, Q6 — RR-TD, trivial).**
    `transparency` is assigned `1` in all four branches of the colour cascade (497-517); it is
    invariant, so it can be a single `const transparency = 1` above the branches (4 assignments → 1).
    Tool: code-simplifier + code read.

### 2026-07-04 performance-reviewer trial (VERA)

One confirmed Q5 finding from the reference-set run of the Performance reviewer candidate (Item [#1060](https://github.com/wainwright1000/spem-tools/issues/1060) step 4; lens `tests-local/reviewers/performance.md`); verified against source and filed as [#754](https://github.com/wainwmr/spem-player/issues/754) (tech debt, Area Canvas).

1. **Redundant full-scene `draw()` on every touchmove (Q5, RR-only).**
    `#touchMoved` (779-788) fires `music-canvas-touchmove` then calls `this.draw()`, but by
    design commits no position change (the 781-785 comment; per-touchmove commits removed in
    #317/#326, `#touchStarted` is the commit point, and index.ts has no touchmove listener), so
    the draw's output is identical to the previous frame (shimmer alpha is the throttled ~10 fps
    shimmer loop's job, item 1 / #649). Each call runs the full pipeline (`#updatePulses`, the
    4000x1000 clear, `#drawVoiceParts` over all 40 rows, a radial gradient per hotspot) at
    touch-sample rate (60-120 Hz) on the mobile-only drag path, and doubles the render rate
    during playback — the class the `setBar` guard (183-190, #554) exists to avoid. Fix: delete
    the call, and add a unit test asserting `draw()` is not called on `touchmove`
    (touchstart/touchend behaviour unchanged). **Filed:** [#754](https://github.com/wainwmr/spem-player/issues/754).
    **Closed not_planned 2026-07-12:** the cold ticketability judge ruled
    qualifying-but-ride-along (real and qualifying, not worth a standalone ticket); the finding
    stays RR-only Tech Debt. (performance reviewer, verified by VERA.)

### 2026-07-08 four-cell measurement run (VERA cell, 4 spawned reviewers)

Six items new to this report. Findings already recorded above (the shimmer-loop
reconnect asymmetry, the `await` in `connectedCallback`, the `!` versus `?? []`
inconsistency, the redundant `touchmove` draw) were re-found and are not duplicated.

1. **`#showLoadingOnCanvas` can never be seen (Q6, Q7).** `#init` paints "Loading..." (`:278-290`),
    then calls the synchronous `processLilypond()` (`:220`), then `draw()` overwrites it, with no
    `await` between. A browser presents no frame mid-task, so the indicator is written to the backing
    store and destroyed before any rendering step. Measured in headless Chromium: the first rAF
    callback runs at 625 ms, after the overwrite at 622 ms. Twelve lines of production code that
    render only when `processLilypond()` **throws**, which is the sole path on which anyone sees them
    (see the tech-debt item on the swallowed parse failure). The two cosmetic faults inside are
    therefore latent, not live: `ctx.scale(canvas.width / canvas.height, 1)` is exactly `scale(4, 1)`,
    so the glyphs are four times too wide (KIMI cell); and `ctx.fillStyle = "white"` is invisible over
    a light page (ZIMI cell). Both cells filed these as Bugs. They are not, on the success path. They
    become live the moment the parse is made asynchronous, which is the obvious next move for a
    500-700 ms blocking call.

2. **`FR_PULSE_SATURATION`, `FR_PULSE_LIGHTNESS_DARK` and `FR_PULSE_LIGHTNESS_LIGHT` are dead (Q6).**
    Declared at `:56-60`, referenced nowhere in the repo. `#drawFalseRelationPulses` draws with
    `SELECTED_BASE_LIGHTNESS` (45) and `FR_HOTSPOT_SATURATION`, and never branches on theme. The
    KIMI cell called this a Bug ("the dark-mode pulse should be at 90, not 45"). The history refutes
    that: `903ab02` (2026-05-06) declared the constants, and `3bcd4ae` (2026-05-09) deliberately moved
    the drawer onto `SELECTED_BASE_LIGHTNESS` under the title *"Make pulse lightness the same as
    selected part lightness (never dark)."* The current render is intended; the constants are
    leftovers. Delete them, or leave a comment citing `3bcd4ae`, so the next reader is not misled by
    names that promise a theme branch the maintainer removed on purpose.

3. **`getContext("2d")` returning `null` yields a blank canvas while both rAF loops spin (Q7).**
    `draw()` returns silently at `:377` and `#showLoadingOnCanvas` has no `else` branch, yet `play()`
    keeps requesting frames. Mechanism certain; the trigger (a memory-constrained mobile browser
    refusing a 4000x1000, ~16 MB backing store) is **unverified** and would need a device or an
    emulated canvas budget to establish. Recorded with that gap named. (silent-failure-hunter.)

4. **`Position` makes illegal states representable (Q7), in `common.ts` not the target.**
    `PartType = "all" | number` and `Position { choir: number; part: PartType; bar: number }`
    (`common.ts:6-11`) admit `part: 7`, `choir: 99`, `bar: -3` with no construction check. #791 is a
    direct consequence. A `PartIndex = 0|1|2|3|4` union with a `toPartIndex` constructor, mirroring
    the `RecordingIndex` / `toRecordingIndex` pattern already at `common.ts:71`, would make it
    unrepresentable. (type-design-analyzer; ratings for the types under review: encapsulation 3/10,
    invariant expression 4/10, usefulness 6/10, enforcement 4/10.)

5. **The `defaultColors` fallback strings are invalid CSS (Q7), in `common.ts` not the target.**
    `common.ts:108-110` carries a trailing `;` inside each colour string. Verified in headless
    Chromium: `ctx.fillStyle = "hsl(210, 65%, 100%);"` leaves `fillStyle` at `#000000`, while the
    same string without the semicolon yields `#ffffff`. So when the fallback fires, `#clearCanvas`
    (`:437`) fills black and the playhead and selection highlight stroke black on it. Not reachable in
    a correct production build, where the stylesheet is render-blocking. It is a defensive path that
    does not work when exercised. **No test can catch it:** the unit suite's canvas backend is
    node-canvas, measured as lenient (it accepts the same string and returns `#ffffff`), where every
    real browser is strict. The same divergence hides a second asymmetry: `ctx.strokeStyle = "hsla(NaN, ...)"`
    is silently ignored by a browser while `gradient.addColorStop(0, "hsla(NaN, ...)")` throws
    `SyntaxError`. (silent-failure-hunter; both confirmed by VERA in Chromium.)

6. **`MusicControls.setPart` writes the raw argument where its sibling writes the sanitised field (Q7),
    in `MusicControls.ts` not the target.** `:313` assigns `String(p)` to the `<select>`; the adjacent
    `setChoir` at `:298` assigns `String(this.choir)` after `super` has sanitised it. With
    `?part=2.5` (`url.ts:36` admits it: `n >= 0 && n < 5`), `voicePart` floors to Tenor while the
    dropdown is set to `"2.5"`, matching no option, so it renders blank. The type-design-analyzer
    ranked this first and tagged it `[LIVE]` and user-visible. It is **not** a defect by our own rule:
    `what-is-a-bug.md` Q2 excludes "malformed input the application never generates (e.g. a hand-edited
    URL param)". Real, not broken. A one-word fix, and the adjacent method shows the right form.

### 2026-07-18 eight-reviewer re-hunt (VERA, #1382 pilot)

Full eight-reviewer spawn on a file byte-identical since 92d6b37 (100% line coverage, up from 96.75%; 0 markers). Zero new broken-in-normal-use defects: all eight reviewers cleared the defect screen, and spem-domain (first run on this file) deep-cleared the high-risk domain classes with cross-file verification: the #704 grid-drift class (every note onset is an exact dyadic `k/128`, consumer `Math.floor(bar*128)/128` matches), the bar-range `[139,140)` boundary (unreachable), listener add/remove symmetry, and `play()` re-entry. The reconnect-during-playback shimmer freeze (Tech Debt item "Restart the shimmer loop on reconnect-while-playing", Vera 554-25) got a third independent blind confirmation from spem-domain and spem-code-reviewer; still RR-only cosmetic (nothing reparents `<music-canvas>` in-app).

**Ticketable-TD filed as [#867](https://github.com/wainwmr/spem-player/issues/867)** (tech debt, Area Test). The spem-pr-test-analyzer pass surfaced a coherent cluster of six covered-but-unasserted tests in `canvas.test.ts`: paths that run (100% coverage) but assert nothing that fails when the guarded MusicCanvas behaviour regresses. (1) `choirHeight`/`partHeight` never pinned against their formula, unlike `barWidth` at `canvas.test.ts:2757`, the Y-twin of #790's divisor divergence; (2) `seek()` strict `>`/`<` advance unpinned (no seed exactly on a flip edge); (3) the `voicePart == "all"` selected-highlight disjunct unpinned; (4) the shimmer `if(!playing)` draw-suppression unpinned; (5) the wheel guard tests `deltaY` 10/0 only, never negative; (6) a tautological seek range assertion. Cold-confirmed ticketable by the smell-weigher (Q7 maintainable, app-weighted, per Andrew's #795 ruling).

New RR-TD (ride-alongs, not filed):

1. **Empty constructor** (`:99-101`, code-simplifier). `constructor() { super(); }` reproduces the default; delete. Q6, trivial.
2. **`setBar` comment is stale about the shimmer throttle** (`:184-188`, comment-analyzer). It says the paused shimmer loop "redraws every rAF tick", but #649 throttled it to `SHIMMER_IDLE_INTERVAL_MS` (~10fps) and skips entirely with no hotspots, contradicting the throttle documented at `:143-146`. Q7 comment-rot; reword.
3. **`pulses` array comment mislabels it "min transparency"** (`:228-229`, comment-analyzer). It is a per-part lightness multiplier (1 at rest, eased away during a note), not alpha, and 1 is not its minimum; `transparency` is the separate alpha var. Q7 comment-rot.
4. **`Math.sqrt(1 - t)` FR-pulse decay has no rationale note** (`:459`, comment-analyzer). One line: bright initial flash, slow tail. Q7, trivial.
5. **Public-writable derived geometry fields** (`canvas`, `canvasPadding`, `barWidth`, `choirHeight`, `partHeight`, `shimmerLoopId`, `playLoopId`; type-design-analyzer). Computed by private helpers, read only by private consumers, but exposed public-writable. Make `#private` (or `readonly` where fixed). Q7 encapsulation, latent.
6. **`#drawBarHighlight` `bar <= 0` vs `#drawVoiceParts` `bar === 0`** diverge on negative `bar` (code-reviewer). Unreachable (`bar` clamped `[0,139]`); align on one intro rule if the file is touched. Q7, noted.

**Report-freshness tooling note.** `bughunt_preflight.py` reported this report `fresh` (hash-based) while `check_rr_freshness.py` reported `stale` (commit-based: `92d6b37` vs HEAD `f5e7a74`), though the file is byte-identical. The two checks diverge whenever commits land that do not touch the target, and the survey method would then wrongly distrust a content-fresh report. Tracked as a Local tooling item.

Reviewer re-finds already recorded above (corroboration, no new entry): getContext-null (2026-07-08 item 3), the vestigial "Loading..." overwrite (2026-07-08 item 1), dead `source` field (2026-06-17 item 6), dead `FR_PULSE_*` constants and the refuted "too dark in dark mode" inference (Tech Debt 2 of 2026-07-08 / False Positive 4), the `transparency`-invariant (2026-06-17 item 7), the `self` closure (2026-06-17 item 2), the parallel arrays (2026-07-08 item 4), `Position`/`PartType` illegal states (2026-07-08 item 4), pointer-path `lilyData!` (Vera 790-08), the magic-formula comments (2026-06-17 item 5), and `ranges.get()!` versus `seek`'s tolerant lookup (documented by the `:550-551` comment).

## Investigations

**BT-v2 reclassification 2026-06-17.** All seven investigations are **resolved** —
none is pending. The last open one, item 4 (`seek()` using `notesByQuant`), was
resolved by #631 (see below). The entries are retained as the analysis record.

1. Is the `#init()` early return (`if (this.canvas != null) return;`) the root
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

2. Why does `MusicControls.ts` have `#isLooping` guard but `MusicCanvas.ts`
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

3. Does `#moveToPosition()` cause observable state desync? Direct assignment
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

4. `seek()` uses `notesByQuant` (sparse, integer-bar only) instead of
   `ranges` for finding section boundaries. The `ranges` Map is the correct
   data source for this operation, per Architecture-Canvas. Notes starting at
   fractional bar positions are missed because `notesByQuant` is keyed to
   integer quant positions only.

   **Resolved 2026-06-17 (#631, commit e9d552f):** `seek()` was rewritten to walk
   the half-open edges of `ranges` (the boundary-bearing source) rather than the
   integer `notesByQuant` scan, so fractional-bar section boundaries are now
   caught (`MusicCanvas.ts` lines 285-331). This also closed the user-facing
   defect [#598](https://github.com/wainwmr/spem-player/issues/598).

5. `getTouchPos` accesses `e.targetTouches[0]` without checking `length`.
   If a touch is cancelled or interrupted, this throws a TypeError.
   Confirmed by probe `probe-musiccanvas-empty-touches.cjs`.

   **Resolved 2026-05-27:** Bug, filed as board ticket
   [#388](https://github.com/wainwmr/spem-player/issues/388). **Fixed in PR
   [#406](https://github.com/wainwmr/spem-player/pull/406)** (merged
   2026-05-30): `changedTouches[0]` replaces `targetTouches[0]`, which the
   W3C spec guarantees is non-empty in a `touchend` handler.

6. **Vera-deferred defensive hardening cluster (re #388).**
   Six pre-existing concerns surfaced during the Vera gate on [#388](https://github.com/wainwmr/spem-player/issues/388):

   - No global error handler in `packages/pwa/index.ts` (Refactor).
   - `fireEvent` swallows listener exceptions (Refactor).
   - `changedTouches[0]` is safe (False positive — W3C guarantees non-empty for these events; #388 fixed the `targetTouches[0]` path).
   - Division-by-zero in `#getMousePos`/`#getTouchPos` if canvas height collapses to `<= 2 * canvasPadding` (Refactor).
   - No multi-touch policy statement in `#touchStarted` (Refactor).
   - `preventDefault()` called before `#getTouchPos`, suppressing scroll even if the getter throws (Refactor).
   **Resolved 2026-05-30:** Mixed. Four Refactor items, one False positive, all with no current user-visible impact. Best addressed in a coordinated session touching MusicCanvas + MusicElement + packages/pwa/index.ts together. Item [#290](https://github.com/wainwright1000/spem-tools/issues/290).

7. Extend canvas touch coverage — boundary, padding, multi-touch (re #327).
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
   case-insensitive-filesystem risk does not apply. (Re-confirmed 2026-06-17.)

2. **`colors()` recomputed per frame (perf lens hypothesis — refuted 2026-06-17).** `draw()`
   calls `colors()` many times per frame (`#drawVoiceParts` once per range segment, plus each
   draw helper). It looked like repeated `getComputedStyle`, but `colors()` (`common.ts:78`)
   memoises (`if (!reload && loadedColors) return loadedColors`), so after the first call each
   is a cheap object return. No per-frame style recomputation. Not a finding.

3. **`seek()` flip-logic untested (maintainability hypothesis — refuted 2026-06-17).** The #631
   `ranges`-edge rewrite looked like it might be unpinned, but `canvas.test.ts` has 23 `seek`
   references including the fractional-boundary forward/backward cases and the inner-edge
   "collective state does not flip" case (all tagged #598). The behaviour is pinned. Not a finding.

4. **The `FR_PULSE_*` constants are a Bug (KIMI cell, 2026-07-08) - refuted.** The inference was that
   the pulse "should" render at `FR_PULSE_LIGHTNESS_DARK` (90) and renders at 45. Commit `3bcd4ae`
   (2026-05-09), *"Make pulse lightness the same as selected part lightness (never dark)"*, is an
   explicit decision to the contrary. The render is intended; the constants are dead code (Tech Debt 2 of the
   2026-07-08 pass). A constant's name is not a specification when a later commit says otherwise.

5. **The bar-0 playhead suppression is a Bug (KIMI cell, 2026-07-08) - refuted.** `#drawBarHighlight`
   returns early at `this.bar <= 0`, so no playhead is drawn on the intro bar. [#419](https://github.com/wainwmr/spem-player/issues/419)
   records Mark confirming this is wanted ("Option A (hide)"), to match the score, which hides its own
   playhead there. `#drawVoiceParts`'s `bar === 0` branch is the matching "ready" state, not an
   inconsistency. Deliberate behaviour, on record.

6. **A click yields `bar = 140`, an undocumented sentinel (CLAUDE cell D4, 2026-07-08) - refuted.**
   Arithmetically impossible. The X clamp pins `clampedX` to `rect.width - cssPaddingX`, so the
   inverse map yields `floor(drawableWidth * barCount / drawableWidth) = barCount = 139`, never 140.
   The cell had assumed `barCount == 140`; that single wrong premise also turned its D5 ("`140` and
   `barCount` would mis-scale *if* they ever disagree") into a hypothetical, when they already
   disagree. It is why that cell missed [#790](https://github.com/wainwmr/spem-player/issues/790).

7. **The stretched and invisible "Loading..." text are Bugs (KIMI and ZIMI cells, 2026-07-08) - refuted
   on the success path.** Both faults are real, but the text is never presented in normal use: it is
   written and overwritten inside one synchronous task. Measured in Chromium (first rAF callback at
   625 ms, overwrite at 622 ms). Recorded as Tech Debt 1 of the 2026-07-08 pass, latent until the parse becomes asynchronous.
   The ZIMI cell additionally reasoned from a false premise, that "the numeric values coincide" between
   the `FR_PULSE_*` and the constants actually used: the saturations coincide (100), the lightnesses do
   not (45 against 90 and 50).

## Known / Yeah-We-Know

1. **`#updatePulses()` exact-key assumption at the 1/128 grid** (Vera-704 finding 704-02): `#updatePulses()` looks up onsets by an exact `notesByQuant` key at the current 1/128-bar position. This is valid for the shipped repertoire: every duration produces integer `sfths` on the 1/128 grid, and the only score scalings are integer multipliers on rests (`R\\breve*N`, `r4*5`), so no real onset lands off-grid. A future fractional-duration / tuplet onset (non-integer `sfths`) would be silently missed; the robust interval-scan fix is tracked as [#712](https://github.com/wainwmr/spem-player/issues/712). Recorded as a known limitation, not an active defect, because such onsets are unreachable in the shipped scores.

## Resolved

### Resolved by #790 merge (PR #857, commit a8b9455)

- **Defect #790** (the bar hit-test does not invert the bar drawing): fixed. The `#barSlots` accessor (barCount + 1) now governs both the forward map (`#calculateCanvasSize`, `#drawSelectionHighlight`) and the inverse map (`#projectToPosition`), which is clamped to the last bar index; the end-of-piece tests in `#drawBarHighlight`/`#drawVoiceParts` compare against `#barSlots`.
- **Defect #791** (the bottom band selected Choir VIII Soprano, not Bass): fixed, folded into #790. The part is resolved from the offset within the clamped choir (`rowFraction - choir`), clamped to the last part.
- **Tech Debt item 4** (hard-coded `140` in `#calculateCanvasSize` and `#drawSelectionHighlight`): resolved, folded into #790 via `#barSlots`.

### Resolved at the 2026-07-08 four-cell measurement run

Confirmed against `origin/main` at `110b599`, not inferred from the ticket state.

- **Defect: `#updatePulses` drops 16th-note onsets off the 1/16 quant grid** ([#704](https://github.com/wainwmr/spem-player/issues/704), closed) - fixed by `95e7c883`. `MusicCanvas.ts:392` now reads `Math.floor(this.bar * 128) / 128`, the grid `lily.ts` keys on. The latent half survives and is already tracked: see Known / Yeah-We-Know 1 and [#712](https://github.com/wainwmr/spem-player/issues/712).
- **Defect: the Y axis of the pointer mapping never scaled the padding into CSS pixels** ([#650](https://github.com/wainwmr/spem-player/issues/650), closed) - fixed by `dd3c6c7`. `#projectToPosition` now derives `cssPaddingY` from `rect.height / canvas.height` (`:702-703`). Verified by negative control: reverting that line on `main` turns exactly two tests red ("corrects the click row mapping on a short viewport" and its touch twin), so the fix is pinned. The bottom-edge part defect it left behind is [#791](https://github.com/wainwmr/spem-player/issues/791).
- **A collapsed `getBoundingClientRect` produced a `NaN` position** - fixed by the same `#650` change. `:710-712` now returns the origin when `drawableWidth <= 0 || drawableHeight <= 0`.

### Resolved at the 2026-06-17 BT-v2 sweep

- **Defect: `seek()` skips fractional-bar section boundaries** ([#598](https://github.com/wainwmr/spem-player/issues/598), closed) — fixed in [#631](https://github.com/wainwmr/spem-player/issues/631) (e9d552f): `seek()` walks `ranges` half-open edges. Was the report's only Defect.
- **Tech Debt: `play()` duplicate-loop guard** (old TD1) — `play()` now guards `if (this.playLoopId) cancelAnimationFrame(...)` (line 334); #245/#483.
- **Tech Debt: store bound listener references** (old TD2) — bound refs are fields (82-86), removed in `disconnectedCallback` (106-124); #203/#485.
- **Tech Debt: remove `console.log` from `canvas.test.ts`** (old TD3) — removed (verified 2026-06-17).
- **Tech Debt: `draw()` uses instance not global `ranges`/`dict`** (old TD9) — `draw()` reads `this.ranges`/`this.notesByQuant` (line 352); the globals no longer exist.
- **Tech Debt: disconnect/reconnect symmetry** (old TD10) — now symmetric: disconnect removes all listeners + cancels both loops; `#init` re-attaches all; `connectedCallback` restarts the loops. #485/#483/#554; Item [#128](https://github.com/wainwright1000/spem-tools/issues/128).

### Previously tracked

- [#298](https://github.com/wainwmr/spem-player/issues/298) — (closed — completed) Centre
  playhead on current note. Fixed in PR [#342](https://github.com/wainwmr/spem-player/pull/342); `#drawBarHighlight` now draws the vertical playhead at `(bar + 0.5) * barWidth` rather than the leading edge.

- [#419](https://github.com/wainwmr/spem-player/issues/419) — (closed — not_planned) MusicCanvas playhead during intro bar: hide to match score or keep visible? *(Todo, question label, assigned to Mark for perceptual decision)*. Split from #413 / PR #416 (Vera-413 finding #298-04).
- [#554](https://github.com/wainwmr/spem-player/issues/554) — (closed — completed) `MusicCanvas #shouldDraw` drops 50% of frames on 120Hz displays. Filed during bug hunt 2026-06-11; merged c1b8746 (static finding 11). VERA-554 Final Synthesis (cycle 1) on the ticket: 3 passes, 26 findings, 1 critical / 8 important all resolved; four deferred findings added as refactor items 13–16.
- [#203](https://github.com/wainwmr/spem-player/issues/203) — (closed — completed)
  disconnectedCallback leaves canvas listeners and breaks reconnect *(closed)*.
  Fixed in PR [#485](https://github.com/wainwmr/spem-player/pull/485).

- [#204](https://github.com/wainwmr/spem-player/issues/204) — (closed — completed) Canvas click
  and touch return wrong bar on narrow viewports *(closed)*.
  Fixed in PR [#526](https://github.com/wainwmr/spem-player/pull/526).

- [#244](https://github.com/wainwmr/spem-player/issues/244) — (closed — completed) seek() throws
  TypeError when advancing through bars with no notes *(closed)*.
  Fixed in PR [98bb64b](https://github.com/wainwmr/spem-player/commit/98bb64b).

- [#245](https://github.com/wainwmr/spem-player/issues/245) — (closed — completed) Duplicate
  animation loops waste CPU and shimmer fails to restart on reconnect *(closed)*.
  Fixed in PR [#483](https://github.com/wainwmr/spem-player/pull/483).

- [#326](https://github.com/wainwmr/spem-player/issues/326) — (closed — completed) Canvas hover
  mutates active position without click *(Todo)*

- [#327](https://github.com/wainwmr/spem-player/issues/327) — (closed — not_planned) Touch on canvas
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
