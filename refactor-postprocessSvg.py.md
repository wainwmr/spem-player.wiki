> **Deprecation note:** This report covers the Python version of the script, which was ported to JavaScript in PR #336. See [refactor-postprocessSvg.mjs](refactor-postprocessSvg.mjs) for the current version.

# Refactor Report: build/postprocessSvg.py

- **Generated:** 2026-05-23 19:52 UTC
- **Updated:** 2026-05-23 19:52 local
- **Commit:** 3c78980
- **Scope:** build/postprocessSvg.py
- **Target file hash:** d340119f6a0692bd6e3c112c5bf30be1b8f0c1be3da1ad9278e1dea7902e64c4

## 1. File-level summary

`build/postprocessSvg.py` is a Python build script that post-processes LilyPond-generated SVG scores. It is invoked by `build/buildScores.mjs` after each SVG generation.

The script:

1. Parses `spem.ly` and `spem words.ly` to map line numbers to voice parts.
2. Reads the SVG, finds `\pointAndClickOn` anchor tags, and determines which part each graphical element belongs to.
3. Adds `data-part="N"` attributes to child elements.
4. Unwraps anchor tags (moves children to parent, removes anchor).
5. Strips `height` and `width` from the root `<svg>` element.
6. Deduplicates repeated `<path>` shapes via `<defs>` and `<use>`.

Consumption path:

- `build/buildScores.mjs` → `python build/postprocessSvg.py <svg> --spem <path> --words <path>`
- Manual invocation: `python build/postprocessSvg.py <svg> --spem <path> --words <path>`

## 2. Code character

The script is procedural and concise (201 lines). It uses `xml.dom.minidom` for SVG DOM manipulation and hand-rolled regex for LilyPond parsing. No external dependencies beyond the Python standard library.

Emotional indicators: none. The code is straightforward but contains fragility points around regex string escapes, hardcoded paths, and DOM edge cases.

## 3. Markers and attack vectors

No TODO / FIXME / HACK / BUG / ARGH markers found in this file.

Attack vectors identified from static analysis:

- Invalid escape sequence in module docstring (`\pointAndClickOn`, line 4).
- Non-raw regex strings with unrecognised escapes (`\s`, `\\relative`, lines 113-118).
- Hardcoded relative path to `spem.ly` (line 19).
- No validation that input SVG or `.ly` files exist before parsing.
- No error handling if `words_ly_path` does not exist.
- `writexml` may drop XML declaration or alter formatting (line 173).
- `tagName == "svg"` may fail with namespace-prefixed SVG (line 164).
- `deduplicate_paths` creates a new `<defs>` even if one already exists.

## 4. Test coverage

One Vitest integration test: `packages/pwa/src/test/postprocessSvg.test.ts`.

Coverage: low. The single test exercises the happy path only (anchor removal, data-part injection, dimension stripping). It does not cover:

- `deduplicate_paths` (no repeated paths in test fixture).
- Missing or malformed input files.
- `words_ly_path` resolution logic.
- OUP edition paths.
- Namespace-prefixed SVG.
- Existing `<defs>` element.

Untested branches:

- `deduplicate_paths` with repeated paths.
- `deduplicate_paths` with paths that have differing non-transform attributes.
- Missing `--words` argument (default resolution).
- Non-existent `--spem` or `--words` files.
- Malformed SVG input.
- SVG with `svg:` namespace prefix.
- Anchor tags whose `href` does not match expected patterns.

Categorisation:

- Must: `deduplicate_paths`, missing-input error paths.
- Should: namespace handling, XML declaration preservation.
- Skip: integration tests requiring real LilyPond output.

## 5. Call frequency

This script is invoked once per SVG file during `npm run build:scores`. With 16 choir files (8 choirs × 2 notations) plus potential OUP editions, it runs ~16–32 times per build. Call frequency is low — only when LilyPond sources change.

## 6. Static analysis findings

No syntax errors. File encoding is UTF-8 with LF line terminators.

