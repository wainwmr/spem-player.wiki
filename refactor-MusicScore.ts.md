- **Generated:** 2026-05-10 09:18 local time
- **Updated:** 2026-05-15 22:45 local time
- **Commit:** 6b72df7
- **Target file hash:** 667d9ed4b3381d870210f1bcbd40032b27e865f3782f9396ecffa007b927cbb1

## File-level summary

`src/ts/MusicScore.ts` (359 lines) implements the `music-score` custom element: SVG sheet music display with bar highlighting, auto-scroll during playback, and click-to-seek.

**Architecture:**

- Extends `MusicElement` (`src/ts/MusicElement.ts`), inheriting attribute-change propagation and custom event dispatch.
- Loads SVG scores dynamically via `import()` with `?raw` suffix (Vite handles these as string imports).
- Parses bar positions from LilyPond-generated SVG by extracting `translate` attributes from `<g>` elements that contain numeric `<tspan>` text.
- Maintains two highlight rectangles: `highlightBar` (full bar width) and `highlightPosition` (thin position indicator during playback).

**Key data structures:**

- `bars: number[]` — x-coordinates of bar boundaries, including 0 at start and `svgWidth` at end. Parsed from SVG at load time.
- `svg: SVGGraphicsElement | null` — reference to the loaded SVG root.
- `svgWidth`, `svgHeight` — extracted from SVG `viewBox` attribute.

## Code character

Low-to-moderate error proneness. The dominant risk categories are:

- **SVG parsing fragility:** `getBars()` relies on hardcoded string slicing and numeric content detection. Format changes in LilyPond output or unexpected `<tspan>` content break bar detection silently.
- **DOM lifecycle gaps:** `connectedCallback()` is incorrectly `async`, `disconnectedCallback()` removes only one of two event listeners, and the SVG reference is queried from the global document rather than the element scope.
- **Async race conditions:** `setChoir()` and `setScoreType()` both `await` score loading without cancellation. Rapid consecutive calls can interleave. Fixed in PR #274: `music-score-loaded` event now fires at the end of `#loadScore()` rather than inside `#loadSvg()`, ensuring the event signals a fully-ready DOM.

Emotional indicators: no console.logs in the current version, no commented-out code, no dead code. One detailed comment block explaining the SVG parsing strategy (lines 235–244).

## Markers and attack vectors

- **Mapped markers:** None in this file.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Defensive inconsistency:** `disconnectedCallback()` removes the wheel listener but not the click listener. Attack vector: connect, disconnect, then verify `scoreClicked` is still reachable via dispatched click events.
- **Empty tspan parsing:** `getBars()` uses `!isNaN(Number(tspan.innerHTML))` to filter numeric tspans. `Number("")` evaluates to `0`, which passes the filter. An empty tspan inside a transformed `<g>` is treated as bar 0 and added to the bars array. Attack vector: inject an empty tspan with a large x-transform into the SVG and observe an extra false bar boundary.
- **Global query:** `#loadScore()` queries `document.querySelector("music-score svg")` instead of `this.querySelector("svg")`. Attack vector: instantiate two `music-score` elements, load different choirs in each, and verify that the first element’s `svg` property points to the second element’s DOM.
- **Transform string fragility:** `getBars()` assumes `translate(` is exactly 10 characters with no spaces. Attack vector: modify the SVG to use `translate (123.45, ...)` and observe that the bar is silently dropped (producing NaN, filtered out).

## Test coverage

- **File:** `src/test/score.test.ts`
- **Status:** 20 tests pass (individual run). All pass in the full suite.
- **Coverage:** Statements 88.18%, Branches 64.13%, Functions 92.59%, Lines 91.18%.
- **Uncovered lines:** 62–64 (`disconnectedCallback` / `#preventVerticalScroll`), 105–106 (`#loadSvg` error path), 252 (`getBars` missing parent fallback).

**Must test:**

- `getBars()` with SVGs containing empty or whitespace-only tspans.
- `disconnectedCallback()` fully cleans up all listeners.

**Should test:**

- Rapid consecutive `setChoir()` calls to verify no DOM inconsistency.
- `scoreClicked()` when `getScreenCTM()` returns null.

**Skip:**

- `#loadSvg()` error path for missing SVG files — loud failure, obvious console error.
- Malformed `viewBox` handling — requires manually corrupted SVG input.

## Call frequency

