- **Generated:** 2026-06-12 17:12 UTC
- **Updated:** 2026-06-23
- **Commit:** `779e912`
- **Scope:** packages/pwa/src/ts/MusicScore.ts
- **Target file hash:** 8063863e64db594ad63e0ed68883b289fc306afd1900ad7f11994ec18fd5a6e4

## Summary

- Defects: 0
- Tech Debt: 13
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-19 (item 13 added 2026-06-23 from the score.test.ts hunt)
- BT-v2 reclassified: 2026-06-17
- bh3 perf-lens pass: 2026-06-19 (CLAUDE) — surfaced one Q5 biggie candidate (per-frame scroll reflow, item 12, pending a design call/trace); 0 new tickets

## File-level summary

`packages/pwa/src/ts/MusicScore.ts` (531 lines) implements the `music-score` custom element:
SVG sheet music display, bar detection, per-part highlighting, auto-scroll during
playback, and click-to-seek.

**Architecture:**

- Extends `MusicElement` (`packages/pwa/src/ts/MusicElement.ts`), inheriting attribute-change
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
  `#hPosMask` to avoid duplicate ids in the DOM.
- Clusters `<line>` elements by parent-transform Y to identify the 5 staff rows,
  used by `#updatePartHighlight()`.
- Creates a `score-clef-overlay` div containing a cloned SVG (highlights
  stripped) to keep clef symbols visible during horizontal scroll.