Python 3.12+ emits `SyntaxWarning: invalid escape sequence '\p'` on the docstring (line 4). This is already tracked as [#301](https://github.com/wainwmr/spem-player/issues/301).

## 7. Refactor items

1. **Invalid escape sequence in docstring (line 4).**
   `\pointAndClickOn` is not a valid Python escape. Change to `\\pointAndClickOn` or use a raw string for the docstring. Tracked as [#301](https://github.com/wainwmr/spem-player/issues/301).

2. **Regex patterns use non-raw strings (lines 113-118).**
   `\s` and `\\relative` are unrecognised escapes in ordinary Python strings. While the regex engine still interprets them correctly, Python 3.12+ emits `SyntaxWarning`. Prefix both patterns with `r`.

3. **No input file validation.**
   The script calls `minidom.parse(svg_path)` and `open(path, "r")` without checking that the files exist. Missing files raise unhandled exceptions with unhelpful tracebacks.

4. **Linear search in `find_part_index` (line 48-52).**
   Performs O(n) scan of `part_map` for every anchor tag. For scores with thousands of elements this is inefficient. Since `part_map` is sorted by start line, binary search would reduce to O(log n).

5. **Hardcoded default path (line 19).**
   `DEFAULT_SPEM_PATH = "src/lilypond/Hugh Keyte/spem.ly"` assumes the script is run from the repository root. If invoked from another directory, the default is wrong. Tracked as [#300](https://github.com/wainwmr/spem-player/issues/300).

## 8. Investigation items

1. **Does `writexml` preserve XML declaration?**
   `minidom.parse` consumes the `<?xml ...?>` declaration, and `documentElement.writexml` does not re-emit it. If downstream tools expect the declaration, this could cause issues.
   **Resolved 2026-05-29:** False positive. The Python file was ported to JavaScript in PR #336; the JS implementation also omits the XML declaration when serialising `documentElement`. The app consumes SVGs via Vite `?raw` import injected into the DOM with `innerHTML`, where an XML declaration is irrelevant. No downstream tool has exhibited a problem.

2. **Namespace-prefixed SVG root element.**
   `svg_elem.tagName == "svg"` (line 164) assumes no namespace prefix. If LilyPond ever emits `xmlns:svg` or similar, `tagName` would be `"svg:svg"` and dimensions would not be stripped.
   **Resolved 2026-05-29:** Refactor. The Python file was ported to JavaScript in PR #336; the JS port retains the same `tagName` check at line 237. `@xmldom/xmldom` returns `localName: "svg"` regardless of prefix, so switching to `localName` would make the check namespace-resilient. No current LilyPond output uses prefixes, so this is a defensive improvement.

3. **`deduplicate_paths` creates duplicate `<defs>`.**
   If the input SVG already contains a `<defs>` element, the script inserts a second one. Verify whether LilyPond-generated SVGs ever contain `<defs>`; if so, consolidate rather than append.
   **Resolved 2026-05-29:** False positive. Fresh LilyPond-generated SVGs (tested with `minimal.ly` and `Choir I A.ly`) contain no `<defs>` elements. Running the postprocessor twice on the same file also does not create duplicate `<defs>` because duplicate paths are replaced with `<use>` elements on the first pass, leaving nothing to deduplicate on the second.

4. **Heuristic href matching is fragile.**
   Lines 137-145 use substring checks (`"spem words.ly" in href`, `"spem.ly:" in href`) to determine which LilyPond file an anchor references. If file paths change or contain unexpected characters, matching could fail silently.
   Tracked as Item [#135](https://github.com/wainwright1000/spem-tools/issues/135).
   **Resolved 2026-05-28:** False positive — the space concern was theoretical. The Python file was ported to JavaScript in PR #336; the JS version handles spaces correctly via Node.js path APIs and explicit URL-decode handling. No platform breakage observed.

## 9. Already tracked

- [#300](https://github.com/wainwmr/spem-player/issues/300): build: postprocessSvg.py hard-coded to Hugh Keyte, silently fails for OUP scores (Todo)
- [#301](https://github.com/wainwmr/spem-player/issues/301): build: invalid escape sequence in postprocessSvg.py docstring triggers SyntaxWarning (In Progress)
- Item [#135](https://github.com/wainwright1000/spem-tools/issues/135): Default words path in postprocessSvg.py contains a space — may break on some platforms (Todo)
- Item [#136](https://github.com/wainwright1000/spem-tools/issues/136): needsRebuild ignores postprocessSvg.py changes — may produce stale SVG output (Todo)
- Item [#137](https://github.com/wainwright1000/spem-tools/issues/137): needsRebuild may reuse stale SVG if a previous LilyPond run failed silently (Todo)
- Item [#205](https://github.com/wainwright1000/spem-tools/issues/205): postprocessSvg.py: writexml may drop XML declaration (Todo)
- Item [#206](https://github.com/wainwright1000/spem-tools/issues/206): postprocessSvg.py: tagName check fails with namespace-prefixed SVG (Todo)
- Item [#207](https://github.com/wainwright1000/spem-tools/issues/207): postprocessSvg.py: deduplicate_paths creates duplicate defs element (Todo)
