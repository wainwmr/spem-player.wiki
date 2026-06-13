- **Generated:** 2026-05-19 08:06 UTC
- **Updated:** 2026-05-19 08:06 UTC
- **Commit:** c0b846e
- **Scope:** packages/pwa/src/test/postprocessSvg.test.ts
- **Target file hash:** 43ac6faeb467ed6bfbb3e565c74e864511cf3b9401d06164c819eda6a47a5c67

> **Note:** The test originally invoked `build/postprocessSvg.py` via `execSync`. The script was ported to JavaScript in PR #336 and is now imported as `build/postprocessSvg.mjs`. This report retains historical findings about the Python version where relevant.

## File-level summary

`packages/pwa/src/test/postprocessSvg.test.ts` (100 lines) tests `build/postprocessSvg.mjs`, a Node.js module that post-processes LilyPond-generated SVGs. It verifies that anchor tags are removed, `data-part` attributes are added, and `height`/`width` are stripped from the root SVG element. The test imports the module directly and calls `postprocessSvg()` with a temporary copy of a Hugh Keyte score.

## Code character

Minimal integration test. One test, one happy path. The module is imported directly, so coverage tools instrument it. Dominant risks: hardcoded paths and single test case.

No markers, no console output, no commented-out code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Hardcoded `python3`:** The test invokes `python3` directly (line 27). This breaks on systems where Python is `python` only.
- **Single happy path:** Only one test case with all files present and well-formed.
- **SyntaxWarning:** The Python source triggers `SyntaxWarning: "\p" is an invalid escape sequence` (ticket #301).

## Test coverage

- **File:** `packages/pwa/src/test/postprocessSvg.test.ts`
- **Status:** 1 test passes.
- **Coverage of postprocessSvg.py:** 0% (statements, branches, functions, lines). The script runs as an external Python process via `execSync`; v8 does not instrument Python code.

**Must test:**

- Anchor tags are removed and children are preserved (not just absence of `<a`).
- `data-part` attributes are added for all five parts (0–4), not just 0 and 4.
- `height` and `width` are stripped from the root SVG.
- Default `words` path resolution when `--words` is omitted.
- Error handling when source files are missing or malformed.

**Should test:**

- SVGs with no anchor tags (noop case).
- `find_part_index` boundary: line numbers outside all ranges.
- Both `xlink:href` and `href` attribute handling.

**Skip:**

- Exact regex matching of LilyPond variables — validated implicitly by the happy path.

## Call frequency

- Test file executed once per `npm run test` or `npm run coverage` invocation.
- `postprocessSvg.mjs` is imported and called by `buildScores.mjs` after LilyPond generates each SVG.
- Called once per SVG file: 8 choirs × 5 parts × 2 notations (modern/early) × 2 editions (Hugh Keyte/OUP) = up to 160 invocations per full build.
- The script is also callable manually via `node build/postprocessSvg.mjs <svg-file> [--spem <path>] [--words <path>]`.

## Static analysis findings

**Tooling bug (already tracked):**

- `SyntaxWarning: "\p" is an invalid escape sequence` in the docstring on line 6 of `postprocessSvg.py` (ticket #301).

## Refactor items

### 1. Only one happy-path test

**Location:** Lines 25–49.

A single test covers the success case with all files present and well-formed. There is no coverage for missing files, empty SVGs, SVGs without anchor tags, or malformed LilyPond input.

**Recommended fix:** add tests for:

- Missing `--words` argument (verifies default path resolution).
- SVG with no anchor tags (verifies noop behaviour).
- Missing source file (verifies error handling).

### 2. `python3` is hardcoded in test invocation

**Location:** Line 27.

The test invokes `python3 build/postprocessSvg.py`. On Windows systems where Python is installed as `python`, this fails.

**Recommended fix:** use a cross-platform Python launcher (for example, `process.platform === 'win32' ? 'python' : 'python3'`) or detect the available executable at runtime.

### 3. Test only checks parts 0 and 4

**Location:** Lines 38–41.

The test asserts `data-part="0"` and `data-part="4"` exist. It does not verify parts 1, 2, or 3. If the regex fails to match one of the middle parts, the test still passes.

**Recommended fix:** add explicit assertions for `data-part="1"`, `"2"`, and `"3"`.

### 4. No test for anchor unwrapping

**Location:** Lines 33–35.

The test checks that `<a` and `</a>` are absent, but does not verify that the anchor's children were moved to the correct parent node. A bug that deleted children instead of moving them would pass.

**Recommended fix:** parse the output with an XML parser and verify the children exist under the expected parent.

### 5. No test for default `words` path

**Location:** `postprocessSvg.py`, lines 132–134.

When `--words` is omitted, the script defaults to `os.path.join(os.path.dirname(args.spem), "spem words.ly")`. The test always passes `--words` explicitly.

**Recommended fix:** add a test that omits `--words` and verifies the script resolves the default path correctly.

## Investigation items

### I1. Default `words` path contains a space

**Location:** `postprocessSvg.py`, line 134.

The default words path is `"spem words.ly"` (with a space). This is parsed correctly on Unix but may cause issues on Windows if the path is not properly quoted when passed to subprocess calls or shell scripts.

**Evidence needed:** verify whether `buildScores.mjs` or any shell script passes this path unquoted to `postprocessSvg.py`.

## Already tracked

- [#300](https://github.com/wainwmr/spem-player/issues/300) — (closed — not_planned) build: postprocessSvg.py hard-coded to Hugh Keyte, silently fails for OUP scores.
- [#301](https://github.com/wainwmr/spem-player/issues/301) — (closed — completed) build: invalid escape sequence in postprocessSvg.py docstring triggers SyntaxWarning.
- [#302](https://github.com/wainwmr/spem-player/issues/302) — (closed — completed) build: buildScores.mjs uses hardcoded python3, breaking on Windows.
- Item [#135](https://github.com/wainwright1000/spem-tools/issues/135) — (closed — completed) Default words path in postprocessSvg.py contains a space — may break on some platforms
