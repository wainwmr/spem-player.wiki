# Refactor Report: build/buildScores.mjs

- **Generated:** 2026-05-18 09:28 UTC
- **Updated:** 2026-05-23 22:52 UTC
- **Commit:** 12bc5b3
- **Scope:** build/buildScores.mjs
- **Target file hash:** 860673a2a30b67d2b6b076b58bc87c54f5e9e24e4166fdd24d24421254e3332a

## Summary

- Refactor items: 7
- Investigation items: 4
- Bugs filed: 0
- Audited: 2026-05-23

## 1. File-level summary

`build/buildScores.mjs` is a Node.js build script that generates SVG musical scores from LilyPond source files. It is invoked via `npm run build:scores` and `npm run prebuild` (with `--skip-if-missing`).

The script:

1. Parses command-line arguments (`--version`, `--notation`, `--choir`, `--skip-if-missing`).
2. Checks for LilyPond installation.
3. Discovers matching `.ly` files under `src/lilypond/<version>/<notation>/` using `globSync`.
4. Builds each score with `lilypond --svg` if the SVG is missing or stale.
5. Post-processes each SVG with `build/postprocessSvg.py`.

Consumption path:

- `npm run build:scores` → `node build/buildScores.mjs`
- `npm run prebuild` → `node build/buildScores.mjs --skip-if-missing`

## 2. Code character

The script is procedural and concise (124 lines). It uses a hand-rolled argument parser rather than a library like `minimist` or `commander`. The style is imperative: parse args, construct paths, loop, shell out. No async/await; synchronous `execSync` calls block the event loop for each file.

Emotional indicators: none. The code is straightforward but contains several fragility points around shell command construction, cross-platform assumptions, and argument parsing edge cases.

## 3. Markers and attack vectors

No TODO / FIXME / HACK / BUG / ARGH markers found in this file.

Attack vectors identified from static analysis:

- Unescaped shell metacharacters in `execSync` strings (lines 78, 90).
- ~~Hardcoded executable name `python3` (line 90) — not available on all Windows installations.~~ Tracked by #302.
- Unvalidated user input (`version`, `notation`, `choir`) passed into path construction (lines 64, 107-110).
- Boolean flag values (`--notation`, `--version`, `--choir` with no value) treated as valid strings.

Probe confirmation (2026-05-23):

- `--notation` with no value produces `lyDir = src/lilypond/Hugh Keyte/true` and fails with "No LilyPond files found matching: ...".
- `--version` with no value produces `lyDir = src/lilypond/true/early` and fails similarly.
- `--choir` with no value produces pattern `Choir true.ly` and fails similarly.

## 4. Test coverage

No test file exists for this script. Ticket #261 tracks adding Vitest tests for argument parsing.

Coverage: 0% (no tests).

Untested branches:

- `--key=value` vs `--key value` vs `--flag` argument forms.
- Empty string values for `version` or `notation`.
- Boolean values for `version`, `notation`, or `choir` (e.g. `--notation` with no value).
- Invalid or non-existent `choir` values.
- `globSync` returning zero matches.
- `execSync` throwing due to missing `lilypond` or `python3`.
- `execSync` throwing mid-loop (partial build state).
- `needsRebuild` with missing or stale SVG.

Categorisation:

- Must: argument parsing edge cases, error paths.
- Should: shell command construction with special characters.
- Skip: integration tests that require a real LilyPond installation.

## 5. Call frequency

This script is invoked manually by developers when LilyPond sources change, and automatically via `prebuild` during `npm run build`. Call frequency is low — typically only when editing `src/lilypond/**/*.ly` or adding a new edition/notation variant.

## 6. Static analysis findings

No syntax errors. File encoding is ASCII with CRLF line terminators. ESLint ignores this file (build directory is in eslint ignore patterns).

## 7. Refactor items

1. **Shell command injection risk in `execSync` calls (lines 78, 90).**
   The `ly` and `svg` paths are interpolated directly into shell command strings without escaping. A file path containing double quotes, backticks, or dollar signs would break or subvert the shell command. Replace string interpolation with `execSync` array form or use `child_process.spawn` with argument arrays.

