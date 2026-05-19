- **Generated:** 2026-05-17 09:30 UTC
- **Updated:** 2026-05-18 00:47:30 local
- **Commit:** 2f7683e
- **Scope:** src/ts/MusicScore.ts
- **Target file hash:** dd3755fe6910bcde495658532dcdb6c8f2564d6a91f8884a07b153bcfbe8dc41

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
- Clusters `<line>` elements by parent-transform Y to identify the 5 staff rows,
  used by `#updatePartHighlight()`.
- Creates a `score-clef-overlay` div containing a cloned SVG (highlights
  stripped) to keep clef symbols visible during horizontal scroll.

**Key data structures:**

- `bars: number[]` — x-coordinates of bar boundaries, including 0 at start and
  `svgWidth` at end. Parsed from SVG at load time.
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
  The `music-score-loaded` event still fires inside `#loadSvg()` before the DOM
  is updated — fix pending in ticket #273 (currently in Review).
- **Part highlighting clustering:** `#updatePartHighlight()` infers staff rows
  by clustering `<line>` elements. This is fragile to SVG structural changes and
  silently disables the highlight if exactly 5 clusters are not found.

Emotional indicators: no `console.log` in the current version except error
paths, no commented-out code, no dead code. One detailed comment block
explaining the SVG parsing strategy (lines 390–399).

## Markers and attack vectors

- **Mapped markers:** None in this file.
- **Unmapped markers:** None.
- **Defensive inconsistency:** `disconnectedCallback()` removes `wheel` and
  `mousemove` listeners but not the `click` listener (`scoreClicked`). Attack
  vector: connect, disconnect, reconnect, then dispatch a click event and verify
  `scoreClicked` fires exactly once.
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
  in the intro-bar region of the score and verify bar 0 is not set.

## Test coverage

- **File:** `src/test/score.test.ts`
- **Status:** 19 tests pass (individual run and full suite).
- **Coverage (2026-05-17):** Statements 88.18%, Branches 64.13%, Functions
  92.59%, Lines 91.18%.
- **Uncovered lines:** 304–331 (early-exit branches in `#updatePartHighlight`
  clustering loop: `!parent`, `!transform`, `!match`), 338–339 (`!cluster`
  guard after sort), 407 (`return 0` in `getBars` map for null
  `parentElement`).

**Must test:**

- `disconnectedCallback()` fully cleans up all three listeners (click, wheel,
  mousemove).
- `getBars()` with SVGs containing empty or whitespace-only `<tspan>` elements.
- `#updatePartHighlight()` when `clusters.length !== 5` — verifies graceful
  fallback without throwing.

**Should test:**

- Rapid consecutive `setChoir()` calls to verify no DOM inconsistency.
- `scoreClicked()` when `getScreenCTM()` returns null.
- `scoreClicked()` when the click lands in the intro-bar region (x < bars[1]).

**Skip:**

- `#loadSvg()` error path for missing SVG files — loud failure, obvious console
  error.
- Malformed `viewBox` handling — requires manually corrupted SVG input.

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
74–82.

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

**Location:** Lines 411–412.

```typescript
const commaPos = translate.indexOf(",");
const x = Number(translate.substring(10, commaPos));
```

Index 10 assumes `"translate("` prefix exactly (10 characters). If LilyPond
changes its SVG output format, parsing fails silently (producing NaN, filtered
out by the `bar > 6` guard).

**Recommended fix:** use a regular expression:
`/translate\s*\(\s*([\d.]+)/`.

### 4. `getBars()` treats empty tspans as valid bar numbers

**Location:** Line 403.

```typescript
.filter((tspan) => !isNaN(Number(tspan.innerHTML)))
```

`Number("")` evaluates to `0`, which passes the filter. Empty `<tspan>` elements
inside transformed groups produce false bar boundaries at x=0, which are then
suppressed by the `bar > 6` filter. The fix is defensive, not a current
failure.

**Recommended fix:** add a length check:
`!isNaN(Number(tspan.innerHTML)) && tspan.innerHTML.trim().length > 0`.

### 5. `scoreClicked()` does not guard against null `getScreenCTM()`

**Location:** Lines 123–124.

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

## Investigation items

### A. Rapid choir-switching race condition

**Status:** unprocessed (investigation file not yet created)

`setChoir()` and `setScoreType()` both call `await this.#loadScore()` without
cancellation. Rapid consecutive calls can interleave: the second load may
overwrite `innerHTML` before the first load finishes its `getBars()` and
`highlight()` calls.

**What would confirm this:** simulate rapid `setChoir()` calls with artificially
delayed SVG imports and inspect `this.svg.isConnected` and `this.bars.length`
after all promises settle.

### B. Duplicate bar positions from multi-staff SVG

**Status:** unprocessed (investigation file not yet created)

`getBars()` collects all `<tspan>` elements containing numbers. In a multi-staff
score, the same bar number may appear on multiple staves at the same x position,
producing duplicate entries in `bars`. Duplicate positions would cause
zero-width highlight bars.

**What would confirm this:** log the `bars` array after loading and check for
consecutive duplicate values.

### C. Malformed or missing viewBox handling

**Status:** unprocessed (investigation file not yet created)

`#loadScore()` parses the SVG `viewBox` attribute. If the attribute is missing
or malformed, `viewBoxParts` may have fewer than 4 elements, producing `NaN`.
This propagates to `getBars()` and `scrollSmooth()`, causing undefined scroll
behaviour.

**What would confirm this:** create a minimal SVG without a `viewBox`, load it
into `MusicScore`, and observe whether `scrollSmooth()` throws or scrolls
incorrectly.

### D. `scoreClicked()` silently excludes clicks in the intro-bar region

**Status:** unprocessed

`scoreClicked()` uses `if (result)` (line 127) where `result` is returned by
`Array.prototype.find`. The `bars` array starts with `bars[0] = 0` (from
`bars.unshift(0)`). If the user clicks before the first real bar line, `find`
returns `bars[0] = 0`, which is falsy — the click is ignored. Bar 0 (the intro
bar) is unreachable via click.

This may be intentional (the intro bar has fewer beats and may not be a valid
seek target), or it may be an accidental 0-falsy trap.

**What would confirm this:** determine from `index.ts` or design intent whether
bar 0 is a valid seek target. If yes, fix `if (result !== undefined)`. If no,
add a comment explaining the intent.

## Already tracked

- **[#41](https://github.com/wainwmr/spem-player/issues/41)** — Copyright
  symbol is illegible in mensural notation.
- **[#99](https://github.com/wainwmr/spem-player/issues/99)** — Looks ugly
  when bar wraps to next line.
- **[#112](https://github.com/wainwmr/spem-player/issues/112)** — Highlight
  indicator width is hard-coded to 7px in `MusicScore.ts`. *(Todo, specified)*
- **[#273](https://github.com/wainwmr/spem-player/issues/273)** —
  `MusicScore` fires `music-score-loaded` before score is in the DOM. *(Review)*
- **[#298](https://github.com/wainwmr/spem-player/issues/298)** — Centre
  playhead on current note. Adjusted `scrollSmooth()` offset so the 7px
  `highlightPosition` rect is centred on the playback position. *(In Progress)*
- **Resolved:** Global DOM query (`document.querySelector("music-score svg")`)
  fixed — now uses `this.scrollArea?.querySelector("svg")` (line 153). Removed
  from refactor items.
- Workbench #62 — Rapid choir switching race condition
- Workbench #63 — Duplicate bar positions from multi-staff SVG
- Workbench #64 — Malformed or missing viewBox handling
- Workbench #129 — scoreClicked() silently excludes clicks in the intro-bar region
