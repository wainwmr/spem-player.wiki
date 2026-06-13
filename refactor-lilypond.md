- **Generated:** 2026-06-11 00:22 UTC
- **Updated:** 2026-06-11 00:22 UTC
- **Commit:** 8243cfd
- **Scope:** packages/pwa/src/ts/lily.ts, packages/pwa/src/ohmjs/ly-grammar.ohm, packages/scores/build/buildScores.mjs, packages/scores/build/postprocessSvg.mjs

## Summary

- Refactor items: 0
- Investigation items: 1
- Bugs filed: 0
- Audited: 2026-06-11

## 1. Group-level summary

The Lilypond group covers runtime parsing of LilyPond source (`lily.ts`, `ly-grammar.ohm`) and the build-time SVG pipeline (`buildScores.mjs`, `postprocessSvg.mjs`). The runtime parser converts `spem.ly` into `notesByQuant`, `ranges`, and `frLocations` consumed by `MusicCanvas.ts`. The build scripts generate SVG scores from the same source using the system LilyPond binary.

## 2. File inventory

### packages/pwa/src/ts/lily.ts

- Purpose: Runtime Ohm.js parser for LilyPond source; builds note and range data structures.
- Encoding: UTF-8
- Consumption: Imported by `packages/pwa/index.ts` (initialisation), `MusicCanvas.ts` (rendering), `MusicControls.ts` (barCount), and test files.
- Last modified: 2026-06-10 (commit f047669e)

### packages/pwa/src/ohmjs/ly-grammar.ohm

- Purpose: Ohm grammar definition for the LilyPond subset used by Spem.
- Encoding: UTF-8
- Consumption: Compiled to `ly-grammar.ohm-bundle.js` via `npm run build:ohm`; consumed by `lily.ts`.
- Last modified: 2024 (commit b82f9a5)

### packages/scores/build/buildScores.mjs

- Purpose: CLI build script that invokes LilyPond to generate SVGs and runs post-processing.
- Encoding: UTF-8
- Consumption: Run manually or via CI (`scores-ci.yml`).
- Last modified: 2026-06-10 (commit 8641cda)

### packages/scores/build/postprocessSvg.mjs

- Purpose: Post-processes LilyPond-generated SVGs: adds `data-part` attributes, strips height/width, deduplicates paths.
- Encoding: UTF-8
- Consumption: Called by `buildScores.mjs` and test files.
- Last modified: 2026-06-08

## 3. Static errors

- None identified.

## 4. Cross-file inconsistencies

- None identified.

## 5. LilyPond runtime parsing

The parser is stable. Key risks are documented in `tests-local/architecture-lily.md`:

- Grammar/semantic action drift in Duration parsing (tracked by [#170](https://github.com/wainwmr/spem-player/issues/170))
- Bundle staleness when grammar is modified but `build:ohm` is not re-run (tracked by [#287](https://github.com/wainwmr/spem-player/issues/287))
- `#(...)` lexification redundancy on `fraction` rule (Workbench Item [#65](https://github.com/wainwright1000/spem-tools/issues/65))

`lily.ts` has 98.82% statement coverage and 87.83% branch coverage. The uncovered branch (lines 123-124) is in `detectFalseRelations` and handles a note changing pitch during an active false-relation interval. This requires a specific musical scenario (e.g. a passing note) that the current test fixtures do not exercise.

## 6. Refactor items

None identified.

## 7. Investigation items

Item [#420](https://github.com/wainwright1000/spem-tools/issues/420) — Investigate activeNotes quantization edge case in lily.ts detectFalseRelations

In `processLilypond()` (packages/pwa/src/ts/lily.ts:353-354), the activeNotes tracking loop uses `Math.ceil(noteStart / step)` to compute the first 1/16-bar position to register a note. If a note starts slightly after a 1/16 boundary (e.g. due to a tuplet), the interval between the note onset and the next 1/16 boundary is skipped. This could cause `detectFalseRelations()` to miss false relations that exist only in that skipped interval.

## 8. Already tracked

- [#170](https://github.com/wainwmr/spem-player/issues/170) — (closed — completed) Protect against grammar/switch divergence in Duration parsing
- [#519](https://github.com/wainwmr/spem-player/issues/519) — (closed — not_planned) compareVersions fails on pre-release LilyPond versions
- [#539](https://github.com/wainwmr/spem-player/issues/539) — (closed — completed) buildScores integration test: two Windows-only defects
- [#287](https://github.com/wainwmr/spem-player/issues/287) — (closed — completed) git-track grammar bundle artefacts
- Item [#408](https://github.com/wainwright1000/spem-tools/issues/408) — (Todo) Investigate command injection risk in buildScores.mjs execSync
- Item [#410](https://github.com/wainwright1000/spem-tools/issues/410) — (Todo) Verify DEFAULT_SPEM_PATH cwd safety in postprocessSvg
