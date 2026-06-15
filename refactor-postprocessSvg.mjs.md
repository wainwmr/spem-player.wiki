- **Generated:** 2026-06-13 14:15 UTC
- **Updated:** 2026-06-13 14:15 UTC
- **Commit:** `5fdc463`
- **Scope:** `packages/scores/build/postprocessSvg.mjs`
- **Target file hash:** `92f409f000b39ff8d7c0ad8fb68055701b062b5a4be562df3268e6620744553f`

## Summary

- Defects: 0
- Tech Debt: 18
- Investigations: 1
- False Positives: 1
- Dispositions: open 18, fixed 0, accepted 0, resolved 1
- Bugs filed: 0
- Audited: 2026-06-13

## File-level summary

`packages/scores/build/postprocessSvg.mjs` is a Node.js build script that post-processes LilyPond-generated SVG scores. It was ported from Python to JavaScript in PR #336 and moved into the `lilypond/` directory in PR #474. It is invoked by `packages/scores/build/buildScores.mjs` after each SVG generation and can also be run standalone.

The script:

1. Parses `spem.ly` and `spem words.ly` to map line numbers to voice parts.
2. Reads the SVG, finds `\pointAndClickOn` anchor tags, and determines which part each graphical element belongs to.
3. Adds `data-part="N"` attributes to child elements.
4. Unwraps anchor tags (moves children to parent, removes anchor).
5. Strips `height` and `width` from the root `<svg>` element.
6. Deduplicates repeated `<path>` shapes via `<defs>` and `<use>`.

Consumption path:

- `packages/scores/build/buildScores.mjs` → `import { postprocessSvg } from "./postprocessSvg.mjs"` (module import)
- Manual invocation: `node packages/scores/build/postprocessSvg.mjs <svg-file> [--spem <path>] [--words <path>]`

## Code character