2. **No input validation for `version`, `notation`, or `choir`.**
   Values from `process.argv` are passed into `lyDir` and `pattern` without sanitisation. Path traversal (`--version=../../`) or invalid characters could produce unexpected behaviour.

3. **No graceful error handling for `execSync` failures.**
   If `lilypond` or `postprocessSvg.py` exits non-zero on the Nth file, the script throws an unhandled exception. Files 1..N-1 have been generated but not post-processed, leaving `src/scores/` in an inconsistent state.

4. **`parseArgs` does not normalise flag keys.**
   `parseArgs` stores keys exactly as given. The documented flag is `--skip-if-missing` (kebab-case), which works correctly. If a user passes `--skipIfMissing` (camelCase), it is stored as `skipIfMissing` but `checkLilypond` reads `options["skip-if-missing"]`, so the camelCase variant is silently ignored. Consider normalising keys to kebab-case or rejecting unknown flags.

5. **No timeout on `execSync` calls (lines 41, 78, 90).**
   Could hang indefinitely if LilyPond or Python gets stuck.

6. **`process.exit(1)` on first failure aborts entire batch (lines 85, 93, 116).**
   One failed choir aborts the entire build. No `--continue` option to build remaining scores.

7. **CRLF line endings.**
   The file uses CRLF line terminators. Should be LF for consistency with other source files.

## 8. Investigation items

1. **Does lilypond auto-create the output directory?**
   Line 78 passes `-o "src/scores/${version}/${notation}/"` without first ensuring the directory exists. If lilypond does not auto-create directories on all platforms/versions, the script will fail. Verify and, if needed, add `fs.mkdirSync(..., { recursive: true })`.
   Tracked as Item [#112](https://github.com/wainwright1000/spem-tools/issues/112).

2. **`needsRebuild` ignores postprocessSvg.py changes (lines 53-60).**
   If `postprocessSvg.py` is modified but `.ly` files are unchanged, SVGs will not be rebuilt because only `.ly` mtime is checked. Could lead to stale output.
   Tracked as Item [#136](https://github.com/wainwright1000/spem-tools/issues/136).

3. **`needsRebuild` uses old SVG if previous LilyPond run failed (lines 53-60).**
   If LilyPond fails to generate an SVG but an old one exists, the next run will skip rebuilding if the `.ly` mtime is not newer than the old SVG. Could hide persistent build failures.
   Tracked as Item [#137](https://github.com/wainwright1000/spem-tools/issues/137).

4. **`needsRebuild` skips un-post-processed SVG after postprocessSvg.py failure.**
   If LilyPond succeeds but `postprocessSvg.py` fails, the SVG exists with a recent mtime. On the next run, `needsRebuild` returns `false` because the `.ly` mtime is not newer than the SVG. The un-post-processed SVG is then skipped forever (until the `.ly` file changes). Verify whether un-post-processed SVGs cause user-visible rendering issues.
   Tracked as Item [#214](https://github.com/wainwright1000/spem-tools/issues/214).

## 9. Already tracked

- [#261](https://github.com/wainwmr/spem-player/issues/261): Add Vitest tests for buildScores.mjs argument parsing (Todo, specified)
- [#302](https://github.com/wainwmr/spem-player/issues/302): build: buildScores.mjs uses hardcoded python3, breaking on Windows (In Progress)
- [#303](https://github.com/wainwmr/spem-player/issues/303): build: add prerequisite checks for Python and LilyPond to buildScores.mjs (Todo)
- [#306](https://github.com/wainwmr/spem-player/issues/306): buildScores.mjs cryptic failure when --notation, --version, or --choir lack values (Todo)
- Item [#112](https://github.com/wainwright1000/spem-tools/issues/112) — (Todo) Does lilypond auto-create output directories or does buildScores.mjs need to ensure they exist?
- Item [#136](https://github.com/wainwright1000/spem-tools/issues/136) — (Todo) needsRebuild ignores postprocessSvg.py changes — may produce stale SVG output
- Item [#137](https://github.com/wainwright1000/spem-tools/issues/137) — (Todo) needsRebuild may reuse stale SVG if a previous LilyPond run failed silently
- Item [#214](https://github.com/wainwright1000/spem-tools/issues/214) — (Todo) buildScores.mjs: needsRebuild skips un-post-processed SVG after postprocessSvg.py failure