- Guards against stale loads on rapid choir switching via `#loadGeneration`
  (PR [#391](https://github.com/wainwmr/spem-player/pull/391)).
- Provides a test-only SVG loader seam (`static testSvgLoader` and
  `globalThis.__SPEM_TEST_SVG_LOADER`) gated behind
  `import.meta.env.MODE === "test"`.

**Key data structures:**

- `bars: number[]` — x-coordinates of bar boundaries, including 0 at start and
  `svgWidth` at end. Parsed from SVG at load time. `bars[1]` is load-bearing
  for intro-bar click semantics in `scoreClicked`.
- `svg: SVGGraphicsElement | null` — reference to the loaded SVG root.
- `svgWidth`, `svgHeight` — extracted from SVG `viewBox` attribute.

**Consumption path:** Registered as `<music-score>` in `packages/pwa/index.html`. Managed by
`packages/pwa/index.ts`, which sets attributes (`choir`, `part`, `bar`, `playing`,
`score-type`) and listens for `music-score-loaded` and `music-score-click`
events. Tested by `packages/pwa/src/test/score.test.ts`.

## Code character

Low-to-moderate error proneness. The dominant risk categories are:

- **SVG parsing fragility:** `getBars()` relies on hardcoded string slicing
  and numeric content detection. Format changes in LilyPond output or unexpected
  `<tspan>` content break bar detection silently.
- **DOM lifecycle gaps:** `disconnectedCallback()` removes `wheel` and
  `mousemove` listeners but not the `click` listener. `connectedCallback()` is
  marked `async` despite containing no `await` expressions.
- **Defensive gaps:** `viewBox` parsing, `setScoreType()` fallback, and
  `scoreClicked()` null-CTM path are unguarded or silent.
- **Part highlighting clustering:** `#updatePartHighlight()` infers staff rows
  by clustering `<line>` elements. This is fragile to SVG structural changes and
  silently disables the highlight if exactly 5 clusters are not found. It also
  fails to clear the dimming style on cluster mismatch, leaving stale CSS.

Emotional indicators: no `console.log` except error paths, no commented-out code,
no dead code. One detailed comment block explaining the SVG parsing strategy
(lines 499--508).

## Markers and attack vectors

- **Mapped markers:** None in this file.
- **Unmapped markers:** None.
- **Defensive inconsistency:** `disconnectedCallback()` removes `wheel` and
  `mousemove` listeners but not the `click` listener (`scoreClicked`). Attack
  vector: connect, disconnect, reconnect, then dispatch a click event and verify
  `scoreClicked` fires twice.
- **Empty tspan:** `getBars()` uses `!isNaN(Number(tspan.innerHTML))` to filter
  numeric tspans. `Number("")` evaluates to `0`, which passes the filter. An
  empty tspan inside a transformed `<g>` is treated as bar 0. Attack vector:
  inject an empty tspan with a large x-transform into the SVG and observe an
  extra false bar boundary.
- **Transform string fragility:** `getBars()` assumes `"translate("` is exactly
  10 characters with no spaces (line 521). Attack vector: modify the SVG to use
  `translate (123.45, ...)` and observe that the bar is silently dropped.
- **viewBox parsing:** `#loadScore()` uses `viewBoxString?.split(" ")` which
  fails on double spaces (e.g. `"0  0  100  200"`).
- **Dimming style leak:** `#updatePartHighlight()` does not clear
  `dimStyle.textContent` when `clusters.length !== 5` or when `!this.svg`.
  Attack vector: select a part on a valid SVG, then load a malformed SVG and
  verify the dimming CSS persists.

## Test coverage

- **File:** `packages/pwa/src/test/score.test.ts`
- **Status:** 25 tests pass (individual run). All-bars test passes under full
  Vitest suite load (ticket #307 closed).
- **Coverage (2026-06-12):** Statements 88.12%, Branches 66.03%, Functions
  89.28%, Lines 90.29%.
- **Uncovered lines:** 385-388 (`!this.svg` early exit), 435-438
  (`clusters.length !== 5` early exit), 445-446 (`!cluster` guard), 516
  (null `parentElement` guard in `getBars`).

**Must test:**

- `disconnectedCallback()` fully cleans up all three listeners (click, wheel,
  mousemove).
- `getBars()` with SVGs containing empty or whitespace-only `<tspan>` elements.
- `#updatePartHighlight()` when `clusters.length !== 5` — verifies graceful
  fallback without throwing and that dimming style is cleared.

**Should test:**

- Rapid consecutive `setChoir()` calls to verify the `#loadGeneration` guard
  rejects stale loads.
- `scoreClicked()` when `getScreenCTM()` returns null.
- `setScoreType()` with malformed `viewBox` attribute.
- `setScoreType()` with an invalid score type.

**Skip:**

- `#loadSvg()` error path for missing SVG files — covered by #575.
- Malformed `viewBox` handling in production — LilyPond generates valid
  viewBox strings; this is a defensive gap only.

## Call frequency

- `connectedCallback()` — once per element instantiation.
- `attributeChangedCallback()` — on every attribute change (choir, part, bar,
  playing, score-type).
- `setChoir()` — triggered by user selection or URL params via `packages/pwa/index.ts`.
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

1. `viewBoxString?.split(" ")` does not handle double spaces or tabs.
2. `translate.substring(10, commaPos)` assumes a fixed 10-character prefix.
3. `Number(tspan.innerHTML)` passes for empty/whitespace strings.
4. `setScoreType()` silently falls back to the default score type.
5. `scoreClicked()` does not guard against null `getScreenCTM()`.
6. `disconnectedCallback()` omits the `click` listener.
7. `connectedCallback()` is `async` with no `await`.
8. `strokeWidth="5px"` assignments on highlight rectangles have no visual effect.

## Defects

None identified.

## Tech Debt

**BT-v2 reclassification 2026-06-17.** All 11 findings re-judged against the
corrected bar and current source; all 11 stay RR-only Tech Debt, none moved.
`MusicScore.ts` is a **user-facing** UI component, so a real-and-broken finding
here would be a **Bug**, not Tooling — but none is broken in normal use. Every
defensive gap (items 3, 4, 5, 6, 9, 10, 11) needs input the application never
generates (malformed LilyPond SVG, a double-spaced `viewBox`, a hand-edited
score-type, an empty `<tspan>`) or an unreachable state (a click on an unrendered
element with a null CTM); LilyPond's own output and the app's own state
transitions are the only real inputs. Items 2, 7, 8 are trivial dead-code
removals (Q6 simplify); each qualifying improvement is a one-line change that
rides along RR-only under the worth-the-cost rule (#484) — none earns a standalone
ticket. **Surfaced for the coherent-unit gate:** items 3, 4, 10 share one root
(brittle assumptions about LilyPond SVG text format — `getBars` transform slicing,
the `<tspan>` numeric filter, the `viewBox` split) and could be one
"harden MusicScore SVG parsing" tech-debt unit; my verdict is RR-only ride-along
(the format is stable, the harm unreachable), not a standalone ticket.

### 1. `disconnectedCallback()` does not remove click listener

**Location:** `connectedCallback()` line 115, `disconnectedCallback()` lines
122--130.

`connectedCallback()` adds a `click` listener via `this.addEventListener("click",
this.scoreClicked)`. `disconnectedCallback()` removes `wheel` and `mousemove`
but omits `click`. If the element is disconnected and reconnected, `scoreClicked`
fires twice per click.

**Recommended fix:** add `this.removeEventListener("click", this.scoreClicked);`
in `disconnectedCallback()`.

**Probe confirmation (2026-06-12):** `probe-score-click-leak.cjs` demonstrates
that reconnecting causes the click handler to fire multiple times.

**BT-v2 2026-06-17:** RR-only, and the "fires twice" claim does not hold against
current source. `connectedCallback` adds the click listener as
`this.addEventListener("click", this.scoreClicked)` — `this.scoreClicked` is a
**stable prototype reference** (not a per-instance bound/arrow field like
`#preventVerticalScroll`/`#handleMouseMove`), so a re-add on reconnect is deduped
by the DOM (`addEventListener` ignores an identical type+callback+capture triple).
The real residual is only the asymmetry — disconnect cleans up wheel/mousemove but
not click — which is cosmetic, since the element is GC'd with its own-method
listener and the app does not reconnect `<music-score>` in normal use. Q7
maintainability (symmetric cleanup), one-line, no ticket. The `probe-score-click-leak.cjs`
result warrants a re-check — it likely registered a fresh closure rather than the
stable method reference the source uses.

### 2. `connectedCallback()` is async with no await

**Location:** Line 66.

The method contains no `await` expressions. The `async` keyword is misleading
and returns a Promise the browser ignores.

**Recommended fix:** remove the `async` keyword from `connectedCallback()`.

### 3. `getBars()` uses hardcoded string slicing for transform parsing

**Location:** Lines 519--521.

```typescript
const commaPos = translate.indexOf(",");
const x = Number(translate.substring(10, commaPos));
```

Index 10 assumes `"translate("` prefix exactly (10 characters). If LilyPond
changes its SVG output format, parsing fails silently (producing NaN, filtered
out by the `bar > 6` guard).

**Recommended fix:** use a regular expression:
`/translate\s*\(\s*([\d.]+)/`.

**Probe confirmation (2026-06-12):** `probe-score-transform-fragility.cjs`
confirms that a space after `translate` produces `NaN` with the current code.

### 4. `getBars()` treats empty and whitespace-only tspans as valid bar numbers

**Location:** Line 511--512.

```typescript
.filter((tspan) => !isNaN(Number(tspan.innerHTML)))
```

`Number("")` evaluates to `0`, and `Number("  ")` also evaluates to `0`, both
of which pass the filter. Empty or whitespace-only `<tspan>` elements inside
transformed groups produce false bar boundaries at x=0, which are then
suppressed by the `bar > 6` filter. The fix is defensive, not a current
failure.

**Recommended fix:** add a length check:
`!isNaN(Number(tspan.innerHTML)) && tspan.innerHTML.trim().length > 0`.

### 5. `scoreClicked()` does not guard against null `getScreenCTM()`

**Location:** Lines 171--172.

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

**Location:** Lines 385--388, 435--438.

When `clusters.length !== 5` or `!this.svg`, the method sets
`highlightPart.style.fillOpacity = "0"` and returns, but it does not clear
`dimStyle.textContent`. If the user had previously selected a part, the old
dimming CSS persists on the new SVG.

**Recommended fix:** set `dimStyle.textContent = ""` before every early return
where a part was previously selected.

### 7. Constructor is empty

**Location:** Lines 62--64.

The constructor calls `super()` and does nothing else. It can be removed; the
compiler will insert the `super()` call automatically.

### 8. `strokeWidth="5px"` on highlight elements is a no-op

**Location:** Lines 76, 106.

`highlightPosition` and `highlightBar` are `<rect>` elements styled with
`fillOpacity`, not stroke. The `strokeWidth` property has no visual effect.

**Recommended fix:** remove both `strokeWidth` assignments.

### 9. `setScoreType()` silently falls back to default on invalid input

**Location:** Lines 464--469.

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
invalid value without reloading. Consider firing an event so `packages/pwa/index.ts` can
surface the error to the user.

### 10. `viewBox` parsing fails on double spaces and tabs

**Location:** Lines 241--243.

```typescript
var viewBoxString = this.svg.getAttribute("viewBox");
const viewBoxParts = viewBoxString?.split(" ") ?? [];
this.svgWidth = Number(viewBoxParts[2]);
this.svgHeight = Number(viewBoxParts[3]);
```

A `viewBox` with double spaces (e.g. `"0  0 100 200"`) or tabs produces empty
strings in `viewBoxParts`; `Number("")` is `0`, so `svgWidth` and `svgHeight`
become `0`. This propagates to `getBars()`, `scrollSmooth()`, and
`#createClefOverlay()`. LilyPond currently emits single-space viewBox strings,
so this is a defensive gap.

**Recommended fix:** extract a `parseViewBox()` helper that uses
`viewBoxString.trim().split(/\s+/)` and validates four numeric parts.

**Probe confirmation (2026-06-12):** `probe-score-viewbox-doublespace.cjs`
confirms the current `split(" ")` approach returns width `0` for double-spaced
input.

### 11. `#loadSvg()` error path is not user-reachable

**Location:** Lines 207--217.

`#loadSvg()` wraps the dynamic SVG import in `try/catch` and returns `null` on
failure, leaving `#loadScore()` to log `console.error` and return without
updating the DOM. Under the tightened bug definition this is a defensive gap,
not a bug, because no failure is realistically reachable by a user:

- The import path is
  `../scores/Hugh Keyte/${this.scoreType}/Choir ${choirName}.svg?raw`. Vite
  bundles every matching file at build time, so a 404 or missing module cannot
  occur in production.
- `setScoreType()` clamps an invalid `scoreType` to `config.scores[0]`
  (`modern`) before calling `#loadScore()`.
- `MusicScore` does not include `recording` in `observedAttributes`, so
  `this.recording` remains the default `0` (ALC). `setChoir()` clamps
  `this.choir` via `toNum()`. Therefore
  `config.choirs[this.recording][this.choir]` always resolves to an existing
  ALC choir name (`I A` ... `IV B`).
- Malformed SVG, network failure, or a missing generated score require a
  developer/build error or hand-edited source, which are excluded by the bug
  definition.

**What the user sees on failure:** because no failure is reachable, there is
no user-visible wrong result today. If the `try/catch` were ever triggered
(e.g., by a corrupted build), the score element would stay in its previous
state or remain empty, with only a `console.error` message.

**Verdict:** refactor, not bug; declined as standalone work. Both #575 (defensive
error surfacing) and #573 (generate CotE-named SVGs) are closed not planned
under #483 / Epic #481. If CotE-distinct score display is ever revived
(reopening #237), remap the CotE choir index to the identical ALC filename at
load rather than duplicating the SVGs (the CotE and ALC scores are
byte-identical, and the SVGs carry no choir label).

**Recommended fix:** either delete the unreachable `try/catch` and
`console.error` paths, or keep them but surface a user-visible error state so
the defensive code has a purpose.

### Performance (2026-06-19 perf-lens pass — biggie candidate, pending a design call/trace)

#### 12. `scrollSmooth()` forces a layout reflow every frame during playback

`setBar()` calls `highlight()` then `scrollSmooth()` on every fractional-bar
update — every frame during playback, because the `bar` attribute carries the
fractional position (so the playhead scrolls smoothly) and `MusicElement`'s
same-value drop (`MusicElement.ts:36`) therefore does not apply. `scrollSmooth()`
reads `this.offsetWidth` (line 322) and `this.svg.getBoundingClientRect().width`
(line 323) on every call, *after* the prior frame's `scrollLeft` / `setAttribute`
writes (and this frame's `highlight()`) have dirtied layout — a read-after-write
layout thrash: ~1-2 forced reflows of the large score SVG per frame at 60 fps
during playback.

Both widths are effectively constant during playback (the score SVG width is
fixed; the frame width changes only on viewport resize). Caching them — compute
on load and on resize (a `ResizeObserver`), not per scroll — removes the
per-frame forced reflow. **Q5 Performance** (playback-scroll jank + main-thread
cost in an active per-frame hot path; the active-playback sibling of the #649
idle-redraw win). #92 (fixed in #354) addressed the *load-time* reflow, not this
per-frame playback path.

Not filed: the reflow *cost* is inferred from the read-after-write pattern, not
measured — verify with a DevTools Performance trace during playback first; the
fix (cache + resize-invalidate) is moderate. Surfaced as a biggie candidate
2026-06-19 (CLAUDE).

**Filed 2026-06-22 as [#692](https://github.com/wainwmr/spem-player/issues/692)** (tech debt, Area Score). The under-filed-#484 sweep first parked this as governance-pending; a confirming benchmark (~0.37 ms/frame forced reflow, ~22 ms/s at 60 fps on the real score SVG) settled the cost, and it was filed and specified.

### Type design (2026-06-23, surfaced by the score.test.ts hunt — type-design reviewer)

#### 13. Type-honesty cluster: `scoreType` bare string, dead/wrong `Config` type, `maskRect!` definite-assignment

Three type-design points (none broken; runtime guards hold):

- **`scoreType: string` should be `ScoreType`.** `MusicScore.ts:29`/`:464` type the field and `setScoreType(s)` as bare `string`, yet `common.ts` already defines `ScoreType = "early" | "modern"` (used by `State.period`). The runtime guard in `setScoreType` (item 9) holds, but the field admits any string at the type level and feeds an import path (`:210`). Fix: type the field `ScoreType`, type `config.scores` as `readonly ScoreType[]`, and add a `toScoreType` narrowing helper in `common.ts` mirroring `toRecordingIndex` (the single home for the one needed cast).

- **The `Config` type in `common.ts` is dead and wrong (the genuinely-new catch).** `common.ts` declares `Config = { choirs: number; parts: string[]; ... }`, but `config.ts` exports an object literal with **no `: Config` annotation** whose `choirs` is `string[][]` and which carries fields `Config` never mentions (`recording`, `barno`, `bartime`, `choirHues`, …). So `Config` never constrains `config`, and `MusicScore.ts:208`'s `config.choirs[this.recording][this.choir]` double-index is valid only against the *true* (inferred) shape — a future "fix" making `config` satisfy the declared `Config` (`choirs: number`) would break it. Fix: either delete `Config` (grep consumers first) or make it accurate and annotate `const config: Config` so config edits are type-checked.

- **`maskRect!`/`maskLine!` definite-assignment.** `MusicScore.ts:56-57` use `!` because they are assigned in `connectedCallback` (`:80`/`:87`), asserting a lifecycle invariant the compiler can't see. They need no DOM/connection (plain `createElementNS`), so initialise them at declaration like their sibling highlight elements and drop the `!` — converts a hand-asserted invariant into a compiler-checked one at zero cost.

**Tech Debt (RR-only).** Real, not broken. Q7-qualifying (maintainability: a wrong unused type misleads; bare `string` admits an invalid score-type at the type level). Encapsulation 5/10, invariant-expression 4/10, enforcement 7/10. Surfaced by the score.test.ts bug-hunt (type-design reviewer), 2026-06-23.

(Also confirmed 2026-06-23, silent-failure lens: the `recording` attribute is set in production but omitted from `observedAttributes`, so `config.choirs[this.recording]` is dead-by-construction at index 0 — latent, harmless today, **already tracked** via [#237](https://github.com/wainwmr/spem-player/issues/237) and Architecture-Controls. Not re-filed.)

## Investigations

None identified.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- **[#92](https://github.com/wainwmr/spem-player/issues/92)** — Forced
  reflow on initial load. Fixed in PR [#354](https://github.com/wainwmr/spem-player/pull/354).
- **[#112](https://github.com/wainwmr/spem-player/issues/112)** — Highlight
  indicator width is hard-coded to 7px in `MusicScore.ts`. Fixed in PR [#335](https://github.com/wainwmr/spem-player/pull/335).
- **[#298](https://github.com/wainwmr/spem-player/issues/298)** — Centre
  playhead on current note. Fixed in PR [#342](https://github.com/wainwmr/spem-player/pull/342).
- **[#307](https://github.com/wainwmr/spem-player/issues/307)** —
  `score.test.ts` all-bars test times out under full Vitest suite load. *(closed — completed)*
- **[#320](https://github.com/wainwmr/spem-player/issues/320)** — Clicking
  intro bar selects bar 1 instead of bar 0. *(closed — completed)*
- **[#391](https://github.com/wainwmr/spem-player/issues/391)** — Cancel stale
  score loads on rapid choir switching. *(closed — completed)*
- **[#575](https://github.com/wainwmr/spem-player/issues/575)** — MusicScore
  load-error surfacing: unobserved async rejections and console.error-only sink.
  *(closed — not_planned) Closed as tech debt under #483 / Epic #481; captured
  in refactor item 11 above.*
- **[#237](https://github.com/wainwmr/spem-player/issues/237)** — Score
  displays ALC choir labels when CotE recording is selected. *(closed —
  superseded) Real bug, but the patch (#577) was declined and the proposed root
  fix #573 (generate CotE SVGs) was closed not planned — it duplicates ~13MB of
  label-less SVGs and cannot show CotE labels. Accepted limitation; see refactor
  item 11. Closed under #483 / Epic #481.*
