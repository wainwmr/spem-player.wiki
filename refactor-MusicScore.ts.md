# Refactor Report: MusicScore.ts

- **Generated:** 2026-05-02
- **Commit:** b01ef22
- **Target file hash:** 5a9ede6aa582ae6d04fec79d9fe4c392da21707e

## File Summary

`src/ts/MusicScore.ts` (261 lines) implements the `music-score` custom element: SVG sheet music display with bar highlighting, auto-scroll during playback, and click-to-seek.

**Architecture:**

- Extends `MusicElement` (`src/ts/MusicElement.ts`), inheriting attribute-change propagation and custom event dispatch.
- Loads SVG scores dynamically via `import()` with `?raw` suffix (Vite handles these as string imports).
- Parses bar positions from LilyPond-generated SVG by extracting `translate` attributes from `<g>` elements that contain numeric `<tspan>` text.
- Maintains two highlight rectangles: `highlightBar` (full bar width) and `highlightPosition` (thin position indicator during playback).

**Key data structures:**

- `bars: number[]` — x-coordinates of bar boundaries, including 0 at start and `svgWidth` at end. Parsed from SVG at load time.
- `svg: SVGGraphicsElement | null` — reference to the loaded SVG root.
- `svgWidth`, `svgHeight` — extracted from SVG `viewBox` attribute.

**Coverage:**

- 93.8% statements, 71.4% branches, 95.2% functions.
- Untested paths: `getBars()` error branches (missing parent/transform), `disconnectedCallback()`, `scoreClicked()` when `getScreenCTM()` returns null, rapid choir switching, malformed SVG handling.

**Test file:** `src/test/score.test.ts` (9 tests, all pass, ~15s due to SVG loading).

## Refactor Items

### 1. Global DOM query should be scoped

`#loadScore()` at line 113 queries the global document:

```typescript

this.svg = document.querySelector("music-score svg");

```

This should be `this.querySelector("svg")`. If multiple `music-score` elements exist, or if the element is inside a shadow root, the global query returns the wrong SVG or null. The current single-page app has only one score, so this is latent, but the code is incorrect.

**Recommended fix:** change to `this.querySelector("svg")`.

### 2. disconnectedCallback() does not remove click listener

`connectedCallback()` at line 45 adds a click listener:

```typescript

this.addEventListener("click", this.scoreClicked);

```

`disconnectedCallback()` at line 49-52 removes only the wheel listener:

```typescript

this.removeEventListener("wheel", this.#preventVerticalScroll);

```

The click listener leaks if the element is detached. In the current app the element is never removed, but the leak is real for future reuse.

**Recommended fix:** add `this.removeEventListener("click", this.scoreClicked);` in `disconnectedCallback()`.

### 3. connectedCallback() is async with no await

Line 25 declares `connectedCallback()` as `async`, but the method contains no `await` expressions. The `async` keyword is unnecessary and may mislead maintainers into thinking the method performs async setup.

**Recommended fix:** remove the `async` keyword.

### 4. getBars() uses hardcoded string slicing for transform parsing

`getBars()` at line 251 extracts the x-coordinate from a `transform` attribute:

```typescript

const commaPos = translate.indexOf(",")
const x = Number(translate.substring(10, commaPos))

```

This assumes the transform string always starts with exactly `translate(` (10 characters) and contains a comma. If LilyPond changes its SVG output format, or if a different edition uses `translate (x y)` with a space after the parenthesis, the parsing fails silently (producing NaN, which is then filtered out).

**Recommended fix:** use a regular expression to extract the x-coordinate, e.g. `/translate\s*\(\s*([\d.]+)/`.

## Investigation Items

### A. Rapid choir switching race condition

`setChoir()` (line 142) and `setScoreType()` (line 223) both call `await this.#loadScore()` without cancellation. Rapid consecutive calls (e.g., user pressing digit keys quickly) can interleave: the second load may overwrite `innerHTML` before the first load finishes its `getBars()` and `highlight()` calls, leaving `this.svg` pointing to a detached DOM node.

**What would confirm this:** Simulate rapid `setChoir()` calls in a test and inspect `this.svg.isConnected` after all promises settle. If false, the race is confirmed.

### B. Duplicate bar positions from multi-staff SVG

`getBars()` collects all `<tspan>` elements containing numbers. In a multi-staff score, the same bar number may appear on multiple staves at the same x position, producing duplicate entries in the `bars` array. Duplicate positions would cause zero-width highlight bars (`width = bars[i] - bars[i-1] = 0`).

**What would confirm this:** Log the `bars` array after loading and check for consecutive duplicate values. If duplicates exist, deduplicate with `.filter((v, i, a) => v !== a[i-1])`.

### C. Malformed or missing viewBox handling

`#loadScore()` at lines 120-123 parses the SVG `viewBox` attribute:

```typescript

var viewBoxString = this.svg.getAttribute('viewBox');
const viewBoxParts = viewBoxString?.split(" ") ?? [];
this.svgWidth = Number(viewBoxParts[2]);
this.svgHeight = Number(viewBoxParts[3]);

```

If the attribute is missing or malformed, `viewBoxParts` may have fewer than 4 elements, producing `NaN`. This propagates to `getBars()` (line 258: `bars.push(this.svgWidth)`) and `scrollSmooth()` (line 207: `isNaN(width) ? this.svgWidth : width`), causing undefined scroll behaviour.

**What would confirm this:** Create a minimal SVG without a `viewBox`, load it into `MusicScore`, and observe whether `scrollSmooth()` throws or scrolls to an incorrect position.

## Not Included

- Mechanical issues (var vs let, dead code, formatting) — Mark is handling via ESLint.
- Board tickets #91, #92, #96, #41 — tracked on the board.
