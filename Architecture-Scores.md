# Architecture — Scores and SVG Rendering

- **Area(s):** Lily, Score
- **Related files:** `packages/scores/src/**/*.ly`, `packages/scores/build/buildScores.mjs`, `packages/scores/build/postprocessSvg.mjs`, `MusicScore.ts`, `MusicElement.ts`, `packages/pwa/index.ts`, `packages/pwa/src/scores/Hugh Keyte/**/*.svg`
- **Verified against:** origin/main@7ab6e4637d5b83ff84ad064cb7f7be041a5f730d (2026-07-24)

This page documents how the Spem Player generates, loads, and renders musical scores — the LilyPond-to-SVG build, the SVG file structure, and `MusicScore.ts` rendering. It is the canonical reference for any ticket touching `MusicScore.ts`, the SVG scores, or the score-generation pipeline.

For the LilyPond **note-data parse** (build-time precompute in `@spem/scores`: `lily.ts`, the Ohm grammar, `lilyData.json`), see [Architecture-Lily](Architecture-Lily). For state management, event flow, keyboard input, and URL parameter handling, see [Architecture-Controls](Architecture-Controls).

## Build Pipeline

### Source to SVG

The scores start as LilyPond source files in `packages/scores/src/Hugh Keyte/` (active) and `packages/scores/src/OUP/` (present but unused by the UI). The active build script is:

- `packages/scores/build/buildScores.mjs` — invoked via `npm run build:scores`; loops over all `.ly` files matching the selected notation, runs `lilypond --svg` via `execFileSync` (no shell), then post-processes each SVG with `packages/scores/build/postprocessSvg.mjs`.

SVGs are written to `packages/pwa/src/scores/Hugh Keyte/{early,modern}/`.

`npm run build:scores` now builds **both** notations by default (`--notation` defaults to all). A single run regenerates all 16 active Hugh Keyte SVGs (8 modern + 8 early). Use `--notation modern` or `--notation early` to build only one variant, or `--choir "I A"` to target a single choir.

**Post-processing pipeline** (`packages/scores/build/postprocessSvg.mjs`):

1. Parse point-and-click anchor `href`s to determine voice part; add `data-part="N"` to child elements.
2. Unwrap anchors (move children to parent, remove `<a>` element).
3. Strip `height` and `width` from the root `<svg>` element.
4. Deduplicate repeated `<path>` shapes: collect into a `<defs>` block, replace occurrences with `<use href="#id">` preserving `transform`. Paths with non-transform attribute collisions are skipped (defensive). Uses plain `href` (SVG 2.0), not `xlink:href`.

