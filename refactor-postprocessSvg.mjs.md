- **Generated:** 2026-05-25 08:30 local time
- **Updated:** 2026-05-25
- **Commit:** `2bfcfdf`
- **Scope:** `build/postprocessSvg.mjs`
- **Target file hash:** N/A (file is a build script, not tracked source)

## Summary

- Refactor items: 5
- Investigation items: 1
- Bugs filed: 2
- Audited: 2026-05-25

## File-level summary

`build/postprocessSvg.mjs` is a Node.js build script that post-processes LilyPond-generated SVG scores. It was ported from Python to JavaScript in PR #336. It is invoked by `build/buildScores.mjs` after each SVG generation and can also be run standalone.

The script:

1. Parses `spem.ly` and `spem words.ly` to map line numbers to voice parts.
2. Reads the SVG, finds `\pointAndClickOn` anchor tags, and determines which part each graphical element belongs to.
3. Adds `data-part="N"` attributes to child elements.
4. Unwraps anchor tags (moves children to parent, removes anchor).
5. Strips `height` and `width` from the root `<svg>` element.
6. Deduplicates repeated `<path>` shapes via `<defs>` and `<use>`.

Consumption path:

- `build/buildScores.mjs` → `import { postprocessSvg } from "./postprocessSvg.mjs"` (module import)
- Manual invocation: `node build/postprocessSvg.mjs <svg-file> [--spem <path>] [--words <path>]`

## Code character

The script is procedural and concise (282 lines). It uses `@xmldom/xmldom` for SVG DOM manipulation and hand-rolled regex for LilyPond parsing. The code handles both module import and CLI execution via an `import.meta.url` guard.

Emotional indicators: none. The code is straightforward but contains fragility points around regex assumptions, hardcoded paths, DOM edge cases, and the shebang line that breaks module imports.

## Markers and attack vectors

No TODO / FIXME / HACK / BUG / ARGH markers found in this file.

Attack vectors identified from static analysis:

