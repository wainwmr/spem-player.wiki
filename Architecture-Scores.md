# Architecture — Scores and SVG Rendering

- **Generated:** 2026-05-11 01:30 UTC
- **Updated:** 2026-06-09
- **Commit:** c2b5e59

This page documents how the Spem Player generates, loads, parses, and renders musical scores. It is the canonical reference for any ticket touching `MusicScore.ts`, `lily.ts`, the SVG scores, the LilyPond source, or the build pipeline.

For state management, event flow, keyboard input, and URL parameter handling, see [Architecture-Controls](Architecture-Controls).

## Build Pipeline

### Source to SVG

The scores start as LilyPond source files in `lilypond/src/Hugh Keyte/` (active) and `lilypond/src/OUP/` (present but unused by the UI). The active build script is:

- `lilypond/build/buildScores.mjs` — invoked via `npm run build:scores`; loops over all `.ly` files matching the selected notation, runs `lilypond --svg`, then post-processes each SVG with `lilypond/build/postprocessSvg.mjs`.

SVGs are written to `src/scores/Hugh Keyte/{early,modern}/`.

**Two-run requirement:** `npm run build:scores` defaults to `--notation modern`. To regenerate all 16 active Hugh Keyte SVGs, two runs are required:

```console
npm run build:scores -- --notation modern
npm run build:scores -- --notation early
```

Omitting either run leaves the other notation variant stale. A single `--choir` flag can target one choir if needed.

**Post-processing pipeline** (`lilypond/build/postprocessSvg.mjs`):

1. Parse point-and-click anchor `href`s to determine voice part; add `data-part="N"` to child elements.
2. Unwrap anchors (move children to parent, remove `<a>` element).
3. Strip `height` and `width` from the root `<svg>` element.
4. Deduplicate repeated `<path>` shapes: collect into a `<defs>` block, replace occurrences with `<use href="#id">` preserving `transform`. Paths with non-transform attribute collisions are skipped (defensive). Uses plain `href` (SVG 2.0), not `xlink:href`.

