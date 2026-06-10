- **Generated:** 2026-06-09 18:00 UTC
- **Updated:** 2026-06-09
- **Commit:** `2f6aa2e`
- **Scope:** `build/buildScores.mjs`
- **Target file hash:** `cbdaff886a76f8b5ed0b30a71866dab299e36ea84d6b19faa0339f977f8a1ab0`

## Summary

- Refactor items: 0
- Investigation items: 0
- Bugs filed: 3
- Audited: 2026-06-09

## 1. File-level summary

Node.js ES module that drives the LilyPond-to-SVG build pipeline. Invoked via `npm run build:scores` or `npm run prebuild` (with `--skip-if-missing`). Parses CLI arguments, validates the LilyPond installation, computes `.ly` file mtimes to decide which SVGs need rebuilding, invokes LilyPond per choir/notation, and post-processes the output.

Consumption path: `package.json` scripts → `buildScores.mjs` → `postprocessSvg.mjs`.

## 2. Code character

Procedural script with a flat function structure. Heavy use of `process.exit` for error paths (8 calls). Shell command execution via `execSync` with `stdio: "inherit"`. File system operations use Node.js `fs` module. Comments explain the over-approximation mtime strategy and the canary-scope rationale.

Encoding: UTF-8 with CRLF line terminators.

## 3. Markers and attack vectors

- `compareVersions` (line 55): no input validation; non-numeric segments produce `NaN` and silently return `0`.

- `checkLilypond` skip-if-missing path (line 80): canary SVG path hardcoded to `modern` notation.

- `buildScore` LilyPond failure path (line 178): partial SVG is not cleaned up before exit.

- `execSync` shell interpolation (line 177): paths are trusted but come from `globSync` results.

## 4. Test coverage

- Unit: `src/test/buildScores.test.ts` — 6 tests covering `parseArgs` and `buildPattern`.

- Integration: `src/test/integration/buildScores.test.ts` — 12 tests covering end-to-end build, mtime caching, directory creation, skip-if-missing, version gating, postprocess failure cleanup, and notation isolation.

V8 coverage (statements/branches/functions/lines): 27.52% / 27.65% / 20% / 21.87%. The reported percentage is artificially low because integration tests spawn the script as a subprocess, which V8 does not instrument.

Untested branches (Must):

- `compareVersions` with malformed or pre-release inputs.
- `checkLilypond` skip-if-missing with only early-notation SVGs present.
- `buildScore` LilyPond failure leaving a partial SVG.

## 5. Call frequency

Invoked on every CI build (`prebuild` with `--skip-if-missing`) and on demand (`build:scores`). The mtime cache means repeated invocations are cheap when source files are unchanged.

## 6. Static analysis findings

None identified.

## 7. Refactor items

None identified.

## 8. Investigation items

None identified.

## 9. Already tracked

- [#519](https://github.com/wainwmr/spem-player/issues/519) — compareVersions fails on pre-release LilyPond versions (Todo)
- [#520](https://github.com/wainwmr/spem-player/issues/520) — skip-if-missing canary only checks modern notation (Todo)
- [#521](https://github.com/wainwmr/spem-player/issues/521) — Partial SVG not cleaned up on LilyPond build failure (Todo)
