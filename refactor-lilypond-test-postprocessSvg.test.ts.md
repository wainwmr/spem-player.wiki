- **Generated:** 2026-06-10 13:00 UTC
- **Updated:** 2026-06-17
- **Commit:** c0ceb75
- **Scope:** packages/scores/test/postprocessSvg.test.ts
- **Target file hash:** 08e9de3db33342fc3f6caa73645f600a2a6973e06e3b15fcd8a085f8ec145810

> **Note:** This report supersedes `wiki/refactor-postprocessSvg.test.ts.md`, which documented the Python/execSync version at `packages/pwa/src/test/postprocessSvg.test.ts`. The file was ported to JavaScript and moved to `packages/scores/test/postprocessSvg.test.ts` in PR #474.

## Summary

- Defects: 0
- Tech Debt: 2
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-17
- BT-v2 reclassified: 2026-06-17

## File-level summary

`packages/scores/test/postprocessSvg.test.ts` (145 lines, 5.3 KB) tests `packages/scores/build/postprocessSvg.mjs`, a Node.js module that post-processes LilyPond-generated SVGs. It verifies anchor tag removal, `data-part` attribute injection, height/width stripping, and malformed href handling. The module is imported directly so v8 coverage instruments it.

## Code character

Minimal integration test with a single happy-path test and one edge-case test. This file holds only 2 tests, but the tested module is no longer thinly covered: dedup, the CLI / `isMainModule` entry point and spawn paths moved to sibling test files (see Test coverage and Resolved). (BT-v2 2026-06-17.)

No markers, no console output, no commented-out code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None current. (BT-v2 2026-06-17: two former markers closed — `deduplicatePaths` is now exercised by `postprocessSvgDedup.test.ts`; `DEFAULT_SPEM_PATH` is module-relative and cwd-safe. See Resolved / False Positives.)
- **Placeholder:** None.

## Test coverage

- **File:** `packages/scores/test/postprocessSvg.test.ts`
- **Status:** 2 tests pass.

Coverage of `postprocessSvg.mjs` is partial:

- `postprocessSvg` (happy path): exercised
- `postprocessSvg` (malformed href): exercised
- `parseVariables`: exercised indirectly
- `findPartIndex`: exercised indirectly
- `deduplicatePaths`: exercised by `postprocessSvgDedup.test.ts` (8 tests) — BT-v2 2026-06-17
- `nonTransformAttrs`: exercised indirectly via `deduplicatePaths`
- CLI `main` / `isMainModule`: exercised by `postprocessSvg.cli.integration.test.ts` (12 tests) — BT-v2 2026-06-17

**Must test (residual after BT-v2):**

- `postprocessSvg` with no anchor tags (noop case).
- Default `wordsLyPath` resolution when the third argument is omitted.

**Should test:**

- SVG with only words anchors or only note anchors.
- `findPartIndex` boundary: line numbers outside all ranges.
- Both `xlink:href` and plain `href` attribute handling.

**Skip:**

- Exact regex matching of LilyPond variables — validated implicitly by the happy path.

## Call frequency

- Test file executed once per `npm run test` or `npm run coverage` invocation.
- `postprocessSvg.mjs` is imported and called by `buildScores.mjs` after LilyPond generates each SVG.
- Called once per SVG file: 8 choirs x 5 parts x 2 notations (modern/early) x 2 editions (Hugh Keyte/OUP) = up to 160 invocations per full build.
- The script is also callable manually via `node packages/scores/build/postprocessSvg.mjs <svg-file> [--spem <path>] [--words <path>]`.

## Static analysis findings

None.

## Defects

None identified.

## Tech Debt

**BT-v2 reclassification 2026-06-17.** Re-judged against current source. This is a
test / contributor-facing file, so a real-and-broken finding here would be a
**Tooling bug**, not a Bug; neither remaining item is broken. **Two findings moved
out:** old TD1 (`deduplicatePaths` untested) is now **Resolved** — the function is
covered by `packages/scores/test/postprocessSvgDedup.test.ts` (8 tests: `defs`
creation, `use`-element references, transform preservation, attr-collision guard,
no-duplicate no-op); and old Investigation I1 (`DEFAULT_SPEM_PATH` cwd safety) is a
**False Positive** — the constant is module-relative (`join(__dirname, "..", ...)`),
cwd-safe (Item #410). The two below stay RR-only Tech Debt.

### 1. Coverage held in this file is thin (residual)

**Location:** `packages/scores/test/postprocessSvg.test.ts` (2 tests).

This file still holds only the happy-path and one malformed-href test. **BT-v2:**
RR-only, and substantially mitigated — module-level coverage of `postprocessSvg.mjs`
is no longer thin: it is exercised by three test files (this one plus
`postprocessSvgDedup.test.ts` and `postprocessSvg.cli.integration.test.ts`, ~22
tests), covering dedup, the CLI / `isMainModule` entry point, and missing-file /
unknown-option spawn paths. Residual gaps (only-words / only-notes anchors,
`findPartIndex` out-of-range) ride along RR-only; Q7 maintainability, no ticket.

### 2. Excessive test timeout (line 97)

**Location:** `packages/scores/test/postprocessSvg.test.ts`, line 97 (`}, 15000);`).

The happy-path test still specifies a 15000 ms timeout; local runs complete in
~50 ms. A too-loose timeout masks a genuine hang. **BT-v2:** RR-only — real, not
broken (the test passes); Q7 maintainability (tighten to ~5000 ms or rely on the
global Vitest timeout), trivial, no ticket.

## Investigations

None. (Former I1 — `DEFAULT_SPEM_PATH` cwd safety — resolved as a False Positive; see below.)

## False Positives

1. **`DEFAULT_SPEM_PATH` is relative to `process.cwd`** (was Investigation I1). **False Positive (BT-v2 2026-06-17; Item [#410](https://github.com/wainwright1000/spem-tools/issues/410), resolved 2026-06-15).** The report's premise rested on the old `"packages/scores/src/Hugh Keyte/spem.ly"` string. Current source resolves it module-relative — `join(__dirname, "..", "src", "Hugh Keyte", "spem.ly")`, where `__dirname` derives from `import.meta.url` — so it is independent of `process.cwd`. Verified cwd-safe by CLI runs from two directories and the unit tests.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- **`deduplicatePaths` coverage gap** (was Tech Debt 1) — **Resolved 2026-06-17**: now covered by `packages/scores/test/postprocessSvgDedup.test.ts` (8 tests). The benign existing-`defs` edge case (a new `<defs>` inserted without checking for one) lives in `postprocessSvg.mjs` and is unreachable in the pipeline (LilyPond emits no `defs`); cross-referenced in `refactor-postprocessSvg.mjs.md`.
- Item [#410](https://github.com/wainwright1000/spem-tools/issues/410) — (resolved 2026-06-15) Verify DEFAULT_SPEM_PATH cwd safety — false positive (module-relative, cwd-safe).
- [#300](https://github.com/wainwmr/spem-player/issues/300) — (closed — not_planned) build: postprocessSvg.py hard-coded to Hugh Keyte, silently fails for OUP scores.
- [#301](https://github.com/wainwmr/spem-player/issues/301) — (closed — completed) build: invalid escape sequence in postprocessSvg.py docstring triggers SyntaxWarning.
- [#302](https://github.com/wainwmr/spem-player/issues/302) — (closed — completed) build: buildScores.mjs uses hardcoded python3, breaking on Windows.
- Item [#135](https://github.com/wainwright1000/spem-tools/issues/135) — (closed — completed) Default words path in postprocessSvg.py contains a space — may break on some platforms.
