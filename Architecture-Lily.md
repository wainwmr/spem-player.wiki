# Architecture — Lily (Build-Time Parsing and Grammar)

- **Area(s):** Lily, Ohm
- **Related files:** `packages/scores/src/lily/lily.ts`, `packages/scores/src/lily/music-classes.ts`, `packages/scores/src/lily/ly-grammar.ohm`, `packages/scores/src/lily/serialise.ts`, `packages/scores/src/lily/structure.ts`, `packages/scores/src/lily/lilyData.json`, `packages/scores/build/buildLilyData.ts`, `packages/pwa/src/ts/lilyData.ts`
- **Verified against:** origin/main@7ad3a8bc0070d89432163458ba9218f55c75a810 (2026-07-13)

This page documents how the Spem Player parses LilyPond source, and the Ohm grammar that drives it. Since [#693](https://github.com/wainwmr/spem-player/issues/693) (PR [#804](https://github.com/wainwmr/spem-player/pull/804), merge commit `7ad3a8b`) the parse runs **at build time** in `@spem/scores`; the pwa runtime loads the precomputed result. It is the canonical reference for any ticket touching `packages/scores/src/lily/lily.ts`, `packages/scores/src/lily/ly-grammar.ohm`, the `lilyData.json` precompute, or the parsed score data structures (`notesByQuant`, `ranges`).

For how the LilyPond source is **built** into SVG scores, and how those SVGs are **rendered**, see [Architecture-Scores](Architecture-Scores). For the wider two-stage build, see [Architecture-Build](Architecture-Build).

## LilyPond Parsing

File: `packages/scores/src/lily/lily.ts`

The parser was relocated from `packages/pwa/src/ts/lily.ts` by #693. It still parses LilyPond source with Ohm.js, but no longer in the browser: `processLilypond(source)` takes the raw `spem.ly` text as a parameter and is called once at build time. The module-level `lilypondCache` (PR [#376](https://github.com/wainwmr/spem-player/issues/376)) is gone (a single build-time call needs no cache), and so is the module-level `barCount` HACK export. The dead `romanise()` and `noteToPitchClass()` helpers were dropped in the move ([#703](https://github.com/wainwmr/spem-player/issues/703)'s approved disposition).

### The build-time precompute

`pnpm build:lilydata` (root, or `pnpm --filter @spem/scores build:lilydata`) runs `build:ohm`, then `packages/scores/build/buildLilyData.ts` via `tsx`:

1. Read `packages/scores/src/Hugh Keyte/spem.ly`.
2. `processLilypond(source)`: the Ohm parse, note-building, and false-relation detection.
3. `serialise(data)`: the plain-JSON projection (see below).
4. Write `packages/scores/src/lily/lilyData.json`, minified (~1.4 MB raw, ~44 KB gzipped; a generated artifact, regenerated wholesale and never hand-edited).

The step needs no LilyPond binary (it is the Ohm parse, not the SVG pipeline). Rerun it whenever `spem.ly` or the parser changes and commit the result; `packages/scores/test/lily-precompute.test.ts` fails if the committed data is stale or diverges from a fresh parse (golden equivalence).

### serialise.ts: the on-disk shape

`packages/scores/src/lily/serialise.ts` defines `PlainLilypondData`, the JSON projection of `LilypondData`: the two `Map`s become arrays of `[key, value]` pairs (JSON has no `Map`), and every note leaf is a plain field object (no `Note`/`Duration` class instances). `serialise` writes it at build time; `loadLilyData` rebuilds the `Map`s at runtime and freezes their arrays, honouring the [#652](https://github.com/wainwmr/spem-player/issues/652) immutability contract. `loadLilyData` validates the top-level shape first and throws loudly on malformed input: the pwa load site casts the imported JSON (`as unknown as PlainLilypondData`), so without this check a bad `lilyData.json` would surface as a deep `undefined` read in a consumer (Vera 693-01).

### Consumption path (pwa)

The pwa no longer parses at runtime:

- `packages/pwa/src/ts/lilyData.ts` imports `lilyData.json` via the `@scores` alias (`vite.config.ts` `resolve.alias` and `tsconfig.json` `paths`, mapping to `packages/scores/src`) and exports `lilyData = loadLilyData(raw)`, a ~15 ms JSON parse at module init in place of the ~500-700 ms main-thread Ohm parse. It also exports `barCount` as a plain const from the loaded data, resolving the old module-level HACK ([#107](https://github.com/wainwmr/spem-player/issues/107) / [#170](https://github.com/wainwmr/spem-player/issues/170)).
- `MusicCanvas.ts` imports `lilyData` from `./lilyData` and the `LilypondData` type from `@scores/lily/lily`.
- `config.ts` imports `choirNames` / `parts` from `@scores/lily/structure`: the choir and part names' single source of truth is the scores package, which owns the score source.
- ohm-js and the grammar bundle left the pwa runtime bundle entirely (with the `vite-plugin-commonjs` shim); `packages/pwa/src/test/bundle-composition.test.ts` guards Ohm out of the pwa bundle.

### Data structures

`processLilypond(source)` returns a `LilypondData` struct and populates the module-level `scores` map. The struct contains:

- **`notesByQuant`** — a `Map<number, NoteEntry[]>` keyed by fractional bar position (quantised to hemidemisemiquaver resolution; `pos = sfths / 128`). `notesByQuant.get(pos)` returns all notes that start at that position, across all choirs and parts. Used by the canvas for false-relation detection.
- **`ranges`** — a `Map<string, Range[]>` keyed by `"choir-part"` strings (for example `"0-0"`). `ranges.get("${c}-${p}")` returns an array of `{ from, to }` objects describing contiguous singing sections for that choir and part. Used by the canvas to draw coloured rectangles.
- **`barCount`** — the total bar count derived from the parsed music. A returned field only; the pwa re-exports it as a plain const from `lilyData.ts`.
- **`frLocations`** — the false-relation locations identified by `detectFalseRelations()`.

`scores` remains a module-level export, a dictionary mapping `"notes" + choirName + partName` keys to arrays of `Component` objects (`Note`, `Rest`, `BarLine`): the raw AST per choir/part. The readonly contract is unchanged from #652: `ranges` is deeply readonly (Map, arrays, and `Range` leaves); `notesByQuant` and `frLocations` are readonly to the array level, with the arrays frozen at runtime (at build time by `processLilypond`, at load time by `loadLilyData`).

### Position units

The parser measures time in `sfths` (semi-quaver fractions, or 1/64th notes). A standard bar contains 128 `sfths` (4/4 time at 1/64th resolution). The intro bar has fewer beats, defined by `config.intro_beats`.

### processLilypond() pipeline

1. Match the entire `spem.ly` source against the Ohm grammar. Throws on failure.
2. Run the semantics `parse()` operation to populate the module-level `scores` map.
3. For each choir and part, iterate through the `Component` array, building fresh local `notesByQuant` and `ranges` Maps:
   - On `Note`: push `{c, p, n: comp}` to `notesByQuant.get(pos)`; advance position by note duration; track active notes for false-relation detection at 1/16-bar resolution.
   - On `Rest`: if currently inside a singing section, close the range and push it to `ranges.get("${c}-${p}")`.
4. After all choirs/parts, run `detectFalseRelations()` on the active-notes map.
5. Freeze the arrays inside `notesByQuant` and `ranges` and return the `LilypondData`.

### History

[#105](https://github.com/wainwmr/spem-player/issues/105) and [#106](https://github.com/wainwmr/spem-player/issues/106) replaced the old `dict` sparse array and `ranges` triple-nested array with the current Map structures. [#178](https://github.com/wainwmr/spem-player/issues/178) (repeated `processLilypond()` calls appended duplicate entries) was resolved as a side effect of [#107](https://github.com/wainwmr/spem-player/issues/107): each call builds `notesByQuant` and `ranges` from fresh local variables, and Map `set` overwrites rather than appending. The #376 module-level cache that later made repeated runtime calls cheap was removed by #693 along with the runtime parse itself.

### Testing

The parser and grammar tests moved to the scores suite with the parser: `packages/scores/test/lily.test.ts` (semantic actions via `exportedForTesting`: `semantics`, `parseMatch`, `setupLilypondParser`, `detectFalseRelations`), `lily-precompute.test.ts` (golden equivalence and freshness of the committed `lilyData.json`), plus the grammar/ohm, `spem`, and `music-classes` tests. The pwa keeps `lily-types.test.ts` (type-level guards: `Range` readonly, `Note` to `NoteData`) and `bundle-composition.test.ts` (Ohm out of the pwa bundle).

## Ohm Grammar

The Ohm.js grammar parses LilyPond source at build time (see [LilyPond Parsing](#lilypond-parsing) above for how `lily.ts` invokes it).

### Overview

The grammar is intentionally narrow: it supports only the subset of LilyPond syntax actually used in `spem.ly` and its included files. It does not aim for generality. The grammar is stable — the last meaningful change was in commit `b82f9a5` (fixed `\ficta` and `\barcheck` parsing).

### Files in scope

- `packages/scores/src/lily/ly-grammar.ohm` — Ohm grammar definition for the LilyPond subset used by Spem. 57 lines, mixed tabs and spaces.
- `packages/scores/src/lily/ly-grammar.ohm-bundle.{js,d.ts}` — generated by `pnpm --filter @spem/scores build:ohm` (`packages/scores/build/build-ohm.mjs` plus `@ohm-js/cli`). Tracked in git.

### Grammar scope

The grammar supports:

- File structure: `\version`, `\include`, `\relative` clauses with optional variable assignment
- Music components: notes (with accidentals, octaves, courtesy marks, durations, expressions, slurs), repeated notes, rests, barlines
- Commands: generic `\` + alnum sequences, `\barNumberCheck`, `\longa`, `\breve`
- Comments: `%` to end of line, treated as whitespace via `space += comment`

It does not support: arbitrary LilyPond markup, nested contexts, scheme expressions, or any construct not present in `spem.ly`.

### Consumption

Consumed by `packages/scores/src/lily/lily.ts` via the bundled grammar object; see [LilyPond Parsing](#lilypond-parsing) for how `processLilypond()` invokes it. The grammar and ohm-js are no longer in the pwa runtime bundle (#693).

### Grammar testing

No dedicated grammar-rule-coverage tests exist. The grammar is exercised via `packages/scores/test/lily.test.ts` (semantic actions in `lily.ts`) and the golden-equivalence precompute test.

### Known fragility

- **Grammar/semantic action drift** — The semantic actions in `lily.ts` (notably `getDuration`) must stay in sync with the grammar. Ticket [#170](https://github.com/wainwmr/spem-player/issues/170) tracks divergence risk in Duration parsing.
- **Ohm node shape follows the grammar's optionality, and a semantic action must match it.** A rule taking `x?` (optional) hands the action an **iteration node**, whose `parse()` yields an **array**; a rule taking a **required** `x` hands it a **scalar**, whose `parse()` yields the bare value. The duration-bearing actions diverge on exactly this: `note` (`durationScaled?`) and `rest` (`durationScaled?`) receive arrays, while `repeatedNote` (`durationScaled`, required) receives a scalar. A shared helper that indexes (`(node.parse() as T[])[0]`) therefore silently returns `undefined` when handed a scalar node, and any `undefined`-means-fallback branch then swallows the real value. This is why a helper consumed by actions of differing optionality should take the **already-parsed value**, not the ohm node, leaving each caller to extract its own shape (the [#758](https://github.com/wainwmr/spem-player/issues/758) fix does this to `getDuration`).
- **Bundle staleness** — The generated bundle can become stale if the grammar is modified but `build:ohm` is not re-run. `build:lilydata` runs `build:ohm` first, and the precompute test fails on a stale `lilyData.json`. Ticket [#287](https://github.com/wainwmr/spem-player/issues/287) tracks git-tracking of these artefacts.
- **`#(...)` lexification** — Item [#65](https://github.com/wainwright1000/spem-tools/issues/65) questions whether the `#` operator on `fraction` has edge cases. The operator is redundant (the rule is already lexical) but harmless.
- **Indentation inconsistency** — The grammar file mixes tabs and spaces.