**Deduplication result (PR #284):** ~28% file size reduction across all 16 Hugh Keyte SVGs. `<defs>/<use>` references are resolved correctly by the browser when the SVG is injected as `innerHTML`.

### Key LilyPond settings

`lilypond/src/Hugh Keyte/layout.ly`:

- `page-breaking = #ly:one-line-breaking` — forces the entire score onto one long horizontal line
- `paper-height = 110\mm` — fixed height
- `top-margin = 0`, `bottom-margin = 0`, `left-margin = 0`, `right-margin = 0` — no margins
- `\override VerticalAxisGroup.default-staff-staff-spacing.basic-distance = #15` — staff spacing
- `\override SpacingSpanner.base-shortest-duration = #(ly:make-moment 1/16)` — note density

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

From `lilypond/build/buildScores.mjs`:

```javascript
execSync(`lilypond --svg -o "src/scores/${version}/${notation}/" "${ly}"`)
```

No custom SVG options are passed. LilyPond uses its default SVG backend, which produces the flat, identifier-free output described below.

### Two-stage build architecture

Since PR #474, the project uses a two-stage build:

1. **LilyPond stage** — `.github/workflows/lilypond.yml` triggers on changes to `lilypond/src/` or `lilypond/build/`. It installs LilyPond, runs `npm run build:scores`, and **commits regenerated SVGs to `src/scores/` with `[skip ci]`** (`permissions: contents: write`).
2. **App stage** — Netlify native integration runs `npm run build` (Ohm bundle + Vite). No LilyPond is needed on Netlify because SVGs are already committed.

**SVGs are tracked in git again.** The 16 SVGs under `src/scores/` are committed and no longer gitignored. This reverses #318, which had made them generated-on-demand artifacts.

## LilyPond Parsing

File: `src/ts/lily.ts`

The application parses LilyPond source at runtime using Ohm.js, not at build time. This means the grammar bundle must be present in the deployed assets.

### Grammar and bundle

The grammar is defined in `src/ohmjs/ly-grammar.ohm`. `npm run build:ohm` compiles it into `src/ohmjs/ly-grammar.ohm-bundle.js` using `@ohm-js/cli`. `lily.ts` imports this bundle and creates an Ohm semantics object via `setupLilypondParser()`.

**Scope:** the grammar supports only the subset of LilyPond syntax used in `spem.ly` and its included files. It is not a general-purpose LilyPond parser. Changes to the source structure (for example, new LilyPond commands or altered voice definitions) may require grammar updates.

### Data structures

`processLilypond()` returns a `LilypondData` struct containing the parsed
output of a run, and populates the module-level `scores` map. The
returned struct contains:

- **`notesByQuant`** — a `Map<number, NoteEntry[]>` keyed by musical position in hemidemisemiquavers (1/64th notes, or `sfths`). `notesByQuant.get(pos)` returns all notes that start at that position, across all choirs and parts. Used by the canvas for false-relation detection.
- **`ranges`** — a `Map<string, Range[]>` keyed by `"choir-part"` strings (for example `"0-0"`). `ranges.get("${c}-${p}")` returns an array of `{ from, to }` objects describing contiguous singing sections for that choir and part. Used by the canvas to draw coloured rectangles.
- **`barCount`** — the total bar count derived from the parsed music. Also assigned to the module-level `barCount` export for `MusicControls.ts` backward compatibility (HACK).
- **`frLocations`** — the false-relation locations identified by `detectFalseRelations()`.

`scores` remains a module-level export — a dictionary mapping `"notes" + choirName + partName` keys to arrays of `Component` objects (`Note`, `Rest`, `BarLine`). This is the raw AST per choir/part.

### Position units

The parser measures time in `sfths` (semi-quaver fractions, or 1/64th notes). A standard bar contains 128 `sfths` (4/4 time at 1/64th resolution). The intro bar has fewer beats, defined by `config.intro_beats`.

### processLilypond() pipeline

1. Match the entire `spem.ly` source against the Ohm grammar. Throws on failure.
2. Run the semantics `parse()` operation to populate the module-level `scores` map.
3. For each choir and part, iterate through the `Component` array, building fresh local `notesByQuant` and `ranges` Maps for this call:
   - On `Note`: `notesByQuant.set(pos, [...existing, {c, p, n: comp}])`; advance position by note duration; track active notes for false-relation detection.
   - On `Rest`: if currently inside a singing section, close the range and push it to `ranges.get("${c}-${p}")`.
4. After all choirs/parts, run `detectFalseRelations()` on the active-notes map.
5. Return `{ notesByQuant, ranges, barCount, frLocations }` as `LilypondData`.

### Remaining global state

`scores` and `barCount` remain module-level. `barCount` is also part of the returned `LilypondData`; the module-level export is retained for `MusicControls.ts` backward compatibility (HACK).

[#105](https://github.com/wainwmr/spem-player/issues/105) and [#106](https://github.com/wainwmr/spem-player/issues/106) replaced the old `dict` sparse array and `ranges` triple-nested array with the current Map structures.

[#178](https://github.com/wainwmr/spem-player/issues/178) (repeated `processLilypond()` calls appended duplicate entries) was resolved as a side effect of [#107](https://github.com/wainwmr/spem-player/issues/107) — each call now builds `notesByQuant` and `ranges` from fresh local variables, and Map `set` overwrites rather than appending.

### Testing

`lily.ts` exports `exportedForTesting`, which exposes `semantics`, `romanise`, `setupLilypondParser`, `noteToPitchClass`, and `detectFalseRelations` to the test suite.

## SVG Structure

### File inventory

Active SVGs (Hugh Keyte, modern notation):

```text
src/scores/Hugh Keyte/modern/
  Choir I A.svg
  Choir I B.svg
  Choir II A.svg
  Choir II B.svg
  Choir III A.svg
  Choir III B.svg
  Choir IV A.svg
  Choir IV B.svg
```

Only 8 SVG files exist for the 40-voice piece. Each SVG contains 5 staves (Soprano, Alto, Tenor, Baritone, Bass) for one half-choir group. The "A" and "B" designations correspond to the ALC recording's choir naming convention.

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

Config (`src/ts/config.ts`):

```typescript
choirs: [
  ["I A", "I B", "II A", "II B", "III A", "III B", "IV A", "IV B"], // ALC
  ["1", "2", "3", "4", "5", "6", "7", "8"], // CotE
]
```

The ALC recording uses 8 named groups (I A, I B, etc.). The CotE recording uses numbered choirs 1–8. The SVG files are named after the ALC convention. Each SVG contains 5 parts: Soprano, Alto, Tenor, Baritone, Bass.

In the LilyPond source (`lilypond/src/Hugh Keyte/modern/Choir I A.ly`), the voices are defined in top-to-bottom order:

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

**Race condition:** `setChoir()` and `setScoreType()` are `async` but the browser does not await `attributeChangedCallback`. Rapid `setAttribute("choir", ...)` calls enqueue multiple concurrent `setChoir()` invocations. Each awaits `import()` independently. Without cancellation, a stale load may overwrite the DOM or fire `music-score-loaded` after a newer load has already completed. See ticket [#391](https://github.com/wainwmr/spem-player/issues/391).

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

Two SVG `<rect>` elements are created in `connectedCallback()`:

- `#hPos` (`highlightPosition`): a thin vertical line showing the current playback position within a bar. Width is `indicatorWidth = svgWidth / 600` (was hardcoded `7` before PR [#335](https://github.com/wainwmr/spem-player/pull/335)). Colour: `colors().scoreHighlight`.
- `#hBar` (`highlightBar`): a wider rectangle showing the current bar. Colour: `colors().scoreHighlight`.

Since PR [#342](https://github.com/wainwmr/spem-player/pull/342) (ticket [#298](https://github.com/wainwmr/spem-player/issues/298)), `highlightPosition` references an SVG `<mask>` `#hPosMask` constructed in `connectedCallback`. The mask is a white `<rect>` cut-out matching `indicatorWidth` with a black dashed `<line>` running down its centre. Effect: the playhead has a dashed centre line cut through it so the underlying note stays visible. Why: prior implementation hid the note under the playhead during playback.

The mask rect width is kept in lock-step with `highlightPosition.width` — both driven by `indicatorWidth`. The clef overlay clone (used during horizontal scroll) strips `#hPosMask` to avoid duplicate ids in the DOM.

Both are prepended to the SVG in `#loadScore()`:

```typescript
this.svg.prepend(this.highlightPosition);
this.svg.prepend(this.highlightBar);
```

`highlight()` toggles opacity:

- While playing or at fractional bar positions: `hPos` is visible (opacity 0.1), `hBar` is hidden
- While paused at integer bar positions: `hBar` is visible (opacity 0.1), `hPos` is hidden

`scrollSmooth()` calculates the ideal scroll position to keep the current bar at 25% of the viewport width.

## Score Switching and Wiggle

Ticket [#219](https://github.com/wainwmr/spem-player/issues/219) reports that SVG scores "wiggle horizontally and vertically when switching choirs."

The wiggle is caused by small variations in LilyPond's SVG output between choir files. Because LilyPond computes layout independently for each file, the same note at the same bar may have slightly different `x` coordinates in `Choir I A.svg` vs `Choir II B.svg`. Similarly, staff Y-positions may vary by fractions of a unit.

**Implication for Y-coordinate inference:** If the same part (e.g., Soprano) has Y≈6.4 in one choir's SVG and Y≈6.5 in another, any feature that selects elements by exact Y-coordinate must tolerate this variation.

## Lyric Files

Lyrics are stored separately from notes in `lilypond/src/Hugh Keyte/spem words.ly` (2,730 lines) and `lilypond/src/OUP/spem words.ly` (2,562 lines).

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
