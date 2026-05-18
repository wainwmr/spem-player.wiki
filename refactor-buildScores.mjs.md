# Refactor Report: build/buildScores.mjs

- **Generated:** 2026-05-18 09:28 UTC
- **Updated:** 2026-05-18 09:28 UTC
- **Commit:** 60350ba
- **Scope:** build/buildScores.mjs
- **Target file hash:** e6846d52a07102585f2d74b6f790cfba523fd7f4b3e81384e3e826a1b6cdc421

## 1. File-level summary

`build/buildScores.mjs` is a Node.js build script that generates SVG musical scores from LilyPond source files. It is invoked via `npm run build:scores`.

The script:

1. Parses command-line arguments (`--version`, `--notation`, `--choir`).
2. Discovers matching `.ly` files under `src/lilypond/<version>/<notation>/` using `globSync`.
3. Invokes `lilypond --svg` for each file to generate raw SVG output.
4. Invokes `build/postprocessSvg.py` to strip dimensions and annotate each generated SVG.

Consumption path: `npm run build:scores` → `node build/buildScores.mjs` (direct execution, never imported).

## 2. Code character

The script is concise (69 lines) and procedural. It uses a hand-rolled argument parser rather than a library like `minimist` or `commander`. The style is imperative: parse args, construct paths, loop, shell out. No async/await; synchronous `execSync` calls block the event loop for each file.

Emotional indicators: none. The code is straightforward but contains several fragility points around shell command construction and cross-platform assumptions.

## 3. Markers and attack vectors

No TODO / FIXME / HACK / BUG / ARGH markers found in this file.

Attack vectors identified from static analysis:

- Unescaped shell metacharacters in `execSync` strings (lines 61, 66).
- Hardcoded executable name `python3` (line 66) — not available on Windows.
- Unvalidated user input (`version`, `notation`, `choir`) passed into path construction (lines 40-46).

## 4. Test coverage

No test file exists for this script. Ticket #261 tracks adding Vitest tests for argument parsing.

Coverage: 0% (no tests).

Untested branches:

- `--key=value` vs `--key value` vs `--flag` argument forms.
- Empty string values for `version` or `notation`.
- Invalid or non-existent `choir` values.
- `globSync` returning zero matches.
- `execSync` throwing due to missing `lilypond` or `python3`.
- `execSync` throwing mid-loop (partial build state).

Categorisation:

- Must: argument parsing edge cases, error paths.
- Should: shell command construction with special characters.
- Skip: integration tests that require a real LilyPond installation.

## 5. Call frequency

This script is invoked manually by developers when LilyPond sources change. It is not part of the standard `npm run build` pipeline (which bundles the application but does not regenerate scores). Call frequency is low — typically only when editing `src/lilypond/**/*.ly` or adding a new edition/notation variant.

## 6. Static analysis findings

No syntax errors. No encoding issues. ESLint ignores this file (build directory is in eslint ignore patterns).

## 7. Refactor items

1. **Shell command injection risk in `execSync` calls (lines 61, 66).**
   The `ly` and `svg` paths are interpolated directly into shell command strings without escaping. A file path containing double quotes, backticks, or dollar signs would break or subvert the shell command. Replace string interpolation with `execSync` array form or use `shell-quote` / `child_process.spawn` with argument arrays.

2. **No input validation for `version`, `notation`, or `choir`.**
   Values from `process.argv` are passed into `lyDir` and `pattern` without sanitisation. Path traversal (`--version=../../`) or invalid characters could produce unexpected behaviour.

3. **No graceful error handling for `execSync` failures.**
   If `lilypond` or `postprocessSvg.py` exits non-zero on the Nth file, the script throws an unhandled exception. Files 1..N-1 have been generated but not post-processed, leaving `src/scores/` in an inconsistent state.

## 8. Investigation items

1. **Does lilypond auto-create the output directory?**
   Line 61 passes `-o "src/scores/${version}/${notation}/"` without first ensuring the directory exists. If lilypond does not auto-create directories on all platforms/versions, the script will fail. Verify and, if needed, add `fs.mkdirSync(..., { recursive: true })`.

## 9. Already tracked

- #261: Add Vitest tests for buildScores.mjs argument parsing (Todo, specified)
- #302: build: buildScores.mjs uses hardcoded python3, breaking on Windows (Todo) — created during this session