- `#!/usr/bin/env node` shebang breaks Rolldown module bundling (line 1).
- `decodeURIComponent(href)` is unprotected (line 197). *(Fixed in [#401](https://github.com/wainwmr/spem-player/pull/401).)*
- Hardcoded relative path to `spem.ly` (line 19).
- No validation that input SVG or `.ly` files exist before parsing.
- `tagName === "svg"` may fail with namespace-prefixed SVG (line 237).
- `deduplicatePaths` creates a new `<defs>` even if one already exists (lines 132-133).
- No parse error handling for `DOMParser.parseFromString` (line 187).

## Test coverage

One Vitest integration test: `src/test/postprocessSvg.test.ts`.

Coverage: **zero** — the test cannot run because the shebang causes a Rolldown parse error on import. Even if the shebang were removed, the single test exercises only the happy path (anchor removal, data-part injection, dimension stripping). It does not cover:

- `deduplicatePaths` (no repeated paths in test fixture).
- Missing or malformed input files.
- `wordsLyPath` resolution logic.
- OUP edition paths.
- Namespace-prefixed SVG.
- Existing `<defs>` element.
- Malformed anchor hrefs.

Untested branches:

- `deduplicatePaths` with repeated paths.
- `deduplicatePaths` with paths that have differing non-transform attributes.
- Missing `--words` argument (default resolution).
- Non-existent `--spem` or `--words` files.
- Malformed SVG input.
- SVG with `svg:` namespace prefix.
- Anchor tags whose `href` does not match expected patterns.
- Malformed percent-encoding in href.

Categorisation:

- Must: `deduplicatePaths`, missing-input error paths, shebang fix.
- Should: namespace handling, XML declaration preservation, malformed href handling.
- Skip: integration tests requiring real LilyPond output.

## Call frequency

This script is invoked once per SVG file during `npm run build:scores`. With 16 choir files (8 choirs × 2 notations) plus potential OUP editions, it runs ~16–32 times per build. Call frequency is low — only when LilyPond sources change.

## Static analysis findings

No syntax errors. File encoding is UTF-8 with LF line terminators.

The JS port resolved two issues from the Python version:

- Invalid escape sequence in docstring (`\pointAndClickOn`) — no longer applicable in JS.
- Non-raw regex strings (`\s`, `\\relative`) — JS regexes do not emit escape warnings.

New issues introduced or retained in the JS port:

- Shebang breaks module import in Vitest/Rolldown.
- `DOMParser.parseFromString` does not throw on malformed input; returns a document with a `<parsererror>` element instead. The code does not check for this.
- `XMLSerializer` may drop the XML declaration or alter formatting compared to Python's `writexml`.

## Refactor items

1. **Remove shebang (line 1).**
   The `#!/usr/bin/env node` shebang causes Rolldown to fail when the file is imported as a module in tests. The file is always executed via `node` or imported as a module; the shebang serves no purpose. Tracked as [#355](https://github.com/wainwmr/spem-player/issues/355).

2. ~~**Protect `decodeURIComponent` (line 197).**
   Wrap in `try/catch` to prevent `URIError` from crashing the build on malformed anchor hrefs. Tracked as [#356](https://github.com/wainwmr/spem-player/issues/356).~~ *(Fixed in [#401](https://github.com/wainwmr/spem-player/pull/401); malformed-href regression test added in `src/test/postprocessSvg.test.ts`.)*

3. **Malformed-href catch block has no observability (line 198).**
   The `catch` block silently sets `href = null` without logging or counting. A build that encounters malformed hrefs completes with no developer breadcrumb. Add `console.warn` with the malformed href value so developers can diagnose upstream data issues. Tracked as Item [#282](https://github.com/wainwright1000/spem-tools/issues/282). ~~*(Fixed in `andrew/workbench-quick-wins`.)*~~

4. **No input file validation.**
   The script calls `readFileSync` without checking that files exist. Missing files raise unhandled exceptions with unhelpful stack traces.

5. **Linear search in `findPartIndex` (lines 64-71).**
   Performs O(n) scan of `partMap` for every anchor tag. For scores with thousands of elements this is inefficient. Since `partMap` is sorted by start line, binary search would reduce to O(log n).

6. **Hardcoded default path (line 19).**
   `DEFAULT_SPEM_PATH = "src/lilypond/Hugh Keyte/spem.ly"` assumes the script is run from the repository root. If invoked from another directory, the default is wrong. Also, the regex patterns (`notePattern`, `wordsPattern`) only match Hugh Keyte variable naming (`notesIA...`, `wordsIA...`), so OUP editions are silently unsupported. Tracked as [#300](https://github.com/wainwmr/spem-player/issues/300).

7. **No parse error handling (line 187).**
   `DOMParser.parseFromString` returns a document even on parse failure, potentially containing a `<parsererror>` element. The code should verify that the root element is an `<svg>` before proceeding.

8. **Use `localName` instead of `tagName` for SVG root check (line 237).**
   `svgElem.tagName === "svg"` fails if the SVG element has a namespace prefix (e.g., `<svg:svg>`). `@xmldom/xmldom` returns `localName: "svg"` regardless of prefix, so `svgElem.localName === "svg"` is the correct namespace-resilient check.

9. **Regex patterns assume single-line variable definitions (lines 177-180).**
   `notePattern` and `wordsPattern` anchor to `^` and require `\relative` / `\lyricmode` on the same line as `=`. If a `.ly` file splits the definition across lines (`notesIASoprano =\n  \relative c'' {`), the regex fails.

10. **Split anchor loop into classification and unwrap passes (lines 191-242).**
    The single loop conflates href decoding/part classification with anchor unwrapping. When `decodeURIComponent` throws, the code invents an in-band `href = null` sentinel so the unwrap still executes. Two passes (classify all anchors first, then decorate+unwrap) would eliminate the sentinel and make the failure path explicit via `partIndex = null`. Item [#283](https://github.com/wainwright1000/spem-tools/issues/283).

## Investigation items

1. **Does `XMLSerializer` alter SVG formatting?**
   The Python version used `writexml`, which was known to drop the XML declaration and alter whitespace. The JS version uses `@xmldom/xmldom`'s `XMLSerializer`. Does it preserve the `<?xml ...?>` declaration? Does it change attribute ordering or indentation in ways that affect browser rendering or file size?
   **Tracked:** Item [#205](https://github.com/wainwright1000/spem-tools/issues/205)

2. **Namespace-prefixed SVG root element.**
   `svgElem.tagName === "svg"` (line 237) assumes no namespace prefix. If LilyPond ever emits `xmlns:svg` or similar, `tagName` would be `"svg:svg"` and dimensions would not be stripped.
   **Resolved 2026-05-29:** Refactor. `@xmldom/xmldom` returns `localName: "svg"` regardless of prefix; switching to `localName === "svg"` would make the check namespace-resilient. No current LilyPond output uses prefixes.

3. **`deduplicatePaths` creates duplicate `<defs>`.**
   If the input SVG already contains a `<defs>` element, the script inserts a second one. Verify whether LilyPond-generated SVGs ever contain `<defs>`; if so, consolidate rather than append.
   **Resolved 2026-05-29:** False positive. Fresh LilyPond-generated SVGs (tested with `minimal.ly` and `Choir I A.ly`) contain no `<defs>` elements. Running the postprocessor twice on the same file also does not create duplicate `<defs>` because duplicate paths are replaced with `<use>` elements on the first pass, leaving nothing to deduplicate on the second.

## Already tracked

- [#300](https://github.com/wainwmr/spem-player/issues/300): build: postprocessSvg hard-coded to Hugh Keyte, silently fails for OUP scores (Todo)
- [#301](https://github.com/wainwmr/spem-player/issues/301): build: invalid escape sequence in postprocessSvg.py docstring triggers SyntaxWarning (In Progress — fixed in JS port)
- [#349](https://github.com/wainwmr/spem-player/issues/349) — (closed — completed) Restore deduplicate_paths test coverage missed by #336 build-to-JS port. Fixed in PR [#360](https://github.com/wainwmr/spem-player/pull/360); `deduplicatePaths` exported and 8 Vitest cases added in `src/test/postprocessSvgDedup.test.ts` mirroring the original Python tests.
- [#355](https://github.com/wainwmr/spem-player/issues/355) — (closed — completed) postprocessSvg.mjs shebang breaks Vitest import. Fixed in PR [#360](https://github.com/wainwmr/spem-player/pull/360); shebang removed (file is only imported, never executed standalone).
- [#356](https://github.com/wainwmr/spem-player/issues/356): postprocessSvg.mjs crashes on malformed anchor href via unprotected decodeURIComponent (Todo)
- Item [#135](https://github.com/wainwright1000/spem-tools/issues/135) — (closed — completed) Default words path in postprocessSvg.py contains a space — may break on some platforms. False positive: Python file ported to JS in PR #336; Node.js handles spaces correctly on all platforms.
- Item [#136](https://github.com/wainwright1000/spem-tools/issues/136): needsRebuild ignores postprocessSvg.py changes — may produce stale SVG output (Todo)
- Item [#137](https://github.com/wainwright1000/spem-tools/issues/137): needsRebuild may reuse stale SVG if a previous LilyPond run failed silently (Todo)
- Item [#205](https://github.com/wainwright1000/spem-tools/issues/205): postprocessSvg.py: writexml may drop XML declaration (Todo)
- Item [#206](https://github.com/wainwright1000/spem-tools/issues/206): postprocessSvg.py: tagName check fails with namespace-prefixed SVG (Todo)
- Item [#207](https://github.com/wainwright1000/spem-tools/issues/207): postprocessSvg.py: deduplicate_paths creates duplicate defs element (Todo)
- Item [#283](https://github.com/wainwright1000/spem-tools/issues/283) — (closed — completed) Refactor: split anchor loop into classification and unwrap passes
