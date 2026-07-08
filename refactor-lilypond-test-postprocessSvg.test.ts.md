- **Generated:** 2026-06-10 13:00 UTC
- **Updated:** 2026-06-23 16:13 UTC
- **Commit:** 3981fb2
- **Scope:** packages/scores/test/postprocessSvg.test.ts
- **Target file hash:** 08e9de3db33342fc3f6caa73645f600a2a6973e06e3b15fcd8a085f8ec145810
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

> **Note:** This report supersedes `wiki/refactor-postprocessSvg.test.ts.md`, which documented the Python/execSync version at `packages/pwa/src/test/postprocessSvg.test.ts`. The file was ported to JavaScript and moved to `packages/scores/test/postprocessSvg.test.ts` in PR #474.

## Summary

- Defects: 0
- Tech Debt: 6
- Investigations: 0
- False Positives: 2
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23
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

### 3. Happy-path fixture straddles classify + dedup without asserting the outcome

**Location:** `packages/scores/test/postprocessSvg.test.ts:72-97`.

The happy-path fixture's five `<path>` elements share identical `d="M0,0 L1,1"`, so `deduplicatePaths` is reached on every run, but the test asserts nothing about `<defs>`/`<use>`. The five paths survive precisely because classification sets a distinct `data-part` on each before dedup runs (`allSame` is then false, dedup skips). The fixture silently exercises two behaviours (classify-then-dedup-skip) while asserting one; a regression in the classify/dedup ordering or the `allSame` guard would change the outcome invisibly here. Surfaced 2026-06-23 by pr-test-analyzer (MEDIUM); verified by an out-of-band node probe (7 `data-part`, no `<defs>`/`<use>`). Dedup proper is covered by the sibling `postprocessSvgDedup.test.ts`. **BT-v2:** RR-only (Q7 Maintenance). Fix: give the happy-path paths distinct `d` values (so dedup is unambiguously a no-op here), or add an explicit dedup-outcome assertion.

### 4. Happy-path `data-part` assertions are bare substrings, not element-bound

**Location:** `packages/scores/test/postprocessSvg.test.ts:82, 85`.

Lines 82/85 assert `/data-part="0"/` and `/data-part="4"/` as bare substrings, not bound to the `<path>` element. A regression attaching `data-part` to the wrong element type in the happy path could still satisfy them. Line 138 (malformed test) already binds the assertion to `<text>`; line 92 partially compensates for the words side only. Surfaced 2026-06-23 by pr-test-analyzer (low). **BT-v2:** RR-only (Q7 Maintenance). Fix: tighten to `/<path[^>]*data-part="0"/` and `/<path[^>]*data-part="4"/`, mirroring line 138.

### 5. Height/width strip does not pin that `xmlns` survives

**Location:** `packages/scores/test/postprocessSvg.test.ts:95-96`.

The strip assertions confirm only that height/width are absent from the root `<svg>`; they do not confirm the two `xmlns` declarations survive. The module strips by `removeAttribute`, so an over-stripping regression (e.g. removing `xmlns`) would pass these tests yet produce a broken SVG. Surfaced 2026-06-23 by pr-test-analyzer (low). **BT-v2:** RR-only (Q7 Maintenance). Fix: add one positive assertion that `xmlns="http://www.w3.org/2000/svg"` survives.

### 6. Happy-path fixture hrefs are not production-shape

**Location:** `packages/scores/test/postprocessSvg.test.ts:42-62`.

The happy-path fixture uses bare `spem.ly:N:1:1` / `spem%20words.ly:N:1:1` hrefs; real LilyPond point-and-click emits `textedit:///spem.ly:N:c:x` scheme URIs (the malformed-href test at lines 102/105 correctly uses the real `textedit:///` form). The module classifies via `href.includes("spem.ly:")`, so both forms pass — but the happy path no longer represents production input shape. Surfaced 2026-06-23 by pr-test-analyzer (low, fixture realism). **BT-v2:** RR-only (Q7 Maintenance). Fix: align the happy-path fixture to the `textedit:///` form. (The optional 3rd-arg `wordsPath` default remains untested — see residual Must-test above; type-design also flagged the untyped `.mjs` import, acceptable for a non-shipped build script.)

## Investigations

None. (Former I1 — `DEFAULT_SPEM_PATH` cwd safety — resolved as a False Positive; see below.)

## False Positives

1. **`DEFAULT_SPEM_PATH` is relative to `process.cwd`** (was Investigation I1). **False Positive (BT-v2 2026-06-17; Item [#410](https://github.com/wainwright1000/spem-tools/issues/410), resolved 2026-06-15).** The report's premise rested on the old `"packages/scores/src/Hugh Keyte/spem.ly"` string. Current source resolves it module-relative — `join(__dirname, "..", "src", "Hugh Keyte", "spem.ly")`, where `__dirname` derives from `import.meta.url` — so it is independent of `process.cwd`. Verified cwd-safe by CLI runs from two directories and the unit tests.

2. **`postprocessSvg` classification is runtime-dependent (node vs vitest)** — **False Positive (2026-06-23).** A pr-test-analyzer pass claimed (MEDIUM-HIGH) that running the happy-path fixture under plain `node` yields zero `data-part` + full dedup, while vitest yields classified elements + no dedup, which would mean the test does not protect the production (node) build. Disproved by replicating the test's exact happy-path fixture under plain `node` (same version): output has 7 `data-part` attributes (paths 0-4 + 2 `<text>`), 0 anchors, no `<defs>`/`<use>` — identical to vitest. There is no node-vs-vitest divergence; the reviewer's "node->0" observation was a harness artifact (its ad-hoc invocation left the `parseVariables` maps empty -> no `data-part` -> identical paths -> dedup fired). The test is environment-robust and protects production. Recorded so it is not re-flagged.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- **`deduplicatePaths` coverage gap** (was Tech Debt 1) — **Resolved 2026-06-17**: now covered by `packages/scores/test/postprocessSvgDedup.test.ts` (8 tests). The benign existing-`defs` edge case (a new `<defs>` inserted without checking for one) lives in `postprocessSvg.mjs` and is unreachable in the pipeline (LilyPond emits no `defs`); cross-referenced in `refactor-postprocessSvg.mjs.md`.
- Item [#410](https://github.com/wainwright1000/spem-tools/issues/410) — (closed — completed) Verify DEFAULT_SPEM_PATH cwd safety — false positive (module-relative, cwd-safe).
- [#300](https://github.com/wainwmr/spem-player/issues/300) — (closed — not_planned) build: postprocessSvg.py hard-coded to Hugh Keyte, silently fails for OUP scores.
- [#301](https://github.com/wainwmr/spem-player/issues/301) — (closed — completed) build: invalid escape sequence in postprocessSvg.py docstring triggers SyntaxWarning.
- [#302](https://github.com/wainwmr/spem-player/issues/302) — (closed — completed) build: buildScores.mjs uses hardcoded python3, breaking on Windows.
- Item [#135](https://github.com/wainwright1000/spem-tools/issues/135) — (closed — completed) Default words path in postprocessSvg.py contains a space — may break on some platforms.
