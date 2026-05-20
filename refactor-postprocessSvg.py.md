- **Generated:** 2026-05-18 06:55 UTC
- **Updated:** 2026-05-19 20:15 local
- **Commit:** f8bd321
- **Scope:** build/postprocessSvg.py
- **Target file hash:** 4f418b8f81a94a0ca9fe0aa40c488ee226b70161deec6c42fcabae3b9c9686ed

## File-level summary

Post-processes LilyPond-generated SVG scores. Parses `\pointAndClickOn` anchor tags to determine which voice part each graphical element belongs to, adds `data-part="N"` attributes, removes anchor wrappers, and strips `height` and `width` from the SVG root element.

Consumption path: invoked by `build/buildScores.mjs` immediately after `lilypond --svg` for each choir SVG. Not imported by application code; runs at build time only.

## Code character

Small (140 lines), procedural script with minimal error handling. Uses `xml.dom.minidom` for DOM manipulation. Two distinct concerns: (1) parsing LilyPond source to build a line-number-to-part-index map, and (2) mutating SVG DOM. No classes; pure functions plus a `main()` entry point.

Emotional indicators: the hard-coded default path and regex show the script was written for a single edition and never generalised.

## Markers and attack vectors

No TODO / FIXME / HACK / BUG / ARGH markers found in source.

Attack vectors identified during analysis:

- Missing or mismatched source files (silent empty `part_map`)
- SVG anchor hrefs using plain `href` instead of `xlink:href` (future LilyPond output change)
- Concurrent or repeated calls (not an issue for current build pipeline)

## Test coverage

One integration test in `src/test/postprocessSvg.test.ts` (Vitest). It copies a real SVG and source files to a temp directory, runs the script via `execSync`, and asserts:

- no anchor tags remain
- `data-part` attributes exist for parts 0 and 4
- `data-part` attributes exist for lyrics
- root `<svg>` has no `height` or `width`

No Python unit tests for `parse_variables`, `find_part_index`, or edge cases. The Python test file `scripts/test/test_postprocessSvg.py` exists but tests a `deduplicate_paths` function from a feature branch (ticket #268), not the current code. A compile-check test in `build/test/test_postprocessSvg.py` verifies the module has no invalid escape sequences (added in #301).

Coverage gaps:

- Must: missing source files, empty `part_map`, malformed hrefs
- Should: SVG with no anchors, nested anchor children, already-present `data-part`
- Skip: performance stress (file sizes are bounded by LilyPond output)

## Call frequency

Runs once per choir SVG during `npm run build:scores`. For a full build: 8 choirs by 2 notations = 16 invocations. Not on a hot path; total runtime is dominated by LilyPond itself.

`parse_variables` is called twice per invocation (once for notes, once for lyrics). `find_part_index` is called once per anchor element; a typical choir SVG contains hundreds of anchors.

## Static analysis findings

1. ~~Invalid escape sequence in docstring (line 6): `\pointAndClickOn` triggers `SyntaxWarning` in Python 3.12+ and will become a `SyntaxError` in a future version.~~ Fixed by #301 (PR pending).

2. Hard-coded default path (line 17): `DEFAULT_SPEM_PATH = "src/lilypond/Hugh Keyte/spem.ly"` means OUP scores are post-processed with the wrong source files.

3. Regex assumes A/B naming (line 54): `notes(?:I{1,3}|IV)[AB](Soprano|...)` requires A/B suffix; OUP uses `notesISoprano` without A/B.

4. No validation: missing files raise `FileNotFoundError` with no context; empty `part_map` exits 0 silently.

5. `child.attributes.keys()` (line 92) relies on CPython-specific `NamedNodeMap.keys()`, not part of the DOM spec.

## Refactor items

1. Replace `"data-part" not in child.attributes.keys()` with `not child.hasAttribute("data-part")` for DOM spec compliance.

2. Add unit tests for `parse_variables` and `find_part_index` covering empty input, single variable, and missing part name.

3. Add integration test for missing source file (expect non-zero exit).

4. Add integration test for SVG with no matching anchors (expect empty `part_map` warning).

## Investigation items

None identified.

## Already tracked

- [#300](https://github.com/wainwmr/spem-player/issues/300) — `build: postprocessSvg.py hard-coded to Hugh Keyte, silently fails for OUP scores` (Todo)
- [#301](https://github.com/wainwmr/spem-player/issues/301) — (In Progress) `build: invalid escape sequence in postprocessSvg.py docstring triggers SyntaxWarning` (Review — PR pending)