- `connectedCallback()` — once per element instantiation.
- `attributeChangedCallback()` — on every attribute change (choir, part, bar, playing, score-type).
- `setChoir()` — triggered by user selection or URL params via `index.ts`.
- `setBar()` — triggered by user input, keyboard navigation, or audio sync via `MusicControls.ts`.
- `setPlaying()` — triggered by play/pause via `MusicControls.ts`.
- `scrollSmooth()` — called on every `setBar()` and after score load.
- `highlight()` — called on every `setBar()`, `setPlaying()`, and after score load.
- `scoreClicked()` — on every mouse click inside the element.
- `getBars()` — once per score load (after each `setChoir()` or `setScoreType()`).
- `#loadSvg()` / `#loadScore()` — once per choir or score-type change.

## Refactor items

### 1. Global DOM query should be scoped

**Location:** Line 115.

```typescript
this.svg = document.querySelector("music-score svg");
```

This should be `this.querySelector("svg")`. If multiple `music-score` elements exist, or if the element is inside a shadow root, the global query returns the wrong SVG or null.

**Recommended fix:** change to `this.querySelector("svg")`.

### 2. disconnectedCallback() does not remove click listener

**Location:** Lines 51 and 57–60.

`connectedCallback()` adds a click listener. `disconnectedCallback()` removes only the wheel listener. The click listener leaks if the element is detached.

**Recommended fix:** add `this.removeEventListener("click", this.scoreClicked);` in `disconnectedCallback()`.

### 3. connectedCallback() is async with no await

**Location:** Line 31.

The method contains no `await` expressions. The `async` keyword is unnecessary and misleading.

**Recommended fix:** remove the `async` keyword.

### 4. getBars() uses hardcoded string slicing for transform parsing

**Location:** Lines 256–257.

```typescript
const commaPos = translate.indexOf(",");
const x = Number(translate.substring(10, commaPos));
```

This assumes the transform string always starts with exactly `translate(` (10 characters) and contains a comma. If LilyPond changes its SVG output format, parsing fails silently (producing NaN, which is then filtered out).

**Recommended fix:** use a regular expression to extract the x-coordinate, e.g. `/translate\s*\(\s*([\d.]+)/`.

### 5. getBars() treats empty tspans as valid bar numbers

**Location:** Line 248.

```typescript
.filter((tspan) => !isNaN(Number(tspan.innerHTML)))
```

Empty strings evaluate to `0`, passing the filter. Empty tspans inside transformed groups produce false bar boundaries.

**Recommended fix:** add a length check: `!isNaN(Number(tspan.innerHTML)) && tspan.innerHTML.length > 0`.

## Investigation items

### A. Rapid choir switching race condition

**Investigation document:** `scripts/investigations/MusicScore.ts-rapid-choir-switching-race-condition.md` (status: unprocessed)

`setChoir()` (line 140) and `setScoreType()` (line 227) both call `await this.#loadScore()` without cancellation. Rapid consecutive calls (e.g., user pressing digit keys quickly) can interleave: the second load may overwrite `innerHTML` before the first load finishes its `getBars()` and `highlight()` calls. A probe with two rapid `setChoir()` calls passed, but the race may only manifest under slower network conditions or with distinct choirs where SVG load times differ.

**What would confirm this:** simulate rapid `setChoir()` calls with artificially delayed SVG imports and inspect `this.svg.isConnected` and `this.bars.length` after all promises settle.

### B. Duplicate bar positions from multi-staff SVG

**Investigation document:** `scripts/investigations/MusicScore.ts-duplicate-bar-positions-from-multi-staff-svg.md` (status: unprocessed)

`getBars()` collects all `<tspan>` elements containing numbers. In a multi-staff score, the same bar number may appear on multiple staves at the same x position, producing duplicate entries in the `bars` array. Duplicate positions would cause zero-width highlight bars (`width = bars[i] - bars[i-1] = 0`).

**What would confirm this:** log the `bars` array after loading and check for consecutive duplicate values.

### C. Malformed or missing viewBox handling

**Investigation document:** `scripts/investigations/MusicScore.ts-malformed-or-missing-viewbox-handling.md` (status: unprocessed)

`#loadScore()` at lines 122–125 parses the SVG `viewBox` attribute. If the attribute is missing or malformed, `viewBoxParts` may have fewer than 4 elements, producing `NaN`. This propagates to `getBars()` (line 264: `bars.push(this.svgWidth)`) and `scrollSmooth()` (line 211: `isNaN(width) ? this.svgWidth : width`), causing undefined scroll behaviour.

**What would confirm this:** create a minimal SVG without a `viewBox`, load it into `MusicScore`, and observe whether `scrollSmooth()` throws or scrolls to an incorrect position.

## Already tracked

- **[#41](https://github.com/wainwmr/spem-player/issues/41)** — Copyright symbol is illegible in mensural notation.
- **[#99](https://github.com/wainwmr/spem-player/issues/99)** — looks ugly when Bar wraps to next line.
