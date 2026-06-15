- **Generated:** 2026-06-10 09:40 UTC
- **Updated:** 2026-06-15
- **Commit:** 96cfce4
- **Scope:** packages/scores/build/buildScores.mjs
- **Target file hash:** 4228aed5e079ebd71f14442f5532425a367b25386dcc26c6d3616b68eae877fa

## Summary

- Defects: 1
- Tech Debt: 1
- Investigations: 1
- False Positives: 0
- Dispositions: open 1, fixed 1, accepted 0, resolved 1
- Bugs filed: 3
- Audited: 2026-06-10

## 1. File-level summary

`packages/scores/build/buildScores.mjs` is the LilyPond-to-SVG build script. It loops over `.ly` source files, invokes `lilypond --svg`, and post-processes each output via `packages/scores/build/postprocessSvg.mjs`. It supports selective builds by `--notation`, `--version`, and `--choir`. Rebuild decisions are mtime-based: an SVG is rebuilt when the max mtime of its `.ly` dependencies or the postprocessor script exceeds the SVG's mtime. LilyPond is invoked via `execFileSync` (no shell); the binary defaults to `lilypond` and can be overridden with the `LILYPOND_CMD` env var (a JSON array, `[binary, ...prefixArgs]`).

Consumption paths:

- `npm run build:scores` (local development)
- `.github/workflows/lilypond.yml` (CI)
- Vitest integration tests (`packages/scores/test/buildScores.integration.test.ts`)

## 2. Code character

Small, procedural Node.js script (255 lines, 8.4 KB). Six pure functions (`parseArgs`, `validateOptions`, `parseLilypondVersion`, `compareVersions`, `checkLilypond`, `maxLyMtimeFor`, `needsRebuild`, `buildPattern`) plus two effectful ones (`buildScore`, `main`). The style is defensive: early exits on missing LilyPond, stale version, or invalid flags. Comments explain the mtime over-approximation strategy. CRLF line endings.

## 3. Markers and attack vectors

