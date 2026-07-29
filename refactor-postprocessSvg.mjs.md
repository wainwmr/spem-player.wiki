- **Generated:** 2026-06-23 19:08 UTC
- **Updated:** 2026-06-23 19:08 UTC
- **Commit:** `3981fb2`
- **Scope:** `packages/scores/build/postprocessSvg.mjs`
- **Target file hash:** `6ade4988f3233fa7eeeb6eba6ff733b0d3de4f5b743ae670d1e057cb033d00da`
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0
- Tech Debt: 16
- Investigations: 1
- False Positives: 4
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23
- BT-v2 reclassified: 2026-06-17
- bh3 reviewer pass 2026-06-23 (TELE, has-vera) — type-design + silent-failure + code-simplifier, 3/3 productive, 0 false all-clears. 0 defects. Hash changed (`92f409f0`→`6ade4988`) but LOGIC-IDENTICAL: the #600 move (lilypond/→packages/scores/build/) altered only a relative path / line-endings; report line-numbers still match, so the 12 prior TD stand. Coverage re-run confirmed 78.75% stmt / 62.06% branch (unchanged). +4 new RR-only TD (13 href-dedup, 14 wordsLyPath-dedup, 15 PART_INDICES/regex single-source, 16 named tuple type); TD5+TD8 sharpened (paired destructive parse/write hazard, MEDIUM, latent). Reviewers also confirmed the careful spots (findPartIndex strict !==null, URI-catch, dedup conservative skip, isMainModule ENOENT-only) are correctly done. 0 new tickets (#630 build-tooling + sweep default RR-TD).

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
- Malformed percent-encoding in href (the happy path is tested; the catch branch is exercised in-process at `postprocessSvg.test.ts:130-145` (`not.toThrow()` on malformed inputs), not by spawn tests; subprocess runs are not counted by v8 coverage). *(Corrected 2026-07-18, cli.integration hunt.)*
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

- `parseVariables` does not verify that `PART_INDICES[partName]` is defined. (BT-v2 2026-06-17: guard-defended and reclassified — `notePattern`/`wordsPattern` constrain `partName` to the five `PART_INDICES` keys, so the premise is impossible. See False Positives 2.)
- `main()` is tightly coupled to `process.argv` and is only exercised via spawn integration tests. Extracting argument parsing into a testable function would close the coverage gap and make CLI error paths unit-testable. (Tech Debt 12, RR-only.)
- Windows anti-pattern scan produced two false positives (see False Positives 3 and 4).

## Defects

None identified.

## Tech Debt

