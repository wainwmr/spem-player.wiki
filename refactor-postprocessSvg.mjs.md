- **Generated:** 2026-06-11 02:00 UTC
- **Updated:** 2026-06-11
- **Commit:** `8243cfd`
- **Scope:** `lilypond/build/postprocessSvg.mjs`
- **Target file hash:** `9ec3593e`

## Summary

- Refactor items: 12
- Investigation items: 1
- Bugs filed: 3
- Tooling bugs filed: 1
- Audited: 2026-06-11

## File-level summary

`lilypond/build/postprocessSvg.mjs` is a Node.js build script that post-processes LilyPond-generated SVG scores. It was ported from Python to JavaScript in PR #336 and moved into the `lilypond/` directory in PR #474. It is invoked by `lilypond/build/buildScores.mjs` after each SVG generation and can also be run standalone.

The script:

1. Parses `spem.ly` and `spem words.ly` to map line numbers to voice parts.
2. Reads the SVG, finds `\pointAndClickOn` anchor tags, and determines which part each graphical element belongs to.
3. Adds `data-part="N"` attributes to child elements.
4. Unwraps anchor tags (moves children to parent, removes anchor).
5. Strips `height` and `width` from the root `<svg>` element.
6. Deduplicates repeated `<path>` shapes via `<defs>` and `<use>`.

Consumption path:

- `lilypond/build/buildScores.mjs` → `import { postprocessSvg } from "./postprocessSvg.mjs"` (module import)
- Manual invocation: `node lilypond/build/postprocessSvg.mjs <svg-file> [--spem <path>] [--words <path>]`

## Code character

The script is procedural and concise (291 lines). It uses `@xmldom/xmldom` for SVG DOM manipulation and hand-rolled regex for LilyPond parsing. The code handles both module import and CLI execution via an `import.meta.url` guard.

Emotional indicators: none. The code is straightforward but contains fragility points around regex assumptions, hardcoded paths, DOM edge cases, and the broken entry point guard.

## Markers and attack vectors

No TODO / FIXME / HACK / BUG / ARGH markers found in this file.

Attack vectors identified from static analysis:

- `import.meta.url` entry point guard is broken on Windows and with relative paths (line 289).
- Hardcoded relative path to `spem.ly` (line 18).
- No validation that input SVG or `.ly` files exist before parsing.
- `tagName === "svg"` may fail with namespace-prefixed SVG (line 246).
- `deduplicatePaths` creates a new `<defs>` even if one already exists (lines 131-132).
- No parse error handling for `DOMParser.parseFromString` (line 186).
- In-place file overwrite with no atomic write (line 259).
- Substring match for href detection is imprecise (lines 209, 214).

## Test coverage

Two Vitest test files: `lilypond/test/postprocessSvg.test.ts` (2 tests) and `lilypond/test/postprocessSvgDedup.test.ts` (8 tests).

Coverage: **84.24% statements, 66.23% branches, 87.5% functions, 84.32% lines**.

Untested branches:

- `main()` CLI entry point (lines 263-286) — unreachable due to broken guard.
- `wordsLyPath` default resolution when called with fewer than 3 arguments (line 174).
- Missing or malformed input files.
- OUP edition paths.
- Namespace-prefixed SVG.
- Existing `<defs>` element.
- Anchor tags whose `href` does not match expected patterns.
- Malformed percent-encoding in href.

Categorisation:

- Must: fix CLI entry point guard, missing-input error paths.
- Should: namespace handling, XML declaration preservation, atomic file write.
- Skip: integration tests requiring real LilyPond output.

## Call frequency

This script is invoked once per SVG file during `npm run build:scores`. With 16 choir files (8 choirs × 2 notations), it runs ~16 times per build. Call frequency is low — only when LilyPond sources change.

## Static analysis findings

No syntax errors. File encoding is UTF-8 with CRLF line terminators.

New issues:

- `new URL(process.argv[1], "file://")` produces incorrect URLs on Windows and with relative paths, making `main()` unreachable. Standard fix: `pathToFileURL(process.argv[1]).href`.
- `DOMParser.parseFromString` does not throw on malformed input; returns a document with a `<parsererror>` element instead. The code does not check for this.
- `XMLSerializer` may drop the XML declaration or alter formatting.

## Refactor items

