- **Generated:** 2026-06-13 21:48 UTC
- **Updated:** 2026-07-13 (post-merge [#760](https://github.com/wainwmr/spem-player/issues/760), merge d2fd7d3; Item [#1215](https://github.com/wainwright1000/spem-tools/issues/1215): Tech Debt item 3 (parseVariables memo) Resolved)
- **Commit:** c2ad87f
- **Scope:** packages/scores/src/**/*.ly (current `group-lilypond` treatment). The historical broad scope (lily.ts, ly-grammar.ohm, buildScores.mjs, postprocessSvg.mjs) is now split into per-file reports — refactor-lily.ts.md, refactor-buildScores.mjs.md, refactor-lilypond-test-postprocessSvg.test.ts.md — which own those files; this report focuses on the `.ly` sources.

## Summary

- Defects: 0
- Tech Debt: 2
- Investigations: 1
- False Positives: 4
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23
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
- `buildScores.mjs` does not pass an edition-specific `spem.ly` path when calling `postprocessSvg(svg)`. `postprocessSvg` therefore falls back to `DEFAULT_SPEM_PATH`, which is hardcoded to the Hugh Keyte edition. An explicit `--version OUP` build would classify SVG elements against the wrong source. See Tech Debt item 1.
- **`\shiftFirstNote` applied inconsistently across Hugh Keyte modern choirs (2026-06-23).** Only `Hugh Keyte/modern/Choir I A.ly` applies `\shiftFirstNote` (to all 5 voices); the other 7 modern choirs apply it to none, although every Hugh Keyte *early* choir does. It nudges the first note column 2 units right, so the first-note position is inconsistent across the modern choir SVGs (same class as the #219 wiggle). Whether the 7 non-shifted choirs are defective or Choir I A is a cosmetic outlier needs rendered-output evidence — tracked as an Investigation (§ Investigations, Item #1056).
- **`\pointAndClickOff` in both OUP layouts (2026-06-23).** Both OUP `layout.ly` files disable point-and-click; both Hugh Keyte layouts enable it. `postprocessSvg.mjs` relies on point-and-click anchors to assign `data-part`, so OUP SVGs would carry none. Dormant (OUP unused). See Tech Debt item 2.
- **Benign cosmetic variations (False Positives, not drift):** within `Hugh Keyte/early/Choir I A.ly`, `\addlyrics { … }` braced (Soprano) vs bare (other voices); `\time 4/2` placed inline in modern choir files vs in the early `layout.ly` `\Score` context; trailing whitespace on some `\version`/`\clef` lines; OUP modern Baritone clef `bass` vs Hugh Keyte `treble_8` (cross-edition editorial difference). All valid LilyPond and recorded so they are not re-flagged. Within each edition/notation the 8 choirs are otherwise structurally identical; all `\notes*`/`\words*` references resolve (no missing/duplicate/orphan variables).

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

2. `packages/scores/src/OUP/{early,modern}/layout.ly` — Both OUP layouts use `\pointAndClickOff`, whereas the post-processing pipeline (`postprocessSvg.mjs` step 1) parses point-and-click anchor `href`s to assign `data-part`. An OUP build would therefore produce SVGs with no anchors and no part attribution. RR-only: a real Q7 footgun, dormant (OUP present-but-unused, unreachable in normal use). A second OUP-build hazard alongside item 1; revisit them together if/when OUP builds are wired up.

3. `packages/scores/build/postprocessSvg.mjs:183-184` — `parseVariables` re-reads and re-scans `spem.ly` (4,335 lines) and `spem words.ly` (2,730 lines) on every call: 16 identical-argument calls per full build. RR-only: real repeated work, trivially memoisable (module-level cache keyed on path), but a few hundred milliseconds against multi-minute renders — below the ticket bar (Q5 fails perceptibility alone). Natural ride-along for Ticket [#760](https://github.com/wainwmr/spem-player/issues/760)'s pipeline split. spem-performance repass, 2026-07-04. *(Resolved 2026-07-13 by #760, merge d2fd7d3: results are now memoised, keyed on path + pattern + mtime (`postprocessSvg.mjs:43`), and the built part map is frozen (`:73`).)*

## 7. Investigations

Item [#1056](https://github.com/wainwright1000/spem-tools/issues/1056) — Investigate inconsistent `\shiftFirstNote` across Hugh Keyte modern choir scores (only Choir I A applies it). Filed 2026-06-23 (bug-hunt lilypond). Needs rendered-SVG / intent evidence to settle whether the 7 non-shifted modern choirs are defective (propagate the shift — a Bug) or Choir I A is a cosmetic outlier (remove it — tech debt / FP).

**Resolved 2026-06-23:** Tech Debt (RR-only). Question 2 (broken?): No. The inconsistency is real (grep: `\shiftFirstNote` ×5 in `modern/Choir I A.ly`, ×0 in the other 7 modern choirs; all 8 *early* choirs apply it; defined in `modern/layout.ly`), but it was reviewed previously and confirmed to produce no perceptible first-note defect — no actual issue. Fixing it re-renders every score (`expensive`) and is not worth it. Disposition: RR-only, no ticket; Item #1056 closed.

(The 7 earlier investigations — #408, #410, #420, #502, #503, #504, #505 — are all closed; rolled to Resolved below. They covered lily.ts and the build scripts, now owned by their own per-file reports.)

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#170](https://github.com/wainwmr/spem-player/issues/170) — (closed — completed) Protect against grammar/switch divergence in Duration parsing
- [#519](https://github.com/wainwmr/spem-player/issues/519) — (closed — not_planned) compareVersions fails on pre-release LilyPond versions
- [#539](https://github.com/wainwmr/spem-player/issues/539) — (closed — completed) buildScores integration test: two Windows-only defects
- [#287](https://github.com/wainwmr/spem-player/issues/287) — (closed — completed) git-track grammar bundle artefacts
- [#568](https://github.com/wainwmr/spem-player/issues/568) — (closed — not_planned) Courtesy accidentals are silently dropped during LilyPond parsing
- Item [#408](https://github.com/wainwright1000/spem-tools/issues/408) — (closed — completed) Command injection risk in buildScores.mjs execSync
- Item [#410](https://github.com/wainwright1000/spem-tools/issues/410) — (closed — completed) DEFAULT_SPEM_PATH cwd safety in postprocessSvg
- Item [#420](https://github.com/wainwright1000/spem-tools/issues/420) — (closed — completed) activeNotes quantization edge case in lily.ts detectFalseRelations
- Item [#502](https://github.com/wainwright1000/spem-tools/issues/502) — (closed — completed) semantics(result).parse() on failed Ohm.js match in lily.ts
- Item [#503](https://github.com/wainwright1000/spem-tools/issues/503) — (closed — completed) fraction denominator handling in lily.ts
- Item [#504](https://github.com/wainwright1000/spem-tools/issues/504) — (closed — completed) fraction denominator fix regression guard in lily.ts
- Item [#505](https://github.com/wainwright1000/spem-tools/issues/505) — (closed — completed) lastNote and lastDuration closure state in lily.ts