The script is procedural and concise (328 lines). It uses `@xmldom/xmldom` for SVG DOM manipulation and hand-rolled regex for LilyPond parsing. The code handles both module import and CLI execution via an exported `isMainModule(argv1, importMetaUrl)` guard (extracted in #555). The CLI parser rejects unknown options and surplus positionals (exit 1), and `postprocessSvg.d.mts` declares the public API.

Emotional indicators: none. The code is straightforward but contains fragility points around regex assumptions, hardcoded paths, and DOM edge cases. The entry-point guard (formerly broken) was fixed in #555.

## Markers and attack vectors

No TODO / FIXME / HACK / BUG / ARGH markers found in this file.

Attack vectors identified from static analysis:

- Hardcoded relative path to `spem.ly` (line 19).
- No validation that input SVG or `.ly` files exist before parsing.
- `tagName === "svg"` may fail with namespace-prefixed SVG (line 247).
- `deduplicatePaths` creates a new `<defs>` even if one already exists (lines 131-132).
- No parse error handling for `DOMParser.parseFromString` (line 187).
- In-place file overwrite with no atomic write (line 260).
- Substring match for href detection is imprecise (lines 210, 215).
- `PART_INDICES` lookup is not validated (line 54).
- `main()` reads `process.argv` directly and is not unit-tested (lines 263-302).
- Windows anti-pattern scan flagged `fileURLToPath` and `Map` usage; both are false positives for this file.

## Test coverage

Three Vitest test files: `packages/scores/test/postprocessSvg.test.ts` (2 tests), `packages/scores/test/postprocessSvgDedup.test.ts` (8 tests), and `packages/scores/test/postprocessSvg.cli.integration.test.ts` (12 tests — 5 in-process `isMainModule` unit tests including the relative-`argv1` #555 discriminator; 7 spawn tests: repro smoke, usage, bare/flag-valued `--spem`/`--words`, unknown option, surplus positional).

Coverage: **79.39% statements, 62.06% branches, 88.88% functions, 79.19% lines**.

Untested branches:

- `wordsLyPath` default resolution when called with fewer than 3 arguments (line 174).
- Missing or malformed input files.
- OUP edition paths.
- Namespace-prefixed SVG.
- Existing `<defs>` element.
- Anchor tags whose `href` does not match expected patterns.
- Malformed percent-encoding in href (the happy path is tested; the catch branch is exercised by spawn tests but not counted by v8 coverage).
- `main()` CLI argument parsing and error paths (spawn tests run in a child process, so v8 coverage does not include them).

Categorisation:

- Must: missing-input error paths, malformed-href observability, parse error handling.
- Should: namespace handling (`localName`), XML declaration preservation, atomic file write, `PART_INDICES` validation, refactor `main()` for unit testing.
- Skip: integration tests requiring real LilyPond output.

## Call frequency

This script is invoked once per SVG file during `npm run build:scores`. With 16 choir files (8 choirs × 2 notations), it runs ~16 times per build. Call frequency is low — only when LilyPond sources change.

## Static analysis findings

No syntax errors. File encoding is UTF-8 with CRLF line terminators.

New issues:

- `parseVariables` does not verify that `PART_INDICES[partName]` is defined. If a future `.ly` file introduces a part name that matches the regex but is absent from `PART_INDICES`, `findPartIndex` returns `undefined`, which is then coerced to the string `"undefined"` and written as a `data-part` attribute.
- `main()` is tightly coupled to `process.argv` and is only exercised via spawn integration tests. Extracting argument parsing into a testable function would close the coverage gap and make CLI error paths unit-testable.
- Windows anti-pattern scan produced two false positives (see Refactor items 15 and 16).

## Defects

None identified.

## Tech Debt

1. ~~**Fix CLI entry point guard (line 289).** `open`
   Replace `new URL(process.argv[1], "file://")` with `pathToFileURL(process.argv[1])` so `main()` is reachable on Windows and with relative paths.~~ **Fixed in [#555](https://github.com/wainwmr/spem-player/issues/555)** (merged 2b675e6): the guard was extracted as an exported `isMainModule(argv1, importMetaUrl)` — ENOENT caught as not-main, other errors rethrown — and the `main()` CLI path is now reachable and covered.

2. ~~**Remove shebang (line 1).** `open`
   The `#!/usr/bin/env node` shebang causes Rolldown to fail when the file is imported as a module in tests. Fixed in PR [#360](https://github.com/wainwmr/spem-player/pull/360); shebang removed.~~

3. ~~**Protect `decodeURIComponent` (line 197).** `open`
   Wrap in `try/catch` to prevent `URIError` from crashing the build on malformed anchor hrefs. Fixed in PR [#401](https://github.com/wainwmr/spem-player/pull/401).~~

4. **Malformed-href catch block has no observability (line 198).** `open`
   The `catch` block silently sets `href = null` without logging or counting. A build that encounters malformed hrefs completes with no developer breadcrumb. Add `console.warn` with the malformed href value so developers can diagnose upstream data issues. Tracked as Item [#282](https://github.com/wainwright1000/spem-tools/issues/282) (closed).

5. **No input file validation.** `open`
   The script calls `readFileSync` without checking that files exist. Missing files raise unhandled exceptions with unhelpful stack traces.

6. **Linear search in `findPartIndex` (lines 64-70).** `open`
   Performs O(n) scan of `partMap` for every anchor tag. For scores with thousands of elements this is inefficient. Since `partMap` is sorted by start line, binary search would reduce to O(log n).

7. **Hardcoded default edition (line 20).** `open`
   `DEFAULT_SPEM_PATH` is resolved relative to the module directory (`join(__dirname, "..", "src", "Hugh Keyte", "spem.ly")`), so it is cwd-safe. It remains hardcoded to the Hugh Keyte edition; OUP support was previously declined in [#300](https://github.com/wainwmr/spem-player/issues/300) (closed as not_planned).

8. **No parse error handling (line 187).** `open`
   `DOMParser.parseFromString` returns a document even on parse failure, potentially containing a `<parsererror>` element. The code should verify that the root element is an `<svg>` before proceeding.

9. **Use `localName` instead of `tagName` for SVG root check (line 247).** `open`
   `svgElem.tagName === "svg"` fails if the SVG element has a namespace prefix (e.g., `<svg:svg>`). `@xmldom/xmldom` returns `localName: "svg"` regardless of prefix, so `svgElem.localName === "svg"` is the correct namespace-resilient check.

10. **Regex patterns assume single-line variable definitions (lines 177-180).** `open`
    `notePattern` and `wordsPattern` anchor to `^` and require `\relative` / `\lyricmode` on the same line as `=`. If a `.ly` file splits the definition across lines, the regex fails.

11. **In-place file overwrite with no atomic write (line 260).** `open`
    `writeFileSync(svgPath, output, "utf-8")` overwrites the input file directly. If the process crashes mid-write, the SVG is corrupted. Use a temp-file-and-rename pattern for atomic replacement.

12. **Substring match for href detection (lines 210, 215).** `open`
    `href.includes("spem words.ly")` and `href.includes("spem.ly:")` are substring checks that could match unintended hrefs. Use `endsWith` or a stricter regex for precise path matching.

13. **`postprocessSvg.d.mts` type/JSDoc mismatch on `wordsLyPath` (#555).** `open`
    The declaration says `wordsLyPath?: string` while the JSDoc says `string | null`. Align the declaration with the documented nullable type.

14. **`isMainModule` JSDoc slightly overclaims (#555).** `open`
    The "never crash the importer" clause is not strictly true — non-ENOENT fs errors rethrow by design. Reword to "ENOENT is treated as not-main; other fs errors propagate".

15. **Windows anti-pattern W04 is a false positive for `isMainModule` (line 317).** `open`
    `isMainModule` uses `fileURLToPath(importMetaUrl)` to obtain a platform path before comparing with `realpathSync(argv1)`. The function correctly handles Windows drive letters and relative paths; the W04 scanner flag should be ignored for this occurrence.

16. **Windows anti-pattern W07 is a false positive for `deduplicatePaths` (lines 100, 112).** `open`
    The `Map` keys are SVG path-data strings (`d` attributes), which are content-case-sensitive. Filesystem case-insensitivity is irrelevant here; the W07 scanner flag should be ignored for this occurrence.

17. **Validate `PART_INDICES` lookup (line 54).** `open`
    `parseVariables` pushes `PART_INDICES[partName]` without checking the key exists. Add an explicit guard so an unexpected part name fails loudly during build instead of producing `data-part="undefined"`.

18. **Refactor `main()` for unit testing (lines 263-302).** `open`
    `main()` reads `process.argv` directly, so the CLI argument-parsing logic is only exercised by spawn integration tests. Extract the parser into a function that accepts an args array, then unit-test the parser and route the result to `postprocessSvg`.

## Investigations

1. **Verify `DEFAULT_SPEM_PATH` cwd safety.** `resolved`
   The default `spem.ly` path is resolved relative to the module directory (`join(__dirname, "..", "src", "Hugh Keyte", "spem.ly")`), not `process.cwd`. CLI invocation from the repository root and from `packages/scores/build` both succeed, and the unit tests pass. The cwd-safety concern is a false positive.
   **Tracked:** Item [#410](https://github.com/wainwright1000/spem-tools/issues/410)
   - **Resolved 2026-06-15:** `isitabug(packages/scores/build/postprocessSvg.mjs:20): modify-rr — DEFAULT_SPEM_PATH is module-relative and cwd-safe; rr updated with false-positive note.`

## False Positives

1. **DEFAULT_SPEM_PATH cwd-safety concern.** The path is resolved from `__dirname` (derived from `import.meta.url`), so it is independent of `process.cwd`. Verified by CLI runs from two directories and the existing unit tests.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#300](https://github.com/wainwmr/spem-player/issues/300): build: postprocessSvg hard-coded to Hugh Keyte, silently fails for OUP scores — **closed**.
- [#356](https://github.com/wainwmr/spem-player/issues/356): postprocessSvg.mjs crashes on malformed anchor href via unprotected decodeURIComponent — **closed**.
- [#555](https://github.com/wainwmr/spem-player/issues/555): postprocessSvg.mjs CLI entry point silently fails on Windows and relative paths — **closed**.
- Item [#282](https://github.com/wainwright1000/spem-tools/issues/282): postprocessSvg: malformed-href observability — **closed**.
- Item [#283](https://github.com/wainwright1000/spem-tools/issues/283): postprocessSvg: split anchor loop classification + unwrap into two passes — **closed**.
- Item [#410](https://github.com/wainwright1000/spem-tools/issues/410): Verify DEFAULT_SPEM_PATH cwd safety in postprocessSvg — **resolved**.