**Deduplication result (PR #284):** ~28% file size reduction across all 16 Hugh Keyte SVGs. `<defs>/<use>` references are resolved correctly by the browser when the SVG is injected as `innerHTML`.

### LilyPond note-data precompute (#693)

Alongside the SVG build, the scores package precomputes the LilyPond **note-data parse** at build time ([#693](https://github.com/wainwmr/spem-player/issues/693), PR [#804](https://github.com/wainwmr/spem-player/pull/804), merge commit `7ad3a8b`). `pnpm build:lilydata` runs `packages/scores/build/buildLilyData.ts` via `tsx`: it parses `spem.ly` with the Ohm grammar (`packages/scores/src/lily/lily.ts`) and writes the plain-JSON result to the committed `packages/scores/src/lily/lilyData.json`. The pwa runtime loads that file once at module init (`packages/pwa/src/ts/lilyData.ts`, via the `@scores` alias) instead of parsing on every cold page load, so ohm-js and the grammar are no longer in the pwa bundle. `packages/scores/src/lily/structure.ts` holds the choir and part names, imported by the pwa `config.ts` as the single source of truth. This step needs no LilyPond binary; rerun it whenever `spem.ly` or the parser changes and commit the result (`lily-precompute.test.ts` fails on stale data). Full detail: [Architecture-Lily](Architecture-Lily).

### Key LilyPond settings

Layout is split per notation: `packages/scores/src/Hugh Keyte/modern/layout.ly` and `packages/scores/src/Hugh Keyte/early/layout.ly` (the OUP edition has its own pair, present-but-unused). Shared settings:

- `page-breaking = #ly:one-line-breaking` — forces the entire score onto one long horizontal line
- `top-margin = 0`, `bottom-margin = 0`, `left-margin = 0`, `right-margin = 0` — no margins
- `\override SpacingSpanner.base-shortest-duration = #(ly:make-moment 1/16)` — note density

Notation-specific differences:

- **modern** — `paper-height = 111\mm`; staff-staff spacing `basic-distance`/`minimum-distance = #15`; `\pointAndClickOn`; modern clefs (treble / treble_8 / bass) with `Completion_heads_engraver`.
- **early** — `paper-height = 85\mm` with `#(set-global-staff-size 16)`; staff spacing `#13`; mensural clefs, `NoteHead.style = #'petrucci`, `Rest.style`/`Flag.style = #'mensural`, `\autoBeamOff`, hidden bar lines, larger accidental/note fonts; `\time 4/2` set in the `\Score` context here rather than inline.

The `one-line-breaking` setting is why each SVG is a single long strip (4,500+ units wide) rather than a paginated score.

### Completion_heads_engraver

`layout.ly` removes `Note_heads_engraver` and replaces it with `Completion_heads_engraver`:

```lilypond
\context {
  \Voice
  \remove Note_heads_engraver
  \consists Completion_heads_engraver
}
```

This changes how note heads are rendered in the SVG. Instead of `<path>` or `<polygon>` elements shaped like traditional note heads, the output uses `<rect>` elements. This is visible in the SVG DOM: note heads are flat rectangles, not rounded glyphs.

**Implication:** Any feature that selects or styles note heads must target `<rect>` elements, not `<path>` or `<polygon>`.

### SVG generation command

From `packages/scores/build/buildScores.mjs`:

```javascript
execFileSync(bin, [...prefix, "--svg", "-o", `${outDir}/`, ly])
// bin/prefix come from LILYPOND_CMD ([binary, ...prefixArgs], default ["lilypond"]); no shell.
```

No custom SVG options are passed. LilyPond uses its default SVG backend, which produces the flat, identifier-free output described below.

### Build context

The LilyPond-to-SVG generation above runs as the **LilyPond stage** of the project's two-stage build, and the 16 SVGs under `packages/pwa/src/scores/` are committed to git (reversing #318, which had made them generated-on-demand artifacts). `buildScores.mjs` now skips files whose SVG is newer than the relevant `.ly` inputs and the post-processor script (`needsRebuild`). See [Architecture-Build](Architecture-Build) for the two-stage build, CI, and deploy workflow.

## SVG Structure

### File inventory

Active SVGs (Hugh Keyte, one notation at a time):

```text
packages/pwa/src/scores/Hugh Keyte/modern/
  Choir I A.svg
  Choir I B.svg
  Choir II A.svg
  Choir II B.svg
  Choir III A.svg
  Choir III B.svg
  Choir IV A.svg
  Choir IV B.svg
```

Eight SVG files are loaded at runtime per notation (modern or early), for 16 total. Each SVG contains 5 staves (Soprano, Alto, Tenor, Baritone, Bass) for one half-choir group. The "A" and "B" designations correspond to the ALC recording's choir naming convention.

### DOM analysis

`Choir I A.svg` is ~1.3 MB and contains ~6,500 `<g>` elements. Key findings from DOM inspection:

- **Zero `id` attributes.** No element has an `id`.
- **Zero `class` attributes.** No `<g>` element has a `class`.
- **No semantic grouping.** There is no `<g class="staff">` or `<g class="soprano">`. Every note, rest, staff line, lyric syllable, and bar line is an anonymous graphical primitive inside a generic `<g transform="translate(...)">`.

This means the SVG cannot be queried with CSS selectors like `#soprano` or `.staff-1`. The only way to identify which elements belong to which part is by their Y-coordinate.

### Vertical layout

The viewBox height of a typical SVG is ~62.6 units. The 5 staves are stacked vertically with the following Y-coordinate clusters (from `translate` attributes, rounded to 1 decimal place):

- 6.4 - line=1, path=153, rect=428 - 582 - Soprano staff
- 11.9 - rect=165 - 165 - Soprano lyrics (extender lines)
- 17.9 - line=1, path=140, rect=427 - 569 - Alto staff
- 25.1 - rect=170 - 170 - Alto lyrics (extender lines)
- 32.1 - line=1, path=159, rect=420 - 580 - Tenor staff
- 37.6 - rect=156 - 156 - Tenor lyrics (extender lines)
- 42.4 - line=1, path=144, rect=378 - 523 - Baritone staff
- 48.3 - rect=146 - 146 - Baritone lyrics (extender lines)
- 53.5 - line=1, path=171, rect=342 - 514 - Bass staff
- 59.1 - rect=116 - 116 - Bass lyrics (extender lines)

**Staff lines:** The `line=1` at each staff level is the staff itself. The 5 horizontal lines are drawn as separate `<line>` elements within the same translate group, at y offsets like 4.4, 5.4, 6.4, 7.4, 8.4 (relative to the group transform).

**Note heads:** The `rect` counts at each staff level are the note heads rendered by `Completion_heads_engraver`.

**Paths:** The `path` counts include stems, beams, flags, ties, slurs, and other notation graphics.

**Lyrics:** Lyric syllables are `<text>` elements with `<tspan>` children. They appear at y≈11.9, 25.1, etc. Lyric extender lines (for melismas) are `<rect>` elements at the same y-levels.

### Choir naming and part mapping

Config (`packages/pwa/src/ts/config.ts`; the ALC choir names and part names are imported from `@scores/lily/structure`, the single source of truth since #693):

```typescript
choirs: [
  ["I A", "I B", "II A", "II B", "III A", "III B", "IV A", "IV B"], // ALC
  ["1", "2", "3", "4", "5", "6", "7", "8"], // CotE
]
```

The ALC recording uses 8 named groups (I A, I B, etc.). The CotE recording uses numbered choirs 1–8. The SVG files are named after the ALC convention. Each SVG contains 5 parts: Soprano, Alto, Tenor, Baritone, Bass.

In the LilyPond source (`packages/scores/src/Hugh Keyte/modern/Choir I A.ly`), the voices are defined in top-to-bottom order:

1. Soprano (`\clef "treble"`)
2. Alto (`\clef "treble"`)
3. Tenor (`\clef "treble_8"`)
4. Baritone (`\clef "treble_8"`)
5. Bass (`\clef "bass"`)

This maps to the Y-coordinate clusters: Soprano is highest (smallest y), Bass is lowest (largest y).

## Runtime Loading and Parsing

### MusicScore.ts

`MusicScore` is a custom element that loads and displays the SVG scores.

#### Loading flow

1. `setChoir()` calls `#loadScore()`
2. `#loadScore()` calls `#loadSvg()` which dynamically imports the SVG string via Vite's `?raw` suffix:

   ```typescript
   const svgModule = await import(`../scores/Hugh Keyte/${this.scoreType}/Choir ${choirName}.svg?raw`);
   ```

3. The SVG string is injected into the DOM:

   ```typescript
   this.innerHTML = `<div class="score-scroll-area">${svgComp}</div>`;
   ```

4. `this.svg` is set to the `<svg>` element inside the scroll area.
5. `getBars()` extracts bar positions from the SVG.
6. `highlight()` and `scrollSmooth()` update the visual state.

**Key observation:** The entire SVG is replaced on every choir change. Any DOM modifications (e.g., injected IDs, applied styles) are lost after `setChoir()`.

**Race condition (guarded since [#391](https://github.com/wainwmr/spem-player/issues/391)):** `setChoir()` and `setScoreType()` are `async` but the browser does not await `attributeChangedCallback`, so rapid `setAttribute("choir", ...)` calls enqueue multiple concurrent `setChoir()` invocations, each awaiting `import()` independently. `#loadScore()` now guards against a slower earlier load winning: it captures `const generation = ++this.#loadGeneration` on entry and skips all DOM manipulation (and the `music-score-loaded` / `music-score-ready` events) once the import resolves if `generation !== this.#loadGeneration` — so a stale load can no longer overwrite a newer one.

`#loadScore()` emits two lifecycle events:

- `music-score-loaded` — fired as soon as the SVG string has been imported and injected.
- `music-score-ready` — fired inside a `requestAnimationFrame` after `scrollSmooth()` has applied the final post-paint layout. Tests that read highlight position or scroll offset must await this event.

### Bar detection (getBars)

`getBars()` extracts bar line positions by looking for `<tspan>` elements containing numeric text:

```typescript
var bars: number[] = [...this.svg.querySelectorAll("tspan")]
  .filter((tspan) => !isNaN(Number(tspan.innerHTML)))
  .map((tspan) => {
    const translate = tspan.parentElement.parentElement.getAttribute("transform");
    const x = Number(translate.substring(10, commaPos));
    return x;
  })
  .sort((a, b) => a - b)
  .filter((bar) => bar > 6);
bars.unshift(0);
bars.push(this.svgWidth);
```

**How it works:** LilyPond places bar numbers as `<text><tspan>N</tspan></text>` inside `<g transform="translate(x, y)">`. The `x` value of the `translate` is the horizontal position of the bar line.

**The tenor clef problem:** The tenor clef symbol contains a `<tspan>8</tspan>` (the octave indicator). This produces a false bar detection at x≈2–5. `getBars()` filters these out with `.filter((bar) => bar > 6)`.

**Fragility:** This parsing assumes:

- Bar numbers are in `<tspan>` elements
- The parent `<g>` has a `translate` attribute
- The `x` coordinate starts at character index 10 of the transform string
- False matches are always near the left edge (x < 6)

### Clef overlay

`#createClefOverlay()` clones the SVG, removes the highlight elements (`#hPos`, `#hBar`), and places the clone in a fixed-position overlay div (`score-clef-overlay`). This overlay covers the left edge of the score so that clefs and key signatures remain visible while the main score scrolls horizontally.

The overlay width is calculated from the SVG scale:

```typescript
const scale = this.svg.clientWidth / this.svgWidth;
let overlayWidth = headerWidthSvg * scale; // headerWidthSvg = 8
```

### Highlight system

Three SVG highlight elements are created in `connectedCallback()`:

- `#hPos` (`highlightPosition`): a thin vertical line showing the current playback position within a bar. Width is `indicatorWidth = svgWidth / 600` (was hardcoded `7` before PR [#335](https://github.com/wainwmr/spem-player/pull/335)). Colour: `colors().scoreHighlight`.
- `#hBar` (`highlightBar`): a wider rectangle showing the current bar. Colour: `colors().scoreHighlight`.
- `#hPart` (`highlightPart`): a tinted rectangle behind the staff of the currently selected part. Its Y/height are computed in `#updatePartHighlight()` by clustering staff `<line>` elements by transform Y and selecting the cluster matching `voicePart`. It is paired with a dynamically inserted `<style id="part-dim-style">` that dims elements with a different `data-part` attribute.

Since PR [#342](https://github.com/wainwmr/spem-player/pull/342) (ticket [#298](https://github.com/wainwmr/spem-player/issues/298)), `highlightPosition` references an SVG `<mask>` `#hPosMask` constructed in `connectedCallback`. The mask is a white `<rect>` cut-out matching `indicatorWidth` with a black dashed `<line>` running down its centre. Effect: the playhead has a dashed centre line cut through it so the underlying note stays visible. Why: prior implementation hid the note under the playhead during playback.

The mask rect width is kept in lock-step with `highlightPosition.width` — both driven by `indicatorWidth`. The clef overlay clone (used during horizontal scroll) strips `#hPosMask` (and `#hPart` / `#part-dim-style`) to avoid duplicate ids in the DOM.

Both are prepended to the SVG in `#loadScore()`:

```typescript
this.svg.prepend(this.highlightPosition);
this.svg.prepend(this.highlightBar);
```

`highlight()` toggles opacity:

- While playing or at fractional bar positions: `hPos` is visible (opacity 0.05), `hBar` is hidden
- While paused at integer bar positions: `hBar` is visible (opacity 0.05), `hPos` is hidden

`scrollSmooth()` calculates the ideal scroll position to keep the current bar at 25% of the viewport width.

### Layout reads in event handlers (cross-cutting rule)

Never read layout (`getBoundingClientRect`, `clientWidth`, `offsetWidth`) inside a per-event mouse handler or a per-frame callback while per-frame writers (playback auto-scroll, the canvas loop) keep layout dirty: each read forces a synchronous reflow of the large score SVG at event rate. Cache the boundary rect or width, refresh it on resize and score load, and invalidate it when the geometry it derives from changes (including scrollbar appearance: an `overflow` toggle changes the scroll area's content box). This class recurred three times in `MusicScore.ts` alone ([#692](https://github.com/wainwmr/spem-player/issues/692), [#753](https://github.com/wainwmr/spem-player/issues/753), [#906](https://github.com/wainwmr/spem-player/issues/906)); `MusicCanvas.ts` has sibling read sites. Named as a rule by the 2026-07-29 MusicScore hunt so new handlers stop reintroducing it.

### Panel-resize layout cost

The injected SVG is inline DOM (~14,550 nodes for `Choir I A.svg`) and its layout height tracks the score panel (`svg { height: 100% }` under `.score-scroll-area` in `packages/pwa/src/scss/style.scss`), so any panel-height write re-lays out the whole subtree. Measured at 33.8-40.6 ms per relayout against a 16.7 ms frame budget (headless Chromium, `Performance.LayoutDuration`; see [#856](https://github.com/wainwmr/spem-player/issues/856)), which is what the splitter drag pays per height write. `contain: strict` does not help, because the element whose own size changes must re-lay regardless. [#759](https://github.com/wainwmr/spem-player/issues/759) coalesces the writes per frame; the per-layout cost is [#856](https://github.com/wainwmr/spem-player/issues/856)'s subject.

**The clef-overlay clone doubles the node count but not the drag cost.** This corrects an earlier claim on this page that a panel-height write re-lays the subtree "twice counting the clef-overlay clone". Measured 2026-07-29 and 2026-07-31 (CLAUDE): removing the overlay mid-drag saved 0.3 ms of a 21 ms frame, about 1.4%, because the clone is width-clipped and so contributes little to a height-driven relayout. Its real cost falls on the score LOAD path instead, where cloning and attaching its 14,545 nodes measured about 47 ms against a ~280 ms style-plus-layout budget for one choir change ([#908](https://github.com/wainwmr/spem-player/issues/908)). Anyone quoting a clone cost should say which path they mean.

## Score Switching and Wiggle

Ticket [#219](https://github.com/wainwmr/spem-player/issues/219) reports that SVG scores "wiggle horizontally and vertically when switching choirs."

The wiggle is caused by small variations in LilyPond's SVG output between choir files. Because LilyPond computes layout independently for each file, the same note at the same bar may have slightly different `x` coordinates in `Choir I A.svg` vs `Choir II B.svg`. Similarly, staff Y-positions may vary by fractions of a unit.

**Implication for Y-coordinate inference:** If the same part (e.g., Soprano) has Y≈6.4 in one choir's SVG and Y≈6.5 in another, any feature that selects elements by exact Y-coordinate must tolerate this variation.

## Lyric Files

Lyrics are stored separately from notes in `packages/scores/src/Hugh Keyte/spem words.ly` (2,730 lines) and `packages/scores/src/OUP/spem words.ly` (2,562 lines).

### Structure

The file defines 40 `\lyricmode` variables, one per voice:

```lilypond
wordsIASoprano = \lyricmode { ... }
wordsIAAlto = \lyricmode { ... }
wordsIATenor = \lyricmode { ... }
wordsIABaritone = \lyricmode { ... }
wordsIABass = \lyricmode { ... }
wordsIBSoprano = \lyricmode { ... }
// ... etc for all 8 choirs
```

Each variable contains the same 8-line Latin text but distributed differently across bars, with repetitions, melismas, and extender lines.

### Full Latin text

```text
Spem in alium nunquam habui
Praeter in te, Deus Israel
Qui irasceris et propitius eris
et omnia peccata hominum
in tribulatione dimittis
Domine Deus
Creator caeli et terrae
respice humilitatem nostram
```

**Source:** Sarum Rite, responsory at Matins for the 3rd Lesson during the fifth week of September. Adapted from the Book of Judith (Judith 9). No early manuscript survives; earliest copies are from the early 17th century (James I reign).

### Hugh Keyte vs OUP differences

- Capitalisation: Hugh Keyte uses `Cae -- li et Ter -- rae`; OUP uses `cae -- li et ter -- rae`
- Syllabification: slight differences in how words are broken across notes
- The UI currently loads Hugh Keyte SVGs, so any lyric feature should use the Hugh Keyte lyric file

## Implications for Features

### Highlighting a specific part (#96)

Because the SVG has no semantic identifiers, selecting a part's elements requires Y-coordinate inference. Options:

1. **Background tint overlay:** Draw a tinted rectangle behind the selected staff using absolute positioning. Does not touch SVG DOM. Robust against SVG regeneration.
2. **Build-time ID injection:** A post-processing script reads each SVG, clusters elements by Y-coordinate, and injects `data-part="soprano"` attributes. Runtime code selects by attribute. Requires re-running the script whenever LilyPond versions or layout settings change.
3. **Y-coordinate inference at runtime:** On each `#loadScore()`, scan all elements and build an index mapping Y-ranges to parts. Fragile due to #219 wiggle and edition differences.
4. **Custom renderer:** Render notes from `notesByQuant` data instead of using LilyPond SVGs. Massive architectural change.

### Adding lyrics to footer (#97)

The lyrics exist in `spem words.ly` but are not parsed or indexed by the app. Challenges:

- No bar-to-lyric mapping exists in the runtime data
- Parsing `\lyricmode` blocks would require extending the Ohm grammar or writing a separate parser
- The 40 lyric streams are independent; showing "the lyrics" means showing one part's stream
- Suggested UI: show no lyrics when "all" is selected; show the selected part's lyrics; persist the last selected part's lyrics when switching back to "all"

### Any feature touching the SVG DOM

Remember: `setChoir()` replaces the entire SVG innerHTML. Any DOM modifications are lost on choir change. State must be re-applied in `#loadScore()` or stored outside the SVG.
