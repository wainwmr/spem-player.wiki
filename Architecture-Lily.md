# Architecture — Lily (Runtime Parsing and Grammar)

- **Area(s):** Lily, Ohm
- **Related files:** `packages/pwa/src/ts/lily.ts`, `packages/pwa/src/ts/music-classes.ts`, `packages/pwa/src/ohmjs/ly-grammar.ohm`
- **Verified against:** origin/main@aa6457b09b5b9bbeafd3cd7e4312c65788075e32 (2026-06-30)

This page documents how the Spem Player parses LilyPond source **at runtime**, and the Ohm grammar that drives it. It is the canonical reference for any ticket touching `packages/pwa/src/ts/lily.ts`, `packages/pwa/src/ohmjs/ly-grammar.ohm`, or the parsed score data structures (`notesByQuant`, `ranges`).

For how the LilyPond source is **built** into SVG scores, and how those SVGs are **rendered**, see [Architecture-Scores](Architecture-Scores). For dev tooling that compiles the grammar bundle (`npm run build:ohm`), see [Architecture-Build](Architecture-Build).

## LilyPond Parsing

File: `packages/pwa/src/ts/lily.ts`

The application parses LilyPond source at runtime using Ohm.js, not at build time. This means the grammar bundle must be present in the deployed assets.

### Grammar and bundle

The grammar is defined in `packages/pwa/src/ohmjs/ly-grammar.ohm`. `npm run build:ohm` compiles it into `packages/pwa/src/ohmjs/ly-grammar.ohm-bundle.js` using `@ohm-js/cli`. `lily.ts` imports this bundle and creates an Ohm semantics object via `setupLilypondParser()`. The grammar itself is documented under [Ohm Grammar](#ohm-grammar) below.

**Scope:** the grammar supports only the subset of LilyPond syntax used in `spem.ly` and its included files. It is not a general-purpose LilyPond parser. Changes to the source structure (for example, new LilyPond commands or altered voice definitions) may require grammar updates.

### Data structures

`processLilypond()` returns a `LilypondData` struct containing the parsed
output of a run, and populates the module-level `scores` map. The
returned struct contains:

- **`notesByQuant`** — `NotesByQuant = ReadonlyMap<number, readonly NoteEntry[]>`. Keyed by musical position in hemidemisemiquavers (1/64th notes, or `sfths`). `notesByQuant.get(pos)` returns all notes that start at that position, across all choirs and parts. Used by the canvas for false-relation detection. The array level is readonly; `NoteEntry` leaves are not.
- **`ranges`** — `SingingRanges = ReadonlyMap<string, readonly Range[]>`. Keyed by `"choir-part"` strings (for example `"0-0"`). `ranges.get("${c}-${p}")` returns an array of `{ from, to }` objects describing contiguous singing sections for that choir and part. Used by the canvas to draw coloured rectangles. Deeply readonly: `Range` leaves already carry `readonly` fields (since #551), and the Map and array levels are now compile-time readonly.
- **`barCount`** — the total bar count derived from the parsed music. Also assigned to the module-level `barCount` export for `MusicControls.ts` backward compatibility (HACK).
- **`frLocations`** — `readonly FRlocation[]`; the false-relation locations identified by `detectFalseRelations()`. Readonly to the array level.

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
5. Freeze the `ranges` and `notesByQuant` arrays at runtime before returning, so the shared cached `LilypondData` cannot be mutated by consumers. (`Object.freeze` on a Map does not prevent `Map.set`, so the readonly contract is also compiler-enforced via the `SingingRanges` and `NotesByQuant` types.)
6. Return `{ notesByQuant, ranges, barCount, frLocations }` as `LilypondData`.

### Remaining global state

`scores` and `barCount` remain module-level. `barCount` is also part of the returned `LilypondData`; the module-level export is retained for `MusicControls.ts` backward compatibility (HACK).

[#105](https://github.com/wainwmr/spem-player/issues/105) and [#106](https://github.com/wainwmr/spem-player/issues/106) replaced the old `dict` sparse array and `ranges` triple-nested array with the current Map structures.

[#178](https://github.com/wainwmr/spem-player/issues/178) (repeated `processLilypond()` calls appended duplicate entries) was resolved as a side effect of [#107](https://github.com/wainwmr/spem-player/issues/107) — each call now builds `notesByQuant` and `ranges` from fresh local variables, and Map `set` overwrites rather than appending.

### Testing

`lily.ts` exports `exportedForTesting`, which exposes `semantics`, `romanise`, `setupLilypondParser`, `noteToPitchClass`, and `detectFalseRelations` to the test suite.

## Ohm Grammar

The Ohm.js grammar parses LilyPond source at runtime (see [LilyPond Parsing](#lilypond-parsing) above for how `lily.ts` invokes it).

### Overview

The grammar is intentionally narrow: it supports only the subset of LilyPond syntax actually used in `spem.ly` and its included files. It does not aim for generality. The grammar is stable — the last meaningful change was in commit `b82f9a5` (fixed `\ficta` and `\barcheck` parsing).

### Files in scope

- `packages/pwa/src/ohmjs/ly-grammar.ohm` — Ohm grammar definition for the LilyPond subset used by Spem. 58 lines, mixed tabs and spaces.
- `packages/pwa/src/ohmjs/ly-grammar.ohm-bundle.{js,d.ts}` — generated by `npm run build:ohm`. Tracked in git; regenerated by `prebuild` and `check` so CI and local builds always see a fresh bundle.

### Grammar scope

The grammar supports:

- File structure: `\version`, `\include`, `\relative` clauses with optional variable assignment
- Music components: notes (with accidentals, octaves, courtesy marks, durations, expressions, slurs), repeated notes, rests, barlines
- Commands: generic `\` + alnum sequences, `\barNumberCheck`, `\longa`, `\breve`
- Comments: `%` to end of line, treated as whitespace via `space += comment`

It does not support: arbitrary LilyPond markup, nested contexts, scheme expressions, or any construct not present in `spem.ly`.

### Consumption

Consumed by `packages/pwa/src/ts/lily.ts` via the bundled grammar object — see [LilyPond Parsing](#lilypond-parsing) for how `processLilypond()` invokes it.

Build-time entry point: `npm run build:ohm` generates the bundle from the `.ohm` source. The bundle is loaded once at runtime by `lily.ts`.

### Grammar testing

No dedicated grammar tests exist. The grammar is exercised indirectly via `packages/pwa/src/test/lily.test.ts`, which tests semantic actions in `lily.ts` rather than grammar rule coverage.

### Known fragility

- **Grammar/semantic action drift** — The semantic actions in `lily.ts` (notably `getDuration`) must stay in sync with the grammar. Ticket [#170](https://github.com/wainwmr/spem-player/issues/170) tracks divergence risk in Duration parsing.
- **Bundle staleness** — The generated bundle can become stale if the grammar is modified but `npm run build:ohm` is not re-run. There is no automated freshness check. Ticket [#287](https://github.com/wainwmr/spem-player/issues/287) tracks git-tracking of these artefacts.
- **`#(...)` lexification** — Item [#65](https://github.com/wainwright1000/spem-tools/issues/65) questions whether the `#` operator on `fraction` has edge cases. The operator is redundant (the rule is already lexical) but harmless.
- **Indentation inconsistency** — The grammar file mixes tabs and spaces.
