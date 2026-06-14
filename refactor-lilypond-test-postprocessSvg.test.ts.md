- **Generated:** 2026-06-10 13:00 UTC
- **Updated:** 2026-06-10 13:00 UTC
- **Commit:** c0ceb75
- **Scope:** packages/scores/test/postprocessSvg.test.ts
- **Target file hash:** 08e9de3db33342fc3f6caa73645f600a2a6973e06e3b15fcd8a085f8ec145810

> **Note:** This report supersedes `wiki/refactor-postprocessSvg.test.ts.md`, which documented the Python/execSync version at `packages/pwa/src/test/postprocessSvg.test.ts`. The file was ported to JavaScript and moved to `packages/scores/test/postprocessSvg.test.ts` in PR #474.

## Summary

- Defects: 0
- Tech Debt: 3
- Investigations: 1
- False Positives: 0
- Dispositions: open 4, fixed 0, accepted 0, resolved 0
- Bugs filed: 0
- Audited: 2026-06-10

## File-level summary

`packages/scores/test/postprocessSvg.test.ts` (145 lines, 5.3 KB) tests `packages/scores/build/postprocessSvg.mjs`, a Node.js module that post-processes LilyPond-generated SVGs. It verifies anchor tag removal, `data-part` attribute injection, height/width stripping, and malformed href handling. The module is imported directly so v8 coverage instruments it.

## Code character

Minimal integration test with a single happy-path test and one edge-case test. The dominant risk is thin coverage: a 291-line build script with 5 functions is covered by only 2 tests, and the deduplication feature is completely untested.

No markers, no console output, no commented-out code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:**
  - `deduplicatePaths` is never exercised by the test suite.
  - `DEFAULT_SPEM_PATH` is relative to `process.cwd`; callers that invoke from a different directory will resolve the wrong path.
- **Placeholder:** None.

## Test coverage

- **File:** `packages/scores/test/postprocessSvg.test.ts`
- **Status:** 2 tests pass.

Coverage of `postprocessSvg.mjs` is partial:

- `postprocessSvg` (happy path): exercised
- `postprocessSvg` (malformed href): exercised
- `parseVariables`: exercised indirectly
- `findPartIndex`: exercised indirectly
- `deduplicatePaths`: not exercised
- `nonTransformAttrs`: not exercised
- CLI `main`: not exercised

**Must test:**

- `deduplicatePaths` with repeated paths (the feature exists but has no test).
- `postprocessSvg` with no anchor tags (noop case).
- Default `wordsLyPath` resolution when the third argument is omitted.
- Error handling when source files are missing or malformed.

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

### 1. `deduplicatePaths` is completely untested `open`

**Location:** `packages/scores/build/postprocessSvg.mjs`, lines 95-161.

The test SVGs contain unique paths, so `deduplicatePaths` never triggers. A regression in deduplication logic (for example, incorrect `use` transform copying or `defs` insertion) would not be caught.

**Probe evidence (2026-06-10):**

Four probes were run against the `deduplicatePaths` implementation:

- Basic deduplication: PASS. Identical paths are replaced with `use` elements; a `defs` block is created.
- Transform preservation: PASS. Distinct transforms are copied to the `use` elements.
- Attribute collision guard: PASS. Paths with the same `d` but different non-transform attributes are left unchanged.
- Existing `defs`: FAIL. `deduplicatePaths` inserts a new `defs` before `svgElem.firstChild` without checking whether a `defs` already exists. The SVG ends up with two `defs` blocks.

The duplicate-`defs` edge case is benign in the current pipeline (LilyPond SVGs do not emit `defs`), but it is a correctness gap if the function is ever used on SVGs that already contain one.

**Recommended fix:** add a test that supplies an SVG with at least two identical `d` attributes and matching non-transform attributes, then assert that the output contains `use href` and a `defs` block. Consider reusing an existing `defs` element if present.

### 2. Test coverage is thin `open`

**Location:** `packages/scores/test/postprocessSvg.test.ts`, lines 6-145.

Two tests cover the success case and one malformed-href edge case. There is no coverage for missing files, empty SVGs, SVGs without anchor tags, or default path resolution.

**Recommended fix:** add tests for:

- Missing `wordsLyPath` argument (verifies default path resolution).
- SVG with no anchor tags (verifies noop behaviour).
- Missing source file (verifies error handling).

### 3. Excessive test timeout `open`

**Location:** `packages/scores/test/postprocessSvg.test.ts`, line 97.

The happy-path test specifies a 15000 ms timeout. Local runs complete in ~50 ms. The timeout was bumped historically for CI slowness but is now excessive and masks genuine hangs.

**Recommended fix:** reduce to 5000 ms or remove the explicit timeout and rely on the global Vitest timeout.

## Investigations

### I1. `DEFAULT_SPEM_PATH` is relative to process cwd `open`

**Location:** `packages/scores/build/postprocessSvg.mjs`, line 18.

`DEFAULT_SPEM_PATH` is `"packages/scores/src/Hugh Keyte/spem.ly"`. `buildScores.mjs` calls `postprocessSvg(svg)` with one argument, so the default is used. If `buildScores.mjs` is invoked from a directory other than the project root, the relative path resolves incorrectly.

Item [#410](https://github.com/wainwright1000/spem-tools/issues/410) — Verify DEFAULT_SPEM_PATH cwd safety in postprocessSvg.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#300](https://github.com/wainwmr/spem-player/issues/300) — (closed — not_planned) build: postprocessSvg.py hard-coded to Hugh Keyte, silently fails for OUP scores.
- [#301](https://github.com/wainwmr/spem-player/issues/301) — (closed — completed) build: invalid escape sequence in postprocessSvg.py docstring triggers SyntaxWarning.
- [#302](https://github.com/wainwmr/spem-player/issues/302) — (closed — completed) build: buildScores.mjs uses hardcoded python3, breaking on Windows.
- Item [#135](https://github.com/wainwright1000/spem-tools/issues/135) — (closed — completed) Default words path in postprocessSvg.py contains a space — may break on some platforms.