- `#318` comment at line 184 (mkdir before lilypond — already resolved).
- Shell invocation hardened in [#624](https://github.com/wainwmr/spem-player/issues/624): the build now uses `execFileSync` (no shell, array-form arguments) plus a `--version`/`--notation` value whitelist, replacing the old `execSync` string interpolation of `outDir` and `ly`.
- No SIGINT/SIGTERM handler; an interrupted lilypond run may leave a partial SVG.

## 4. Test coverage

Unit tests (`packages/scores/test/buildScores.test.ts`): 15.47% statements, 10.76% branches, 15% functions, 12.08% lines. Covers only `parseArgs` and `buildPattern`.

Integration tests (`packages/scores/test/buildScores.integration.test.ts`): full build cycle, mtime caching, notation isolation, directory creation, version checking, error handling, and postprocessor mtime invalidation. The Windows-only failure (and a flaky timeout) were **fixed in [#539](https://github.com/wainwmr/spem-player/issues/539)** (merged 7fe3191 / PR #550); the suite is now green on both platforms — see finding 4. Core logic (`maxLyMtimeFor`, `needsRebuild`, `checkLilypond`, `compareVersions`) is exercised only through integration tests, not unit tests.

Untested branches (unit perspective):

- `validateOptions` with each flag type — Must
- `checkLilypond` with missing, old, and pre-release versions — Must
- `compareVersions` with unequal-length version strings — Should
- `maxLyMtimeFor` with empty glob results — Should
- `needsRebuild` with missing SVG and postprocessor-mtime trigger — Should

## 5. Call frequency

Invoked manually during development and automatically in CI when `packages/scores/src/` or `packages/scores/build/` changes. Not a hot path at runtime.

## 6. Static analysis findings

1. **compareVersions NaN on pre-release** (line 80-90). `Number("0-rc1")` yields `NaN`; `NaN < num` and `NaN > num` are both false, so the function returns `0` (equal) instead of `-1` (less than). A pre-release LilyPond version incorrectly passes the minimum-version check. Already tracked: [#519](https://github.com/wainwmr/spem-player/issues/519).

2. **Command string interpolation in execSync — fixed in [#624](https://github.com/wainwmr/spem-player/issues/624)** (was line 186). `execSync(\`lilypond --svg -o "${outDir}/" "${ly}"\`)` uses a template string. While `ly` comes from `globSync` (safe), `outDir` contains `version` and `notation` which are user-controlled CLI flags. `validateOptions` only checks they are not bare booleans; it does not whitelist values or escape shell metacharacters.

3. **Unused parameter in checkLilypond** (line 92). The `version` parameter is passed but never referenced inside the function. The caller passes the score edition name (`"Hugh Keyte"` or `"OUP"`) where a LilyPond version string was probably intended. Currently harmless because the parameter is ignored.

4. **Failing integration test on Windows** (line 616-680 of `buildScores.integration.test.ts`). The test creates a failing fake lilypond as a Unix shell script only; on Windows the PATH lookup falls through to the original `lilypond.bat`, which succeeds, causing the assertion `expect(result2.status).not.toBe(0)` to fail. **Fixed in [#539](https://github.com/wainwmr/spem-player/issues/539)** (merged 7fe3191 / PR #550): the failure fake is single-sourced through `_fake_lilypond.js` for both platforms, the `chmod` rethrow is platform-guarded at both sites, stderr provenance is pinned, and all spawn-heavy tests (including OUP) run at a 60s timeout. Cross-references from the verification: [#548](https://github.com/wainwmr/spem-player/issues/548) (`test:lilypond` glob broken on Windows — fixed in #548, PR #597: `test:lilypond` now uses a vitest substring filter, not a shell glob) and [#549](https://github.com/wainwmr/spem-player/issues/549) (`checkLilypond` discards error evidence — fixed, see finding 6).

5. **Entry-point guard can throw ENOENT at module scope** (line 249-250). `realpathSync(process.argv[1])` runs unguarded at module evaluation; any context that imports this module while `argv[1]` is truthy but not an existing path (preload via `--import`, embedders, wrappers rewriting argv) crashes the importer with an unhandled ENOENT. Same exposure was fixed in `postprocessSvg.mjs` by #555's exported `isMainModule()` (ENOENT caught as not-main, other errors rethrown); reuse it here rather than duplicating the pattern.

6. **checkLilypond now surfaces error evidence** (probe/version path). **Fixed in [#549](https://github.com/wainwmr/spem-player/issues/549)** (merged f5cdca7): on probe failure `checkLilypond` now reports `error.message` plus a status/signal line, and echoes raw stdout when the version banner cannot be parsed — previously all failure evidence was discarded.

## Defects

1. **Command injection via `execSync` string interpolation** (was line 200). `buildScore` interpolated user-controlled `version` and `notation` values into a shell command. **Fixed in [#624](https://github.com/wainwmr/spem-player/issues/624):** `execSync` replaced with `execFileSync` (no shell, array-form), plus a `--version`/`--notation` value whitelist. `fixed`

## 7. Tech Debt

1. **`error.stdout` not printed in the catch path** (Vera gate finding 549-08, deferred). Node appends only stderr to `error.message`, so a wrapper that emits its diagnostic on stdout produces no evidence beyond the status line. Cheap fix: print `error.stdout` when non-empty. Testing it honestly needs a dual-platform (`.bat` + `.sh`) stdout-emitting fail-fake. Refactor bucket — no ticket. `open`

## 8. Investigations

1. Item [#408](https://github.com/wainwright1000/spem-tools/issues/408) — Investigate command injection risk in buildScores.mjs execSync. Verify whether untrusted input can reach `--version` or `--notation`, and whether `execSync` should be switched to array-form invocation or `validateOptions` should whitelist allowed values. `resolved`
   - **Resolved 2026-06-15:** `isitabug(packages/scores/build/buildScores.mjs:200): new-ticket — filed Ticket [#624](https://github.com/wainwmr/spem-player/issues/624) (tooling bug).`

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#519](https://github.com/wainwmr/spem-player/issues/519) — (closed — not_planned) compareVersions fails on pre-release LilyPond versions. (Todo)
- [#521](https://github.com/wainwmr/spem-player/issues/521) — (closed — duplicate) Partial SVG not cleaned up on LilyPond build failure. (Todo)
- [#539](https://github.com/wainwmr/spem-player/issues/539) — (closed — completed) buildScores integration test: two Windows-only defects (merged 7fe3191 / PR #550; finding 4).
- [#549](https://github.com/wainwmr/spem-player/issues/549) — (closed — completed) checkLilypond discards error evidence (merged f5cdca7; finding 6).
- [#548](https://github.com/wainwmr/spem-player/issues/548) — (closed — completed) test:lilypond script finds no test files on Windows (unquoted glob; fixed in #548, PR #597 — vitest substring filter) — found during #539 verification.
- [#624](https://github.com/wainwmr/spem-player/issues/624) — (closed — completed) Command injection via execSync (fixed: execFileSync array-form + value whitelist; PR #629).