1. **Fix CLI entry point guard (line 289).**
   Replace `new URL(process.argv[1], "file://")` with `pathToFileURL(process.argv[1])` so `main()` is reachable on Windows and with relative paths. Tracked as [#555](https://github.com/wainwmr/spem-player/issues/555).

2. ~~**Remove shebang (line 1).**
   The `#!/usr/bin/env node` shebang causes Rolldown to fail when the file is imported as a module in tests. Fixed in PR [#360](https://github.com/wainwmr/spem-player/pull/360); shebang removed.~~

3. ~~**Protect `decodeURIComponent` (line 197).**
   Wrap in `try/catch` to prevent `URIError` from crashing the build on malformed anchor hrefs. Fixed in PR [#401](https://github.com/wainwmr/spem-player/pull/401).~~

4. **Malformed-href catch block has no observability (line 198).**
   The `catch` block silently sets `href = null` without logging or counting. A build that encounters malformed hrefs completes with no developer breadcrumb. Add `console.warn` with the malformed href value so developers can diagnose upstream data issues. Tracked as Item [#282](https://github.com/wainwright1000/spem-tools/issues/282).

5. **No input file validation.**
   The script calls `readFileSync` without checking that files exist. Missing files raise unhandled exceptions with unhelpful stack traces.

6. **Linear search in `findPartIndex` (lines 64-70).**
   Performs O(n) scan of `partMap` for every anchor tag. For scores with thousands of elements this is inefficient. Since `partMap` is sorted by start line, binary search would reduce to O(log n).

7. **Hardcoded default path (line 18).**
   `DEFAULT_SPEM_PATH = "lilypond/src/Hugh Keyte/spem.ly"` assumes the script is run from the repository root. If invoked from another directory, the default is wrong. Also, the regex patterns (`notePattern`, `wordsPattern`) only match Hugh Keyte variable naming (`notesIA...`, `wordsIA...`), so OUP editions are silently unsupported. Tracked as [#300](https://github.com/wainwmr/spem-player/issues/300).

8. **No parse error handling (line 186).**
   `DOMParser.parseFromString` returns a document even on parse failure, potentially containing a `<parsererror>` element. The code should verify that the root element is an `<svg>` before proceeding.

9. **Use `localName` instead of `tagName` for SVG root check (line 246).**
   `svgElem.tagName === "svg"` fails if the SVG element has a namespace prefix (e.g., `<svg:svg>`). `@xmldom/xmldom` returns `localName: "svg"` regardless of prefix, so `svgElem.localName === "svg"` is the correct namespace-resilient check.

10. **Regex patterns assume single-line variable definitions (lines 177-180).**
    `notePattern` and `wordsPattern` anchor to `^` and require `\relative` / `\lyricmode` on the same line as `=`. If a `.ly` file splits the definition across lines, the regex fails.

11. **In-place file overwrite with no atomic write (line 259).**
    `writeFileSync(svgPath, output, "utf-8")` overwrites the input file directly. If the process crashes mid-write, the SVG is corrupted. Use a temp-file-and-rename pattern for atomic replacement.

12. **Substring match for href detection (lines 209, 214).**
    `href.includes("spem words.ly")` and `href.includes("spem.ly:")` are substring checks that could match unintended hrefs. Use `endsWith` or a stricter regex for precise path matching.

## Investigation items

1. **Does `XMLSerializer` alter SVG formatting?**
   The Python version used `writexml`, which was known to drop the XML declaration and alter whitespace. The JS version uses `@xmldom/xmldom`'s `XMLSerializer`. Does it preserve the `<?xml ...?>` declaration? Does it change attribute ordering or indentation in ways that affect browser rendering or file size?
   **Tracked:** Item [#205](https://github.com/wainwright1000/spem-tools/issues/205)

2. **Namespace-prefixed SVG root element.**
   `svgElem.tagName === "svg"` (line 246) assumes no namespace prefix. If LilyPond ever emits `xmlns:svg` or similar, `tagName` would be `"svg:svg"` and dimensions would not be stripped.
   **Resolved 2026-05-29:** Refactor. `@xmldom/xmldom` returns `localName: "svg"` regardless of prefix; switching to `localName === "svg"` would make the check namespace-resilient. No current LilyPond output uses prefixes.

3. **`deduplicatePaths` creates duplicate `<defs>`.**
   If the input SVG already contains a `<defs>` element, the script inserts a second one. Verify whether LilyPond-generated SVGs ever contain `<defs>`; if so, consolidate rather than append.
   **Resolved 2026-05-29:** False positive. Fresh LilyPond-generated SVGs contain no `<defs>` elements. Running the postprocessor twice on the same file also does not create duplicate `<defs>` because duplicate paths are replaced with `<use>` elements on the first pass, leaving nothing to deduplicate on the second.

## Already tracked

- [#300](https://github.com/wainwmr/spem-player/issues/300): build: postprocessSvg hard-coded to Hugh Keyte, silently fails for OUP scores (Todo)
- [#301](https://github.com/wainwmr/spem-player/issues/301): build: invalid escape sequence in postprocessSvg.py docstring triggers SyntaxWarning (In Progress — fixed in JS port)
- [#349](https://github.com/wainwmr/spem-player/issues/349) — (closed — completed) Restore deduplicate_paths test coverage missed by #336 build-to-JS port. Fixed in PR [#360](https://github.com/wainwmr/spem-player/pull/360).
- [#355](https://github.com/wainwmr/spem-player/issues/355) — (closed — completed) postprocessSvg.mjs shebang breaks Vitest import. Fixed in PR [#360](https://github.com/wainwmr/spem-player/pull/360).
- [#356](https://github.com/wainwmr/spem-player/issues/356): postprocessSvg.mjs crashes on malformed anchor href via unprotected decodeURIComponent (Todo)
- [#555](https://github.com/wainwmr/spem-player/issues/555): postprocessSvg.mjs CLI entry point silently fails on Windows and relative paths (Todo)
- Item [#135](https://github.com/wainwright1000/spem-tools/issues/135) — (closed — completed) Default words path in postprocessSvg.py contains a space — may break on some platforms. False positive: Python file ported to JS in PR #336; Node.js handles spaces correctly on all platforms.
- Item [#136](https://github.com/wainwright1000/spem-tools/issues/136): needsRebuild ignores postprocessSvg.py changes (Todo)
- Item [#137](https://github.com/wainwright1000/spem-tools/issues/137): needsRebuild may reuse stale SVG if a previous LilyPond run failed silently (Todo)
- Item [#205](https://github.com/wainwright1000/spem-tools/issues/205): postprocessSvg.py: writexml may drop XML declaration (Todo)
- Item [#206](https://github.com/wainwright1000/spem-tools/issues/206): postprocessSvg.py: tagName check fails with namespace-prefixed SVG (Todo)
- Item [#207](https://github.com/wainwright1000/spem-tools/issues/207): postprocessSvg.py: deduplicate_paths creates duplicate defs element (Todo)
- Item [#283](https://github.com/wainwright1000/spem-tools/issues/283) — (closed — completed) Refactor: split anchor loop into classification and unwrap passes
