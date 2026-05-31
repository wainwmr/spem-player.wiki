- **Generated:** 2026-05-19 19:36 UTC
- **Updated:** 2026-05-25
- **Commit:** 3007812
- **Scope:** src/ts/MusicScore.ts
- **Target file hash:** af8dd7a703fd23c8460457071de38a6a2876eec9e2aae24286ca361c3c10c59a

## Summary

- Refactor items: 9
- Investigation items: 4
- Bugs filed: 2
- Audited: 2026-05-25

## File-level summary

`src/ts/MusicScore.ts` (422 lines) implements the `music-score` custom element:
SVG sheet music display, bar detection, per-part highlighting, auto-scroll during
playback, and click-to-seek.

**Architecture:**

- Extends `MusicElement` (`src/ts/MusicElement.ts`), inheriting attribute-change
  propagation and custom event dispatch.
- Loads SVG scores dynamically via `import()` with `?raw` suffix (Vite handles
  these as string imports).
- Parses bar positions from LilyPond-generated SVG by extracting `translate`
  attributes from `<g>` elements that contain numeric `<tspan>` text.
- Maintains three highlight rectangles: `highlightBar` (full bar width),
  `highlightPosition` (thin position indicator during playback), and
  `highlightPart` (full-height tint for the selected part's staff row).
- Since PR [#342](https://github.com/wainwmr/spem-player/pull/342) (#298),
  `highlightPosition` references an `<svg:mask>` (`#hPosMask`) constructed
  in `connectedCallback`. The mask contains a white `<rect>` cut-out
  (matching `indicatorWidth = svgWidth / 600`) and a black dashed centre
  line. Effect: the playhead now contains a dashed centre line through it
  so the underlying note remains visible. The clef overlay clone strips
  `#hPosMask` to avoid duplicate ids in the DOM. The previous hardcoded
  `"7"` width was replaced; `indicatorWidth` now drives both the
  highlight rectangle and the mask cut-out, resolving ticket
  [#112](https://github.com/wainwmr/spem-player/issues/112). The mask's `<rect>`
  cut-out and dashed-line children are now accessed via typed `maskRect` /
  `maskLine` (definite-assignment) fields rather than positional
  `children[0]`/`[1]`, since PR
  [#416](https://github.com/wainwmr/spem-player/pull/416) (from #298 findings).
- Clusters `<line>` elements by parent-transform Y to identify the 5 staff rows,
  used by `#updatePartHighlight()`.
- Creates a `score-clef-overlay` div containing a cloned SVG (highlights
  stripped) to keep clef symbols visible during horizontal scroll.

**Key data structures:**

- `bars: number[]` — x-coordinates of bar boundaries, including 0 at start and
  `svgWidth` at end. Parsed from SVG at load time. After
  [#320](https://github.com/wainwmr/spem-player/issues/320), `bars[1]` is
  load-bearing for click semantics in `scoreClicked` — clicks left of
  `bars[1]` resolve to bar 0 (the intro region); see the JSDoc on the field
  in `MusicScore.ts:18-23` for the invariant.
- `svg: SVGGraphicsElement | null` — reference to the loaded SVG root.
- `svgWidth`, `svgHeight` — extracted from SVG `viewBox` attribute.

**Consumption path:** Registered as `<music-score>` in `index.html`. Managed by
`index.ts`, which sets attributes (`choir`, `part`, `bar`, `playing`,
`score-type`) and listens for `music-score-loaded` and `music-score-click`
events. Tested by `src/test/score.test.ts`.

## Code character

Low-to-moderate error proneness. The dominant risk categories are:

- **SVG parsing fragility:** `getBars()` relies on hardcoded string slicing
  and numeric content detection. Format changes in LilyPond output or unexpected
  `<tspan>` content break bar detection silently.
- **DOM lifecycle gaps:** `disconnectedCallback()` removes `wheel` and
  `mousemove` listeners but not the `click` listener. `connectedCallback()` is
  marked `async` despite containing no `await` expressions.
- **Async race conditions:** `setChoir()` and `setScoreType()` both `await`
  score loading without cancellation. Rapid consecutive calls can interleave.
- **Part highlighting clustering:** `#updatePartHighlight()` infers staff rows
  by clustering `<line>` elements. This is fragile to SVG structural changes and
  silently disables the highlight if exactly 5 clusters are not found. It also
  fails to clear the dimming style on cluster mismatch, leaving stale CSS.

Emotional indicators: no `console.log` in the current version except error
paths, no commented-out code, no dead code. One detailed comment block
explaining the SVG parsing strategy (lines 390--399).

## Markers and attack vectors

- **Mapped markers:** None in this file.
- **Unmapped markers:** None.
- **Defensive inconsistency:** `disconnectedCallback()` removes `wheel` and
  `mousemove` listeners but not the `click` listener (`scoreClicked`). Attack
  vector: connect, disconnect, reconnect, then dispatch a click event and verify
  `scoreClicked` fires exactly once. Confirmed by probe `probe-disconnect-leak.ts`.
- **Empty tspan:** `getBars()` uses `!isNaN(Number(tspan.innerHTML))` to filter
  numeric tspans. `Number("")` evaluates to `0`, which passes the filter. An
  empty tspan inside a transformed `<g>` is treated as bar 0. Attack vector:
  inject an empty tspan with a large x-transform into the SVG and observe an
  extra false bar boundary.
- **Transform string fragility:** `getBars()` assumes `"translate("` is exactly
  10 characters with no spaces (line 412). Attack vector: modify the SVG to use
  `translate (123.45, ...)` and observe that the bar is silently dropped.
- **Zero-truthy bar click:** `scoreClicked()` uses `if (result)` (line 127)
  where `result` is the return value of `Array.find`. If the found bar boundary
  is `bars[0] = 0` (falsy), the click is silently ignored. Attack vector: click
  in the intro-bar region of the score and verify bar 0 is not set. Confirmed by
  probe `probe-introbar-click.ts`.
- **Dimming style leak:** `#updatePartHighlight()` does not clear
  `dimStyle.textContent` when `clusters.length !== 5` or when `!this.svg`.
  Attack vector: select a part on a valid SVG, then load a malformed SVG and
  verify the dimming CSS persists. Confirmed by probe `probe-cluster-mismatch.ts`.
- **viewBox parsing:** `#loadScore()` uses `viewBoxString?.split(" ")` which
  fails on double spaces (e.g. `"0  0  100  200"`). Confirmed by probe
  `probe-viewbox-parsing.ts`.

## Test coverage

- **File:** `src/test/score.test.ts`
- **Status:** 19 tests pass (individual run). All-bars test times out under full
  Vitest suite load (ticket #307).
- **Coverage (2026-05-19):** Statements 88.18%, Branches 64.13%, Functions
  92.59%, Lines 91.18%.
- **Uncovered lines:** 307--331 (early-exit branches in `#updatePartHighlight`
  clustering loop: `!parent`, `!transform`, `!match`), 338--339 (`!cluster`
  guard after sort), 407 (`return 0` in `getBars` map for null
  `parentElement`).

**Must test:**

- `disconnectedCallback()` fully cleans up all three listeners (click, wheel,
  mousemove).
- `getBars()` with SVGs containing empty or whitespace-only `<tspan>` elements.
- `#updatePartHighlight()` when `clusters.length !== 5` — verifies graceful
  fallback without throwing and that dimming style is cleared.

**Should test:**

- Rapid consecutive `setChoir()` calls to verify no DOM inconsistency.
- `scoreClicked()` when `getScreenCTM()` returns null.
- `scoreClicked()` when the click lands in the intro-bar region (x < bars[1]).
- `setScoreType()` with malformed `viewBox` attribute.

**Skip:**

- `#loadSvg()` error path for missing SVG files — loud failure, obvious console
  error.
- Malformed `viewBox` handling in production — LilyPond generates valid
  viewBox strings; this is a defensive gap only.

## Call frequency

- `connectedCallback()` — once per element instantiation.
- `attributeChangedCallback()` — on every attribute change (choir, part, bar,
  playing, score-type).
- `setChoir()` — triggered by user selection or URL params via `index.ts`.
- `setBar()` — triggered by user input, keyboard navigation, or audio sync via
  `MusicControls.ts`.
- `setPlaying()` — triggered by play/pause via `MusicControls.ts`.
- `scrollSmooth()` — called on every `setBar()` and after score load. Hot path
  during playback.
- `highlight()` — called on every `setBar()`, `setPlaying()`, and after score
  load. Hot path during playback.
- `scoreClicked()` — on every mouse click inside the element.
- `getBars()` — once per score load.
- `#updatePartHighlight()` — on every part change and every score load.
- `#loadSvg()` / `#loadScore()` — once per choir or score-type change.

## Static analysis findings

None identified beyond the items in Refactor and Investigation sections below.

## Refactor items

### 1. `disconnectedCallback()` does not remove click listener

**Location:** `connectedCallback()` line 67, `disconnectedCallback()` lines
74--82.

`connectedCallback()` adds a `click` listener via `this.addEventListener("click",
this.scoreClicked)`. `disconnectedCallback()` removes `wheel` and `mousemove`
but omits `click`. If the element is disconnected and reconnected, `scoreClicked`
fires twice per click — the wrong bar gets set.

**Recommended fix:** add `this.removeEventListener("click", this.scoreClicked);`
in `disconnectedCallback()`.

### 2. `connectedCallback()` is async with no await

**Location:** Line 40.

The method contains no `await` expressions. The `async` keyword is misleading
and returns a Promise the browser ignores.

**Recommended fix:** remove the `async` keyword from `connectedCallback()`.

### 3. `getBars()` uses hardcoded string slicing for transform parsing

**Location:** Lines 411--412.

```typescript
const commaPos = translate.indexOf(",");
const x = Number(translate.substring(10, commaPos));
```

Index 10 assumes `"translate("` prefix exactly (10 characters). If LilyPond
changes its SVG output format, parsing fails silently (producing NaN, filtered
out by the `bar > 6` guard).

**Recommended fix:** use a regular expression:
`/translate\s*\(\s*([\d.]+)/`.

### 4. `getBars()` treats empty and whitespace-only tspans as valid bar numbers

**Location:** Line 403.

```typescript
.filter((tspan) => !isNaN(Number(tspan.innerHTML)))
```

`Number("")` evaluates to `0`, and `Number("  ")` also evaluates to `0`, both
of which pass the filter. Empty or whitespace-only `<tspan>` elements inside
transformed groups produce false bar boundaries at x=0, which are then
suppressed by the `bar > 6` filter. The fix is defensive, not a current
failure. Reconfirmed by probe during 2026-05-25 bug hunt.

**Recommended fix:** add a length check:
`!isNaN(Number(tspan.innerHTML)) && tspan.innerHTML.trim().length > 0`.

### 5. `scoreClicked()` does not guard against null `getScreenCTM()`

**Location:** Lines 123--124.

```typescript
const m = this.svg.getScreenCTM();
var cursorpt = pt.matrixTransform(m?.inverse());
```

`m?.inverse()` returns `undefined` when `m` is null. `matrixTransform(undefined)`
applies an identity matrix — raw screen coordinates are used instead of SVG
coordinates, producing wrong bar selection.

`getScreenCTM()` returns null for unrendered elements (hidden or disconnected).
A click cannot reach a hidden element in practice, but the path is unguarded.

**Recommended fix:** add `if (!m) return;` before the `matrixTransform` call.

### 6. `#updatePartHighlight()` does not clear dimming style on cluster mismatch

**Location:** Lines 328--332, 278--281.

When `clusters.length !== 5` or `!this.svg`, the method sets
`highlightPart.style.fillOpacity = "0"` and returns, but it does not clear
`dimStyle.textContent`. If the user had previously selected a part, the old
dimming CSS persists on the new SVG.

**Recommended fix:** set `dimStyle.textContent = ""` before every early return
where a part was previously selected.

### 7. Constructor is empty

**Location:** Lines 36--38.

The constructor calls `super()` and does nothing else. It can be removed; the
compiler will insert the `super()` call automatically.

### 8. `strokeWidth="5px"` on highlight elements is a no-op

**Location:** Lines 50, 58.

`highlightPosition` and `highlightBar` are `<rect>` elements styled with
`fillOpacity`, not stroke. The `strokeWidth` property has no visual effect.

**Recommended fix:** remove both `strokeWidth` assignments.

### 9. `setScoreType()` silently falls back to default on invalid input

**Location:** Lines 410--416.

```typescript
async setScoreType(s: string) {
  this.scoreType = s;
  if (config.scores.indexOf(s) < 0) {
    this.scoreType = config.scores[0];
  }
  await this.#loadScore();
}
```

Invalid score types (e.g., via direct attribute manipulation or malformed URLs)
are silently corrected to the default. No error is logged, no event is fired,
and the caller has no signal that the requested type was rejected.

**Recommended fix:** log a `console.warn` when falling back, or reject the
invalid value without reloading. Consider firing an event so `index.ts` can
surface the error to the user.

## Investigation items

### Z. scoreClicked silent-failure surface + bars[] invariant hardening (deferred from Vera-320 cycle 1)

10 deferred findings from the Vera gate on [#320](https://github.com/wainwmr/spem-player/issues/320) cover the broader weakness — `bars: number[]` underexpresses its invariants and `scoreClicked` has three silent-failure paths (CTM null, far-right click, negative-x click). Tracked as Workbench Item [#275](https://github.com/wainwright1000/spem-tools/issues/275); pairs with whoever next touches `MusicScore.ts`. The fix in [#320](https://github.com/wainwmr/spem-player/issues/320) added the comment anchors that future hardening will land on.

### A. Rapid choir-switching race condition

**Status:** unprocessed. Tracked as Item [#62](https://github.com/wainwright1000/spem-tools/issues/62).

`setChoir()` and `setScoreType()` both call `await this.#loadScore()` without
cancellation. Rapid consecutive calls can interleave: the second load may
overwrite `innerHTML` before the first load finishes its `getBars()` and
`highlight()` calls.

**What would confirm this:** simulate rapid `setChoir()` calls with artificially
delayed SVG imports and inspect `this.svg.isConnected` and `this.bars.length`
after all promises settle.

**Resolved 2026-05-27:** Bug — filed as board ticket
[#391](https://github.com/wainwmr/spem-player/issues/391). Probe
`probe-race-condition.test.ts` confirmed `this.svg.isConnected === false` and
`this.svg !== document.querySelector("svg")` after rapid `setChoir()` calls.
Item [#62](https://github.com/wainwright1000/spem-tools/issues/62) closed.

### B. Duplicate bar positions from multi-staff SVG

**Status:** resolved (false positive)

Probe `probe_bars.py` scanned 4 SVGs (`Choir I A`, `Choir I B`, `Choir II A`,
`Choir IV B`). After applying the same `x > 6` filter that `getBars()` uses,
zero duplicates were found. The only duplicate bar number is bar 8 appearing
three times (once at the real position, twice at x~1.48 from tenor clef
artifacts), which is correctly filtered out by the `x > 6` guard.

Reconfirmed during 2026-05-25 bug hunt: `bars.length` test expects 139, which
matches the 137 detected bar numbers plus the two boundary values (0 and
svgWidth). No duplicate positions are produced by current SVGs.

**Resolved 2026-05-27:** False positive. Probe `probe-duplicate-bars.cjs`
scanned all 8 SVGs; zero consecutive duplicate bar positions after the `x > 6`
filter. Item [#63](https://github.com/wainwright1000/spem-tools/issues/63)
closed.

### C. Malformed or missing viewBox handling

**Status:** resolved. Tracked as Item [#64](https://github.com/wainwright1000/spem-tools/issues/64).

`#loadScore()` parses the SVG `viewBox` attribute using `split(" ")`. Probe
`probe-viewbox-parsing.ts` confirmed that double spaces (e.g. `"0  0  100  200"`)
cause `svgWidth` and `svgHeight` to be parsed as `0` instead of the correct
values. Missing or malformed viewBox produces NaN, which propagates to
`getBars()`, `scrollSmooth()`, and `#createClefOverlay()`. LilyPond emits valid
viewBox strings, so this is a defensive gap. Reconfirmed by probe during
2026-05-25 bug hunt (`probe-viewbox-parse.cjs`).

**Recommended fix:** Extract viewBox parsing into `parseViewBox()` helper.
Validate: attribute exists, 4 parts, all numeric, positive dimensions. Return
early from `#loadScore()` with `console.error` if invalid. Test helper with
null, short strings, non-numeric values, and zero/negative dimensions.

### D. `scoreClicked()` silently excludes clicks in the intro-bar region

**Status:** resolved — confirmed bug, converted to board ticket
[#320](https://github.com/wainwmr/spem-player/issues/320). Workbench item
[#129](https://github.com/wainwright1000/spem-tools/issues/129) closed.

`scoreClicked()` uses `if (result)` (line 127) where `result` is returned by
`Array.prototype.find`. The `bars` array starts with `bars[0] = 0` (from
`bars.unshift(0)`). If the user clicks before the first real bar line, `find`
returns `bars[1]` (the first bar with x > cursorpt.x), which sets bar = 1.
Bar 0 (the intro bar) is unreachable via click.

Probe `probe-introbar-click.ts` confirmed: clicks at 0 < x < bars[1] map to
bar 1, not bar 0. Reconfirmed by probe during 2026-05-25 bug hunt
(`probe-intro-bar-click.cjs`).

## Already tracked

- **[#92](https://github.com/wainwmr/spem-player/issues/92)** — Forced
  reflow on initial load. Fixed in PR [#354](https://github.com/wainwmr/spem-player/pull/354); `#loadScore()` now defers `scrollSmooth()` via `requestAnimationFrame` so layout reads (`offsetWidth`, `getBoundingClientRect`) happen against clean post-paint layout rather than forcing a synchronous reflow on the freshly inserted SVG. The deferred call still runs on every score load; regression guarded by an `e2e/smoke.spec.ts` scroll-on-?bar test.
- **[#298](https://github.com/wainwmr/spem-player/issues/298)** — Centre
  playhead on current note. Fixed in PR [#342](https://github.com/wainwmr/spem-player/pull/342); introduced `highlightMask` with dashed cut-out.
- **[#112](https://github.com/wainwmr/spem-player/issues/112)** — Highlight
  indicator width is hard-coded to 7px in `MusicScore.ts`. Fixed in PR [#335](https://github.com/wainwmr/spem-player/pull/335); the width is now `indicatorWidth = svgWidth / 600`, kept in lock-step with the mask cut-out by PR [#342](https://github.com/wainwmr/spem-player/pull/342).
- **[#307](https://github.com/wainwmr/spem-player/issues/307)** —
  `score.test.ts` all-bars test times out under full Vitest suite load. *(Todo,
  specified)*
- Item [#62](https://github.com/wainwright1000/spem-tools/issues/62) — (closed — completed) Rapid choir switching race condition
- Item [#64](https://github.com/wainwright1000/spem-tools/issues/64) — (closed — completed) Malformed or missing viewBox handling
- **[#320](https://github.com/wainwmr/spem-player/issues/320)** — Clicking
  intro bar selects bar 1 instead of bar 0. *(Todo, unspecified)*
