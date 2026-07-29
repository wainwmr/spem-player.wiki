- **Generated:** 2026-07-29 13:32 UTC
- **Updated:** 2026-07-29 13:32 UTC
- **Commit:** `c79fbc9`
- **Scope:** packages/pwa/src/ts/MusicScore.ts
- **Target file hash:** 03a48954771554d97b9564343a5212b097d60a3e58d7adf0b2d39331ec047128
- **Reviewers:** spawned: spem-code-reviewer, spem-type-design-analyzer, spem-silent-failure-hunter, spem-comment-analyzer, spem-performance, spem-domain

## Summary

- Defects: 3 (user-facing: 3, internal: 0)
- Tech Debt: 31
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: TBD
- Tech debt filed: TBD
- Audited: 2026-07-29 (post-#692 full hunt, CLAUDE — six reviewers spawned at the medium tier, 0 false all-clears; the #692 delta yielded a REPRODUCED user-facing defect family, filed as [#906](https://github.com/wainwmr/spem-player/issues/906); +8 tech-debt items 27-34, filed as [#907](https://github.com/wainwmr/spem-player/issues/907)/[#908](https://github.com/wainwmr/spem-player/issues/908)/[#909](https://github.com/wainwmr/spem-player/issues/909) per the bundling rule; items 25/26 annotated as describing the pending #753 branch)
- Prior audits: 2026-06-24 (byte-identical reviewers-only fast-path, TELE — 5/5 reviewers, 0 reachable defects; +9 RR-TD items 14-22; item 13 added 2026-06-23 from the score.test.ts hunt)
- BT-v2 reclassified: 2026-06-17
- bh3 perf-lens pass: 2026-06-19 (CLAUDE) — surfaced one Q5 biggie candidate (per-frame scroll reflow, item 12, pending a design call/trace); 0 new tickets
- performance-reviewer trial pass: 2026-07-04 (VERA) — 2 confirmed Q5 findings (items 23-24), filed together as [#753](https://github.com/wainwmr/spem-player/issues/753)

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
- **Coverage (2026-07-29):** Lines 91.0% (263/289). Uncovered ranges are the
  known defensive branches: the wheel/mousemove handler bodies jsdom cannot
  drive (181-191), the production `?raw` import paths (256-265), the
  load-failure exit (291-292), and the cluster/null guards (449-450, 499-509,
  579). The #692 cache behaviours are pinned by existing tests.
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

**Covered-but-unasserted cluster (pr-test reviewer, 2026-06-24).** The
load-bearing domain arithmetic runs in `score.test.ts` but is asserted only for
non-null/non-zero/changed-ness: (a) the shared `handleScoreLoaded` helper passes
falsy `expected*` (`c=0, p=null, b=0`) on every call, so its `if(expected*)`
payload checks never run — only `not.toBeNull()`, which is non-null by
construction (systemic; a wrong `choir`/`bar` in the emitted payload stays
green); (b) `getBars` dirty-input filters (empty/whitespace tspan, the tenor-clef
`>6` drop, the `substring(10)` parse) are never exercised against an input that
trips them (the fixture is too clean); (c) the `clusters.length !== 5` guard and
the staff-index→`y`/`height` mapping are unasserted; (d) `scrollSmooth` scroll
math (`scrollLeft`, position `x`, mask `x1`/`x2`) is unasserted. These belong to
`refactor-src-test-score.test.ts.md` (score.test.ts was separately hunted
2026-06-23); recorded here as a cross-reference. Held RR-TD per the #630
test-code steer; the systemic `handleScoreLoaded`/`getBars` gaps are the
candidates worth a Tests-ticket (the #676 family).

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

1. **user-facing** [#906](https://github.com/wainwmr/spem-player/issues/906) — **Layout-derived geometry is captured in one scrollbar/scale state and served in another; scroll targets and the clef overlay mis-place** (2026-07-29 hunt, CLAUDE; reproduced end-to-end in headed Chromium on Windows against the live dev server). Three sibling findings, one cause family, bundled into one ticket: (a) `scrollSmooth` (`:385-386`) serves the #692 `#scoreWidth` cache across `highlight()`'s overflow toggle (`:436`/`:442`); on space-taking-scrollbar platforms the ~15px gutter swings the height-driven SVG width by ~1,096px (4.5%), and no re-measure fires (the ResizeObserver watches the element, whose own box does not change) — a clicked bar after playback scrolled to x = -360.5px off-screen, and playback auto-scroll drifted the playhead past the frame edge by bar 130.5; a **#692 regression** (the pre-#692 live per-frame read tracked the toggle exactly). (b) The clef overlay's width is computed once per load (`:549`/`:555`) and never recomputed after a splitter drag changes the scale; the stale rect silently drops clicks over real score content (`:212-215`) and mis-places the cursor boundary (`:188-194`). (c) The overlay sizes from the `music-score` element while the score SVG sizes from the scroll area's content box (`style.scss:388-403`), so with the scrollbar present (the default paused state) the two render at different scales: staff lines measured 1.1-14.0px misaligned across 25 matched lines, exactly 0.0 while playing. Cold `defect-verifier`: defect on all three; harm-floor all-no; worth-it recorded (fix). The e2e suite is structurally blind to this class (headless overlay scrollbars, gutter 0): regression cover needs a headed classic-scrollbar browser or `scrollbar-gutter: stable`. Blocked by #753 and #856 (same-region in-flight branches).

**2026-07-29 hunt note (CLAUDE, post-#692 full pass).** Six reviewers spawned at the per-file medium tier; every finding cold-gated. Calibration observation for the #1318-family audit: the haiku-tier `defect-verifier` over-credited reachability twice, both times assuming app shapes this app does not have (SPA unmount/remount cycles; a zero-width panel); both verdicts were set aside by Andrew (2026-07-29 session, escalations E1/E2), and a third escalation (E3) re-typed a correct-result-but-slower finding from Bug to tech debt.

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

**Refuted 2026-07-04 (#753 fold attempt):** the base `MusicElement.connectedCallback`
is declared `async`, so TS2416 rejects a non-async override. The one-word removal
is not available; de-asyncing would have to start at the base class, a wider
change than a ride-along. Leave as-is.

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

### Reviewer pass (2026-06-24, byte-identical reviewers-only fast-path — TELE)

Source byte-identical to this report (hash `8063863e`); all 5 toolkit reviewers re-run (0 false all-clears). 0 reachable defects (confirms the 0-defects verdict). Items 1-13 re-verified real-and-tracked; the type-honesty cluster (item 13) re-confirmed by the type-design reviewer. Two reviewer "candidate bugs" failed verify-before-file: `scoreClicked` `if(result)` (item 20, unreachable) and a malformed-`viewBox` NaN (= item 10, LilyPond emits a valid viewBox). One reviewer premise refuted: `console.error`→`logError`/Sentry — the package has no logger convention (see False Positives). New RR-TD below.

### 14. `svg` field typed wider than its assignment (`SVGGraphicsElement` vs `SVGSVGElement`)

**Location:** field line 25; clone cast line 478.

`svg: SVGGraphicsElement | null` is assigned `this.scrollArea?.querySelector("svg")` (line 234, `SVGSVGElement | null`) and the clef-overlay clone is cast `as SVGSVGElement` (line 478). The widened type loses `SVGSVGElement` members and forces the cast; narrowing the field to `SVGSVGElement | null` removes it. The `| null` half is correctly guarded (160/236/316/385/473). Q6 simplify. (type-design reviewer.) **Judged 2026-07-22 by the cold smell-weigher, SUPERSEDING the verdict recorded above:** matched simplify, area weight app; Ticket: Tech Debt, filed as [#884](https://github.com/wainwmr/spem-player/issues/884).

### 15. SVG namespace literal repeated at 7 `createElementNS` sites

**Location:** lines 41, 45, 49, 53, 81, 88, 393.

The literal `"http://www.w3.org/2000/svg"` is hand-typed at 7 call sites; a module-level `const SVG_NS` (or a typed `createSvgEl<T>(tag)` helper) collapses all 7 (~12 lines) and removes the silent wrong-namespace-on-typo risk. Q6 simplify (countable: 7 → 1). Strongest simplify of this pass; trivial one-const change, rides along RR-only. (code-simplifier reviewer.) **Judged 2026-07-22 by the cold smell-weigher, SUPERSEDING the verdict recorded above:** matched simplify, maintainable, area weight app; Ticket: Tech Debt, filed as [#884](https://github.com/wainwmr/spem-player/issues/884).

### 16. `maskLine` x1/x2 compute the same expression twice per frame

**Location:** lines 344-345 (`scrollSmooth`, per-frame during playback).

`maskLine` x1 and x2 are both `String(xPos + indicatorWidth / 2)` — evaluated and stringified twice each animation frame. Hoist `const lineX = ...` and reuse. Q6 (per-frame, trivially small). (code-simplifier reviewer.)

### 17. `highlightPosition` / `highlightBar` setup blocks near-duplicate

**Location:** lines 69-76, 100-106.

Both rects set the same 6 attribute/style lines (x=0, width=0, height=0, fill, fillOpacity=0, strokeWidth), diverging only in id, the hPos-only y=0, and the hPos-only mask wiring. An `initHighlightRect(rect, id)` helper folds the shared lines. Marginal — the divergence makes it not a clean extraction; low priority. Q6 simplify. (code-simplifier reviewer.)

### 18. `scrollSmooth()` NaN-guard asymmetry

**Location:** lines 333, 341-345 vs the guard at 363.

The bar-width branch guards a NaN `this.bar` (`isNaN(width) ? this.svgWidth : width`, line 363), but the sibling writes in the same method — `scrollArea.scrollLeft = idealPos` (333) and `highlightPosition`/`maskRect`/`maskLine` x (341-345) — are not. **Latent:** a NaN bar reaches here only via a direct non-numeric `bar` attribute set; in normal use `MusicControls` sanitises (finite, clamped `[0,139]`). The line-363 half-guard is the tell the author already met NaN here; close the inconsistency (guard the bar once at entry). Q7 maintainability. (silent-failure reviewer; verified latent.)

### 19. `bars` field JSDoc bar-N↔`bars[N]` rule is imprecise

**Location:** field JSDoc line 36.

The trailing clause "numbered bar N's label sits at `bars[N]`" reads as a reusable indexing rule, but the code treats `bars[N]` as a bar **boundary**: `scrollSmooth` (324/326) and `scoreClicked` (174-179) span bar `intbar` as `[bars[intbar-1], bars[intbar])`, and the array-index↔musical-bar mapping is offset by the intro bar and LilyPond's label omissions. The earlier JSDoc clauses (bars[0]=0, bars[last]=svgWidth, interior=label x-coords, intro=[0,bars[1])) are accurate. Reword the trailing clause to the span convention rather than the off-by-one-prone "bar N at bars[N]". Q7 maintainability; borderline (the precise rule is subtle). (comment-analyzer reviewer.)

### 20. `scoreClicked()` uses truthiness on a `find` result that can be `0`

**Location:** lines 174-181.

`const result = this.bars.find((x) => x > cursorpt.x); if (result) { ... }` — `find` returns the value, and `bars[0] === 0` is falsy, so a `0` result silently drops the click. **Latent:** `result` is `0` only when `cursorpt.x < 0` (a click left of the score's own left edge, unreachable: a click on the element gives `cursorpt.x >= 0`, even on the null-CTM identity path). Use `if (result !== undefined)` to handle a 0-valued first bar cleanly. Q7 maintainability. (pr-test reviewer; verified unreachable.)

### 21. `PartType` number arm not bounded to the staff range

**Location:** cross-cutting — `PartType` (`common.ts`) vs lines 442-447.

`PartType = "all" | number` admits any integer; the staff-index invariant `partIndex ∈ 0..4` is enforced three times at runtime (`setPart` clamp; `clusters.length !== 5` at 435; `!cluster` at 444) and zero times in the type. Narrowing the number arm to `0|1|2|3|4` would make it compiler-checked, but `PartType` is shared subsystem-wide so the change ripples — low priority, RR-only. Q7 maintainability (design lens). (type-design reviewer.)

### 22. Architecture-Scores opacity value is stale (doc)

**Location:** `wiki/Architecture-Scores.md` lines 250-251 (source `tests-local/architecture-scores.md`).

The architecture page states the highlight opacity is "0.1" in both the playing/fractional and paused/integer branches; the code uses `fillOpacity = "0.05"` (lines 370, 376, 459) and has since [#96](https://github.com/wainwmr/spem-player/issues/96) (commit `85b89cb`, "reduce opacity to 0.05"). The page reads "Verified against 06-21" yet carries the pre-#96 value. **Architecture update needed:** correct "opacity 0.1" → "opacity 0.05" on both lines in the `tests-local/architecture-scores.md` source, then `update_wiki`. Documented here (not breadcrumbed) pending a `sub-update-architecture` pass. Q7 maintainability (doc). (own read, 2026-06-24.)

### 25. `#updateOverlayWidth` silently writes an invalid width on a malformed viewBox

**(Annotation 2026-07-29: describes the pending #753 BRANCH, not main.** `#updateOverlayWidth` does not exist on current `main`; this item was recorded from Vera finding 753-08 against the #753 branch's code and lands only when #753 merges. Read it as branch-scoped until then.)

**Location:** `#updateOverlayWidth()`, with `svgWidth` from the unvalidated
viewBox parse in `#loadScore()`.

A malformed or degenerate viewBox yields `svgWidth` NaN or 0; the scale
division then produces NaN/Infinity, `NaN < 10` is false so the 100px
fallback does not catch it, and the CSS engine silently discards the invalid
width, leaving the placeholder with no log. Same brittleness family as items
3, 4 and 10 (LilyPond output assumptions); reachability fails on normal use
(scores are build-time assets, LilyPond emits valid viewBoxes). Fix sketch if
ever ridden along: `Number.isFinite(overlayWidth)` guard plus a
`console.warn` naming the viewBox. (Vera 753-08, 2026-07-04.)

### 26. Read-after-write reflow inside `#refreshOverlayCache`

**(Annotation 2026-07-29: describes the pending #753 BRANCH, not main.** `#refreshOverlayCache` does not exist on current `main`; recorded from Vera finding 753-10 against the #753 branch. Branch-scoped until #753 merges.)

**Location:** `#refreshOverlayCache()` (called from the ResizeObserver
callback and the post-load rAF).

The overlay width write dirties layout and the immediately following
`getBoundingClientRect().right` forces one synchronous reflow per load and
per width-changing resize. Bounded (not per-frame) and dominated by the SVG
swap or drag layout it accompanies; a benchmark would be needed to believe it
perceptible, so RR-only under the #484 performance bar. Cheap shape if ever
revisited: read `left` before the write and set the cached edge to
`left + overlayWidth`, removing the second layout pass. (Vera 753-10,
2026-07-04.)

### Performance-reviewer trial pass (2026-07-04 — VERA)

Reference-set run of the Performance reviewer candidate (Item [#1060](https://github.com/wainwright1000/spem-tools/issues/1060) step 4; lens `tests-local/reviewers/performance.md`). Two confirmed Q5 findings, both verified against source and filed together as [#753](https://github.com/wainwmr/spem-player/issues/753) (tech debt, Area Score) — the same forced-reflow class as item 12's ticket, one cache-and-defer fix.

### 23. `#handleMouseMove` reads `clefOverlay.getBoundingClientRect()` per mousemove

**Location:** line 190 (handler registered at 144).

The read fetches a boundary that changes only on resize or score load. During playback `scrollSmooth()` dirties layout every frame (the `scrollLeft` write at 396; SVG attribute writes at 405-408 and 423-427), so each interleaved read forces a synchronous reflow of the score SVG at mouse-event rate (60-125/s) whenever the cursor moves over the score while playing. Fix: cache `overlayRect.right`, refreshed in the existing item-12 ResizeObserver (84-92) and on overlay creation. Q5 Performance (the item-12 class, benchmarked there at ~0.37 ms/frame forced reflow). **Filed:** [#753](https://github.com/wainwmr/spem-player/issues/753). (performance reviewer, verified by VERA.)

### 24. `#createClefOverlay` reads `svg.clientWidth` before the deferral rAF

**Location:** line 549 (called from `#loadScore` at 311).

`#loadScore` replaces the subtree via `innerHTML` (280, leaving layout dirty) and defers its layout reads into a rAF (334) precisely to avoid a synchronous reflow of the freshly inserted SVG (the [#92](https://github.com/wainwmr/spem-player/issues/92) comment at 320-324) — but `#createClefOverlay` runs before that rAF and its `clientWidth` read at 549 forces the full layout anyway, on every score load (choir change, KeyM score toggle). Nothing between 280 and 549 flushes layout (verified: querySelector/getAttribute/prepend/style writes only). Fix: compute the overlay width inside the existing rAF, or derive it from the cached `#scoreWidth`. Q5 Performance. **Filed:** [#753](https://github.com/wainwmr/spem-player/issues/753). (performance reviewer, verified by VERA.)

### 2026-07-29 hunt additions (CLAUDE — items 27-35)

### 27. The #391 generation guard's blind rAF tail (F1)

`#loadScore`'s post-load rAF (`:334-341`) never re-checks the load generation, so a superseded load's rAF still runs (a state write, `#measureScoreWidth`, sits inside since #692) and `music-score-ready` can double-fire, before the surviving load's scroll applies; `#loadSvg` fires `music-score-loaded` (`:250`/`:261`) before the staleness check. Consumers are tests-only today. Q7. **Filed:** bundled into [#907](https://github.com/wainwmr/spem-player/issues/907). (Three independent derivations: parent sweep, type-design, silent-failure.)

### 28. Disconnect tears down the cache's maintainer but not the cache (F3)

`disconnectedCallback` (`:147-159`) nulls the ResizeObserver but leaves `#frameWidth`/`#scoreWidth` populated, silently falsifying the comment-stated freshness invariant; the `??` live-read fallback never fires while the fields are non-null. Not broken in normal use (the element is never disconnected in production; a cold `defect` verdict resting on SPA unmount cycles was set aside by Andrew, E1, 2026-07-29). Q7. **Filed:** bundled into [#907](https://github.com/wainwmr/spem-player/issues/907). (spem-type-design-analyzer.)

### 29. The `w > 0` guards conflate measured-zero with unmeasured (F4)

`:163-168`/`:172-179` drop a genuine zero-width measurement, pinning the last non-zero widths. Unreachable in normal use (the splitter clamps height, not width; minimum window widths keep the panel above zero; a cold `defect` verdict on a zero-width trigger was set aside by Andrew, E2, 2026-07-29). RR-only; a discriminated cache state would express it if the cache is ever revisited. (spem-type-design-analyzer.)

### 30. `scrollSmooth` advertises a numeric return only its degenerate path produces (F5)

`:373-376` `return 0` on the svg-null exit vs implicit undefined on the normal path infers `0 | undefined`; no caller uses it. One-word fix (`return;`). Below the triage bar; RR-only ride-along. (spem-type-design-analyzer.)

### 31. Comment-accuracy cluster: nine sites diverge from behaviour (F6)

The actionable four: `:246-247` cites a "documented" null fall-through sentinel no document records; `:234-235` vs `:20-21` contradict on tree-shaking (and `:237` reads `import.meta.env?.MODE` with optional chaining, which Vite's exact-token replacement does not match — the guard still gates correctly, the bundle-content claim is what is wrong); `:170-171` claims a cache retention `:288` makes unreachable; `:320-324`/`:335-337` call rAF reads "clean post-paint layout" though rAF runs before layout/paint. Five low-severity strays (`:284-287`, `:381-383`, `:436`, `:137`, `:483`), two typos (`:357`, `:574`); companion wording in `common.ts:35-37`. Q7 (the CONTRIBUTING named-comments case). **Filed:** bundled into [#907](https://github.com/wainwmr/spem-player/issues/907). (spem-comment-analyzer; positives: the #692 field block, the two-events block, the #391 guard comment, and the LilyPond structure block all verified accurate.)

### 32. Overlay connect/disconnect do not mirror (F11)

`disconnectedCallback` removes the clef overlay (`:155-158`) but `connectedCallback` cannot recreate it (only `#loadScore` `:311` creates), so a disconnect/reconnect round-trip leaves the overlay absent until the next score load. Production never reconnects (static markup); the risk is a future dynamic attach/detach. Q7. **Filed:** bundled into [#907](https://github.com/wainwmr/spem-player/issues/907). (spem-domain; distinct from item 1, which is the listener asymmetry.)

### 33. Clef overlay deep-clones the whole 14,304-element score for an ~100px strip (F8)

`cloneNode(true)` at `:541`; over 99% of the cloned elements are permanently clipped yet re-laid on every load and resize pass. Evidence split held honestly: the drag-frame share measured only ~0.3 ms of ~21 ms (#856 probe), so the win is the per-load pass, steady-state DOM, and resize passes. Q5. **Filed:** [#908](https://github.com/wainwmr/spem-player/issues/908). (spem-performance.)

### 34. `?score=early` first visits fetch and discard a full score chunk (F9)

`#loadScore` issues the import (`:271`) before the stale check (`:275`) can act, and startup sets choir (loading modern) then toggles to early (`index.ts:206`, `:209-211`; `url.ts:45-46`): ~1.0 MB fetched and evaluated then discarded on the first-visit critical path. Re-typed from a cold `defect` verdict to tech debt by Andrew (E3, 2026-07-29): the result is correct, only later. Q5; ~2-line coalesce fix. **Filed:** [#909](https://github.com/wainwmr/spem-player/issues/909). (spem-performance; chain verified end-to-end cold.)

### 35. (design) Layout reads inside mouse handlers is an unnamed cross-cutting class (F2)

The recurring forced-reflow class (this file's items 12/23/24; `MusicCanvas.ts:750`/`:823`) is fixed per-instance but stated nowhere as a rule, so new handlers reintroduce it. Q7, doc-only. **Executed this hunt:** the rule is now stated in Architecture-Scores (see § Panel-resize layout cost neighbourhood); no code change. (Parent design lens.)

## Investigations

None identified.

## False Positives

### `console.error` should be a project `logError`/Sentry sink (refuted 2026-06-24)

The silent-failure reviewer recommended routing `#loadSvg`/`#loadScore`/`#updatePartHighlight` `console.error`/`console.warn` (lines 215, 237, 436) through a project `logError`/`logForDebugging` with error IDs to Sentry. **Refuted:** the package has no such logger — a grep finds no logger/Sentry module and only 3 `console.error`/`warn` in the whole package (all in this file). `console.error` **is** the codebase convention; the recommendation imports a convention that does not exist. False positive (verify-reviewer-premises).

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#92](https://github.com/wainwmr/spem-player/issues/92) — (closed — completed) Forced
  reflow on initial load. Fixed in PR [#354](https://github.com/wainwmr/spem-player/pull/354).
- [#112](https://github.com/wainwmr/spem-player/issues/112) — (closed — completed) Highlight
  indicator width is hard-coded to 7px in `MusicScore.ts`. Fixed in PR [#335](https://github.com/wainwmr/spem-player/pull/335).
- [#298](https://github.com/wainwmr/spem-player/issues/298) — (closed — completed) Centre
  playhead on current note. Fixed in PR [#342](https://github.com/wainwmr/spem-player/pull/342).
- [#307](https://github.com/wainwmr/spem-player/issues/307) — (closed — completed)
  `score.test.ts` all-bars test times out under full Vitest suite load. *(closed — completed)*
- [#320](https://github.com/wainwmr/spem-player/issues/320) — (closed — completed) Clicking
  intro bar selects bar 1 instead of bar 0. *(closed — completed)*
- [#391](https://github.com/wainwmr/spem-player/issues/391) — (closed — completed) Cancel stale
  score loads on rapid choir switching. *(closed — completed)*
- [#575](https://github.com/wainwmr/spem-player/issues/575) — (closed — not_planned) MusicScore
  load-error surfacing: unobserved async rejections and console.error-only sink.
  *(closed — not_planned) Closed as tech debt under #483 / Epic #481; captured
  in refactor item 11 above.*
- [#237](https://github.com/wainwmr/spem-player/issues/237) — (closed — not_planned) Score
  displays ALC choir labels when CotE recording is selected. *(closed —
  superseded) Real bug, but the patch (#577) was declined and the proposed root
  fix #573 (generate CotE SVGs) was closed not planned — it duplicates ~13MB of
  label-less SVGs and cannot show CotE labels. Accepted limitation; see refactor
  item 11. Closed under #483 / Epic #481.*
