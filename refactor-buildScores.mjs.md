- **Generated:** 2026-06-10 09:40 UTC
- **Updated:** 2026-06-10 09:40 UTC
- **Commit:** c2b5e59
- **Scope:** lilypond/build/buildScores.mjs
- **Target file hash:** 664e5fce8f2d16b2645467b5f7fb09d518b493b3088c9d54e5508842b4802d4f

## Summary

- Refactor items: 0
- Investigation items: 1
- Bugs filed: 2
- Audited: 2026-06-10

## 1. File-level summary

`lilypond/build/buildScores.mjs` is the LilyPond-to-SVG build script. It loops over `.ly` source files, invokes `lilypond --svg`, and post-processes each output via `lilypond/build/postprocessSvg.mjs`. It supports selective builds by `--notation`, `--version`, and `--choir`. Rebuild decisions are mtime-based: an SVG is rebuilt when the max mtime of its `.ly` dependencies or the postprocessor script exceeds the SVG's mtime.

Consumption paths:

- `npm run build:scores` (local development)
- `.github/workflows/lilypond.yml` (CI)
- Vitest integration tests (`lilypond/test/buildScores.integration.test.ts`)

## 2. Code character

Small, procedural Node.js script (255 lines, 8.4 KB). Six pure functions (`parseArgs`, `validateOptions`, `parseLilypondVersion`, `compareVersions`, `checkLilypond`, `maxLyMtimeFor`, `needsRebuild`, `buildPattern`) plus two effectful ones (`buildScore`, `main`). The style is defensive: early exits on missing LilyPond, stale version, or invalid flags. Comments explain the mtime over-approximation strategy. CRLF line endings.

## 3. Markers and attack vectors

- `#318` comment at line 184 (mkdir before lilypond — already resolved).
- `execSync` at line 186 interpolates `outDir` and `ly` into a shell command without escaping or array-form invocation.
- No SIGINT/SIGTERM handler; an interrupted lilypond run may leave a partial SVG.

## 4. Test coverage

Unit tests (`lilypond/test/buildScores.test.ts`): 15.47% statements, 10.76% branches, 15% functions, 12.08% lines. Covers only `parseArgs` and `buildPattern`.

Integration tests (`lilypond/test/buildScores.integration.test.ts`): 15 tests, 14 pass, 1 fails on Windows. Covers full build cycle, mtime caching, notation isolation, directory creation, version checking, error handling, and postprocessor mtime invalidation. Core logic (`maxLyMtimeFor`, `needsRebuild`, `checkLilypond`, `compareVersions`) is exercised only through integration tests, not unit tests.

Untested branches (unit perspective):

- `validateOptions` with each flag type — Must
- `checkLilypond` with missing, old, and pre-release versions — Must
- `compareVersions` with unequal-length version strings — Should
- `maxLyMtimeFor` with empty glob results — Should
- `needsRebuild` with missing SVG and postprocessor-mtime trigger — Should

## 5. Call frequency

Invoked manually during development and automatically in CI when `lilypond/src/` or `lilypond/build/` changes. Not a hot path at runtime.

## 6. Static analysis findings

1. **compareVersions NaN on pre-release** (line 80-90). `Number("0-rc1")` yields `NaN`; `NaN < num` and `NaN > num` are both false, so the function returns `0` (equal) instead of `-1` (less than). A pre-release LilyPond version incorrectly passes the minimum-version check. Already tracked: [#519](https://github.com/wainwmr/spem-player/issues/519).

2. **Command string interpolation in execSync** (line 186). `execSync(\`lilypond --svg -o "${outDir}/" "${ly}"\`)` uses a template string. While `ly` comes from `globSync` (safe), `outDir` contains `version` and `notation` which are user-controlled CLI flags. `validateOptions` only checks they are not bare booleans; it does not whitelist values or escape shell metacharacters.

3. **Unused parameter in checkLilypond** (line 92). The `version` parameter is passed but never referenced inside the function. The caller passes the score edition name (`"Hugh Keyte"` or `"OUP"`) where a LilyPond version string was probably intended. Currently harmless because the parameter is ignored.

4. **Failing integration test on Windows** (line 616-680 of `buildScores.integration.test.ts`). The test creates a failing fake lilypond as a Unix shell script only; on Windows the PATH lookup falls through to the original `lilypond.bat`, which succeeds, causing the assertion `expect(result2.status).not.toBe(0)` to fail.

5. **Entry-point guard can throw ENOENT at module scope** (line 249-250). `realpathSync(process.argv[1])` runs unguarded at module evaluation; any context that imports this module while `argv[1]` is truthy but not an existing path (preload via `--import`, embedders, wrappers rewriting argv) crashes the importer with an unhandled ENOENT. Same exposure was fixed in `postprocessSvg.mjs` by #555's exported `isMainModule()` (ENOENT caught as not-main, other errors rethrown); reuse it here rather than duplicating the pattern.

## 7. Refactor items

None identified.

## 8. Investigation items

1. Item [#408](https://github.com/wainwright1000/spem-tools/issues/408) — Investigate command injection risk in buildScores.mjs execSync. Verify whether untrusted input can reach `--version` or `--notation`, and whether `execSync` should be switched to array-form invocation or `validateOptions` should whitelist allowed values.

## 9. Already tracked

- [#519](https://github.com/wainwmr/spem-player/issues/519) — compareVersions fails on pre-release LilyPond versions. (Todo)
- [#521](https://github.com/wainwmr/spem-player/issues/521) — (closed — duplicate) Partial SVG not cleaned up on LilyPond build failure. (Todo)