The 2026-06-17 BT-v2 sweep re-judged every finding against the corrected bar.
This is a build script (`packages/scores/build/`), not user-facing, so any
*broken* finding would be a Tooling bug — but none here is broken in normal use.
Each failure mode needs input the build never generates (a LilyPond SVG/href that
`decodeURIComponent` rejects, a namespace-prefixed `<svg>`, a part name outside
the five), developer error (a wrong CLI path), or a mid-write crash; LilyPond
output and the project's own `.ly` files are the only real inputs. All twelve
below are therefore real-but-not-broken Tech Debt, and each qualifying
improvement is a trivial one-line change that rides along RR-only under the
worth-the-cost rule (#484) — none earns a standalone ticket. Three former Tech
Debt items moved to False Positives (the W04/W07 scanner flags and the
`PART_INDICES` lookup, all guard-defended); three fixed items (CLI guard #555,
shebang #360, `decodeURIComponent` #356) moved to Resolved.

1. **Malformed-href catch block has no observability (line 198).**
   The `catch` block silently sets `href = null` without logging or counting. A build that encounters malformed hrefs completes with no developer breadcrumb. Add `console.warn` with the malformed href value so developers can diagnose upstream data issues. Tracked as Item [#282](https://github.com/wainwright1000/spem-tools/issues/282) (closed). **BT-v2:** RR-only — real, not broken (LilyPond never emits a URI that `decodeURIComponent` rejects, and the anchor is still unwrapped); Q7 maintainability, trivial.

2. **No input file validation.**
   The script calls `readFileSync` without checking that files exist. Missing files raise unhandled exceptions with unhelpful stack traces. **BT-v2:** RR-only — real, not broken (a missing input is developer error / a broken build, not normal use); Q7 maintainability (clearer error), trivial.

3. **Linear search in `findPartIndex` (lines 64-70).**
   Performs O(n) scan of `partMap` for every anchor tag. For scores with thousands of elements this is inefficient. Since `partMap` is sorted by start line, binary search would reduce to O(log n). **BT-v2:** RR-only — does not qualify under Q5: `partMap` has only tens of entries, the call is build-time and low-frequency, and the saving is not discernible without a benchmark.

4. **Hardcoded default edition (line 20).**
   `DEFAULT_SPEM_PATH` is resolved relative to the module directory (`join(__dirname, "..", "src", "Hugh Keyte", "spem.ly")`), so it is cwd-safe. It remains hardcoded to the Hugh Keyte edition; OUP support was previously declined in [#300](https://github.com/wainwmr/spem-player/issues/300) (closed as not_planned). **BT-v2:** RR-only — real, not broken (the only edition the app builds is Hugh Keyte); the improvement (OUP support) is an explicitly declined design decision.

5. **No parse error handling (line 187).**
   `DOMParser.parseFromString` returns a document even on parse failure, potentially containing a `<parsererror>` element. The code should verify that the root element is an `<svg>` before proceeding. **BT-v2:** RR-only — real, not broken (LilyPond emits well-formed SVG; a parse failure needs a corrupted build); Q7 robustness, trivial, pairs with item 6.

   **bh3 sharpening 2026-06-23 (silent-failure, verified against `@xmldom/xmldom` 0.9.10 `lib/dom-parser.js:457-489`).** This item and item 8 (in-place write) are **one paired hazard, severity MEDIUM**, not two trivial ones. With no `onError` passed to `new DOMParser()` (line 187), xmldom routes `warning` and non-fatal `error` levels to `console.error` and **continues**, returning a doc recovered from whatever it could parse; only `fatalError` throws. The transforms then run on that degraded tree and line 261 `writeFileSync(svgPath, ...)` **overwrites the input SVG in place** — so a non-fatal parse error silently replaces a good source with wrong output, traced only by a `console.error` nothing gates on. Still **LATENT** (the real LilyPond/`spem.ly` toolchain emits well-formed SVG, so this is unreachable in a normal build) → RR-only, not a tooling bug; but the blast radius is destructive, so the fix is worth pairing: an `onError` that throws on `error`+`fatalError`, plus the temp-file-then-rename of item 8.

6. **Use `localName` instead of `tagName` for SVG root check (line 247).**
   `svgElem.tagName === "svg"` fails if the SVG element has a namespace prefix (e.g., `<svg:svg>`). `@xmldom/xmldom` returns `localName: "svg"` regardless of prefix, so `svgElem.localName === "svg"` is the correct namespace-resilient check. **BT-v2:** RR-only — real, not broken (LilyPond emits default-namespace `<svg>`, so the check matches in normal use); Q7 robustness, one-line.

7. **Regex patterns assume single-line variable definitions (lines 177-180).**
   `notePattern` and `wordsPattern` anchor to `^` and require `\relative` / `\lyricmode` on the same line as `=`. If a `.ly` file splits the definition across lines, the regex fails. **BT-v2:** RR-only — real, not broken (the project's `spem.ly` keeps these single-line, as the green build proves); the regex is fit for the one input it parses, per the LilyPond-subset convention.

8. **In-place file overwrite with no atomic write (line 260).**
   `writeFileSync(svgPath, output, "utf-8")` overwrites the input file directly. If the process crashes mid-write, the SVG is corrupted. Use a temp-file-and-rename pattern for atomic replacement. **BT-v2:** RR-only — real, not broken (a mid-write crash is a failure scenario, not normal use); no harm-floor (the SVG is a regenerable build artifact, not user work); Q7 robustness. **bh3 2026-06-23:** the destructive in-place write is the second half of item 5's paired hazard — it is what turns a swallowed parse error into a silently-corrupted source. Fix the two together (the temp-file-then-rename here protects the same write that item 5's `onError` guards).

9. **Substring match for href detection (lines 210, 215).**
   `href.includes("spem words.ly")` and `href.includes("spem.ly:")` are substring checks that could match unintended hrefs. Use `endsWith` or a stricter regex for precise path matching. **BT-v2:** RR-only — real, not broken (the only `.ly` files LilyPond references are `spem.ly` and `spem words.ly`, checked words-first); Q7 robustness, trivial.

10. **`postprocessSvg.d.mts` type/JSDoc mismatch on `wordsLyPath` (#555).**
    The declaration says `wordsLyPath?: string` while the JSDoc says `string | null`. Align the declaration with the documented nullable type. (Verified still present 2026-06-17: `.d.mts` says `string`, impl JSDoc says `string | null`.) **BT-v2:** RR-only — real, not broken (the sole caller, `buildScores.mjs`, passes a string, so no consumer is currently misled); Q7 maintainability, one-line.

11. **`isMainModule` JSDoc slightly overclaims (#555).**
    The "never crash the importer" clause is not strictly true — non-ENOENT fs errors rethrow by design. Reword to "ENOENT is treated as not-main; other fs errors propagate". (Partly addressed: the JSDoc now adds "Other fs errors stay loud", but still says "never crash the importer".) **BT-v2:** RR-only — Q7 maintainability (a named case: replacing a misleading comment), one-line.

12. **Refactor `main()` for unit testing (lines 263-302).**
    `main()` reads `process.argv` directly, so the CLI argument-parsing logic is only exercised by spawn integration tests. Extract the parser into a function that accepts an args array, then unit-test the parser and route the result to `postprocessSvg`. **BT-v2:** RR-only — the CLI behaviour is already pinned by the 7 spawn tests (just not counted by v8 coverage), so the gain is marginal (faster tests, coverage attribution); Q7, not worth a standalone ticket. *(Updated 2026-07-18, cli.integration hunt: measured — each error-path spawn re-pays Node bootstrap plus the `@xmldom/xmldom` module load (~0.3-0.8s each, ~2s per suite run on Windows, ~0.5s warm Linux; spem-performance). Extracting the parser converts 6 of 7 spawns to in-process calls, keeping the repro as the sole end-to-end smoke.)* **Judged 2026-07-22 by the cold smell-weigher, confirming the verdict recorded above:** matched none of Q5-Q7, area weight build-tooling; RR: Tech Debt, rides along with adjacent real work.

### 13. Duplicated href-classification blocks (lines 209-221)

The words-branch and notes-branch are near-identical: both run the same `href.match(/:(\d+):\d+:\d+$/)`, the same `if (match)`, and `findPartIndex(Number(match[1]), <map>)` — only the map differs. Pick the map first (`if/else if` preserves the words-first ordering), then run the match once. Removes ~4 duplicated lines and collapses two regex call-sites to one. **bh3 2026-06-23 (code-simplifier, "the strongest finding"):** RR-only — Q6 (a countable reduction), but a small build-tooling change that rides along, not a standalone ticket.

### 14. `wordsLyPath` default derived in two places (lines 175-177, 301)

`join(dirname(<spem>), "spem words.ly")` is computed in both `postprocessSvg` (library default for a null `wordsLyPath`) and `main` (line 301). Since `postprocessSvg` already defaults a null `wordsLyPath`, `main` can pass `wordsPath` straight through (`postprocessSvg(svgPath, spemPath, wordsPath)`) and delete line 301. Behaviour identical. **bh3 2026-06-23 (code-simplifier):** RR-only — Q6, trivial, rides along with item 13.

### 15. `PART_INDICES` and the part-name regex are two sources of truth (lines 21-27 vs 179, 181)

`PART_INDICES` (the five-part record) and the regex capture group `(Soprano|Alto|Tenor|Baritone|Bass)` independently enumerate the same five parts. A future edit that adds a sixth part to one but not the other would push `undefined` as a part index at line 54 → `data-part="undefined"` at line 231, silently. Deriving the regex alternation from `Object.keys(PART_INDICES)` collapses them to one source. **bh3 2026-06-23 (type-design):** RR-only — Q7 (removes the drift class), but currently impossible (the regex *is* the guard, see False Positives 2) and build-tooling, so RR-only (#630). Strengthens the FP2 reasoning by removing the two-source-of-truth root rather than only asserting the regex guards it.

### 16. Positional tuple types are not self-documenting (lines 33, 39, 48, 62)

`[number, number, number]` (start, end, partIndex) and `[number, string, string]` (lineNumber, varName, partName) are positional. Two structurally-similar 3-tuples coexist in `parseVariables`; a future slot-swap edit is a silent positional bug JSDoc tuples will not catch, but a named object type (`{ start, end, partIndex }`) would (a name error, not a position error). A shared `@typedef` would also document the slots across the three functions that use them. **bh3 2026-06-23 (type-design):** RR-only — Q7, latent; the object type is the stronger design but the tuple is defensible at this size.

## Investigations

1. **Verify `DEFAULT_SPEM_PATH` cwd safety.** `resolved`
   The default `spem.ly` path is resolved relative to the module directory (`join(__dirname, "..", "src", "Hugh Keyte", "spem.ly")`), not `process.cwd`. CLI invocation from the repository root and from `packages/scores/build` both succeed, and the unit tests pass. The cwd-safety concern is a false positive.
   **Tracked:** Item [#410](https://github.com/wainwright1000/spem-tools/issues/410)
   - **Resolved 2026-06-15:** `isitabug(packages/scores/build/postprocessSvg.mjs:20): modify-rr — DEFAULT_SPEM_PATH is module-relative and cwd-safe; rr updated with false-positive note.`

## False Positives

1. **DEFAULT_SPEM_PATH cwd-safety concern.** The path is resolved from `__dirname` (derived from `import.meta.url`), so it is independent of `process.cwd`. Verified by CLI runs from two directories and the existing unit tests.

2. **`PART_INDICES` lookup can produce `data-part="undefined"`** (was Tech Debt 17). **Guarded → False Positive (BT-v2 2026-06-17).** `parseVariables` only ever runs with `notePattern` / `wordsPattern`, whose capture group 2 is the literal alternation `(Soprano|Alto|Tenor|Baritone|Bass)` — exactly the five keys of `PART_INDICES`. To match the regex at all, `partName` must be one of those five, so `PART_INDICES[partName]` can never be `undefined`. The regex *is* the guard; the premise ("a future `.ly` introduces a part name that matches the regex but is absent from `PART_INDICES`") is impossible. Not a defect.

3. **Windows anti-pattern W04 on `isMainModule` (line 317)** (was Tech Debt 15). **False Positive (BT-v2 2026-06-17).** The finding is itself a note that a scanner flag should be ignored: `isMainModule` uses `fileURLToPath(importMetaUrl)` to obtain a platform path before comparing with `realpathSync(argv1)`, correctly handling Windows drive letters and relative paths. A flagged-then-cleared scanner hit is not a defect.

4. **Windows anti-pattern W07 on `deduplicatePaths` (lines 100, 112)** (was Tech Debt 16). **False Positive (BT-v2 2026-06-17).** The `Map` keys are SVG path-data (`d` attribute) strings, which are content-case-sensitive; filesystem case-insensitivity is irrelevant. A flagged-then-cleared scanner hit is not a defect.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#300](https://github.com/wainwmr/spem-player/issues/300) — (closed — not_planned) build: postprocessSvg hard-coded to Hugh Keyte, silently fails for OUP scores — **closed**.
- [#356](https://github.com/wainwmr/spem-player/issues/356) — (closed — completed) postprocessSvg.mjs crashes on malformed anchor href via unprotected decodeURIComponent — **closed**.
- [#360](https://github.com/wainwmr/spem-player/pull/360): postprocessSvg `#!/usr/bin/env node` shebang broke Rolldown module import in tests — **merged** (shebang removed).
- [#555](https://github.com/wainwmr/spem-player/issues/555) — (closed — completed) postprocessSvg.mjs CLI entry point silently fails on Windows and relative paths — **closed**.
- Item [#282](https://github.com/wainwright1000/spem-tools/issues/282): postprocessSvg: malformed-href observability — **closed**.
- Item [#283](https://github.com/wainwright1000/spem-tools/issues/283): postprocessSvg: split anchor loop classification + unwrap into two passes — **closed**.
- Item [#410](https://github.com/wainwright1000/spem-tools/issues/410): Verify DEFAULT_SPEM_PATH cwd safety in postprocessSvg — **resolved**.
