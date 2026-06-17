- **Generated:** 2026-06-13 21:48 UTC
- **Updated:** 2026-06-17
- **Commit:** 5b25a8c
- **Scope:** packages/pwa/src/ts/lily.ts, packages/pwa/src/ohmjs/ly-grammar.ohm, packages/scores/build/buildScores.mjs, packages/scores/build/postprocessSvg.mjs, packages/scores/src/**/*.ly

## Summary

- Defects: 0
- Tech Debt: 1
- Investigations: 7
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-17
- BT-v2 reclassified: 2026-06-17

## 1. Group-level summary

The Lilypond group covers runtime parsing of LilyPond source (`lily.ts`, `ly-grammar.ohm`) and the build-time SVG pipeline (`buildScores.mjs`, `postprocessSvg.mjs`, plus the `.ly` score sources). The runtime parser converts `spem.ly` into `notesByQuant`, `ranges`, and `frLocations` consumed by `MusicCanvas.ts`. The build scripts generate SVG scores from the same source using the system LilyPond binary.

## 2. File inventory

### packages/pwa/src/ts/lily.ts

- Purpose: Runtime Ohm.js parser for LilyPond source; builds note and range data structures.
- Encoding: UTF-8
- Consumption: Imported by `packages/pwa/index.ts` (initialisation), `MusicCanvas.ts` (rendering), `MusicControls.ts` (barCount), and test files.
- Last modified: 2026-06-10 (commit f047669e)

### packages/pwa/src/ohmjs/ly-grammar.ohm

- Purpose: Ohm grammar definition for the LilyPond subset used by Spem.
- Encoding: ASCII with CRLF line terminators
- Consumption: Compiled to `ly-grammar.ohm-bundle.js` via `npm run build:ohm`; consumed by `lily.ts`.
- Last modified: 2024 (commit b82f9a5)

### packages/scores/build/buildScores.mjs

- Purpose: CLI build script that invokes LilyPond to generate SVGs and runs post-processing.
- Encoding: UTF-8 with CRLF line terminators
- Consumption: Run manually or via CI (`scores-ci.yml`); invoked as `node build/buildScores.mjs` from `@spem/scores` package `build` script.
- Last modified: 2026-06-10 (commit 8641cda)

### packages/scores/build/postprocessSvg.mjs

- Purpose: Post-processes LilyPond-generated SVGs: adds `data-part` attributes, strips height/width, deduplicates paths.
- Encoding: UTF-8 with CRLF line terminators
- Consumption: Called by `buildScores.mjs` and test files; can be invoked directly as `node postprocessSvg.mjs <svg-file>`.
- Last modified: 2026-06-08

### packages/scores/src/**/*.ly

- Purpose: LilyPond score sources for the Hugh Keyte edition (active) and OUP edition (present but unused by the UI).
- Encoding: UTF-8
- Consumption: Processed by `buildScores.mjs` into SVGs under `packages/pwa/src/scores/`.
- Count: 41 `.ly` files, ~294 KB total.

## 3. Static errors

- None identified.

## 4. Cross-file inconsistencies

- CLI argument parsing differs between the two build scripts. `buildScores.mjs` uses a generic `parseArgs` helper that accepts `--key=value` and `--key value`. `postprocessSvg.mjs` uses a hand-rolled loop that only recognises `--spem` and `--words`. A shared parser would reduce drift.
- Main-module guards differ. `buildScores.mjs` checks `realpathSync(process.argv[1]) === realpathSync(__filename)`. `postprocessSvg.mjs` exports a reusable `isMainModule(argv1, importMetaUrl)` helper. Both are correct, but the inconsistency is unnecessary.
- `buildScores.mjs` does not pass an edition-specific `spem.ly` path when calling `postprocessSvg(svg)`. `postprocessSvg` therefore falls back to `DEFAULT_SPEM_PATH`, which is hardcoded to the Hugh Keyte edition. An explicit `--version OUP` build would classify SVG elements against the wrong source. See Refactor item 1.

## 5. LilyPond runtime parsing

The parser is stable. Key risks are documented in `tests-local/architecture-lily.md`:

- Grammar/semantic action drift in Duration parsing (tracked by [#170](https://github.com/wainwmr/spem-player/issues/170))
- Bundle staleness when grammar is modified but `build:ohm` is not re-run (tracked by [#287](https://github.com/wainwmr/spem-player/issues/287))
- `#(...)` lexification redundancy on `fraction` rule (Workbench Item [#65](https://github.com/wainwright1000/spem-tools/issues/65))

`lily.ts` has 98.82% statement coverage and 87.83% branch coverage. The uncovered branch (lines 123-124) is in `detectFalseRelations` and handles a note changing pitch during an active false-relation interval.

## Defects

None identified.

## 6. Tech Debt

1. `packages/scores/build/buildScores.mjs:209` — Pass an edition-specific `spem.ly` path to `postprocessSvg`, or reject/prevent `--version OUP` builds until the pipeline supports them. Currently `postprocessSvg` defaults to `packages/scores/src/Hugh Keyte/spem.ly`, so an OUP build would assign `data-part` attributes against the wrong source. RR-only: a real Q7 "easy-to-use-wrongly" footgun, but dormant — the OUP edition is present-but-unused, so the mis-classifying path is unreachable in normal use (not broken). Rides along until OUP builds are actually wired up; revisit then.

## 7. Investigations

Item [#408](https://github.com/wainwright1000/spem-tools/issues/408) — Investigate command injection risk in buildScores.mjs execSync

Item [#410](https://github.com/wainwright1000/spem-tools/issues/410) — Verify DEFAULT_SPEM_PATH cwd safety in postprocessSvg

Item [#420](https://github.com/wainwright1000/spem-tools/issues/420) — Investigate activeNotes quantization edge case in lily.ts detectFalseRelations

Item [#502](https://github.com/wainwright1000/spem-tools/issues/502) — Investigate semantics(result).parse() behavior on failed Ohm.js match in lily.ts

Item [#503](https://github.com/wainwright1000/spem-tools/issues/503) — Investigate fraction denominator handling in lily.ts LilyPond parser

Item [#504](https://github.com/wainwright1000/spem-tools/issues/504) — Verify fraction denominator fix regression guard in lily.ts

Item [#505](https://github.com/wainwright1000/spem-tools/issues/505) — Investigate lastNote and lastDuration closure state in lily.ts

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#170](https://github.com/wainwmr/spem-player/issues/170) — (closed — completed) Protect against grammar/switch divergence in Duration parsing
- [#519](https://github.com/wainwmr/spem-player/issues/519) — (closed — not_planned) compareVersions fails on pre-release LilyPond versions
- [#539](https://github.com/wainwmr/spem-player/issues/539) — (closed — completed) buildScores integration test: two Windows-only defects
- [#287](https://github.com/wainwmr/spem-player/issues/287) — (closed — completed) git-track grammar bundle artefacts
- [#568](https://github.com/wainwmr/spem-player/issues/568) — (Todo) Courtesy accidentals are silently dropped during LilyPond parsing
