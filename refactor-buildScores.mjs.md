# Refactor Report: build/buildScores.mjs

- **Generated:** 2026-05-24 11:26 UTC
- **Updated:** 2026-05-31
- **Commit:** 564708e
- **Scope:** build/buildScores.mjs
- **Target file hash:** 25cc87391a0d8a2ae7702f65c3417e348bfbc909a9f7a243cf5411153ca141a0

## Summary

- Refactor items: 9
- Investigation items: 4
- Bugs filed: 0
- Audited: 2026-05-24

## 1. File-level summary

`build/buildScores.mjs` is a Node.js build script that generates SVG musical scores from LilyPond source files. It is invoked via `npm run build:scores` and `npm run prebuild` (with `--skip-if-missing`).

The script:

1. Parses command-line arguments (`--version`, `--notation`, `--choir`, `--skip-if-missing`).
2. Checks for LilyPond installation.
3. Discovers matching `.ly` files under `src/lilypond/<version>/<notation>/` using `globSync`.
4. Builds each score with `lilypond --svg` if the SVG is missing or stale.
5. Post-processes each SVG with `build/postprocessSvg.mjs`.

Following PR [#367](https://github.com/wainwmr/spem-player/pull/367) (ticket [#353](https://github.com/wainwmr/spem-player/issues/353)), `needsRebuild` accepts a precomputed `maxLyMtime` argument from `maxLyMtimeFor(lyDir, versionDir)` rather than re-statting only the per-score `.ly` file. Rebuild detection over-approximates by globbing notation siblings + edition-root includes, so a change to any shared LilyPond include forces a rebuild of all scores that could transitively depend on it. The over-approximation deliberately avoids parsing `\include` directives — simpler, with the trade-off that some rebuilds are wider than strictly necessary.

Consumption path:

- `npm run build:scores` → `node build/buildScores.mjs`
- `npm run prebuild` → `node build/buildScores.mjs --skip-if-missing`

## 2. Code character

The script is procedural and concise (154 lines). It uses a hand-rolled argument parser rather than a library like `minimist` or `commander`. The style is imperative: parse args, construct paths, loop, shell out. No async/await; synchronous `execSync` calls block the event loop for each file.

Emotional indicators: none. The code is straightforward but contains several fragility points around shell command construction, cross-platform assumptions, and argument parsing edge cases.

## 3. Markers and attack vectors

No TODO / FIXME / HACK / BUG / ARGH markers found in this file.

Attack vectors identified from static analysis:

- Unescaped shell metacharacters in `execSync` strings (lines 107, 120).
- ~~Hardcoded executable name `python3` (line 11) — not available on all Windows installations.~~ Tracked by #302.
- Unvalidated user input (`version`, `notation`, `choir`) passed into path construction (lines 93-94, 136-139).
- Boolean flag values (`--notation`, `--version`, `--choir` with no value) treated as valid strings.

Probe confirmation (2026-05-23):

- `--notation` with no value produces `lyDir = src/lilypond/Hugh Keyte/true` and fails with "No LilyPond files found matching: ...".
- `--version` with no value produces `lyDir = src/lilypond/true/early` and fails similarly.
- `--choir` with no value produces pattern `Choir true.ly` and fails similarly.

Probe confirmation (2026-05-24):

- `--choir` with no value still sets `options.choir` to boolean `true` (probe-parseargs-choir-boolean.cjs).
- `--notation=` (empty string) silently falls back to default notations `["early", "modern"]` (probe-parseargs-empty-equals.cjs).
- `--skip-if-missing=false` sets `options["skip-if-missing"]` to truthy string `"false"`, so the flag cannot be explicitly disabled (probe-parseargs-boolean-false.cjs).
- `needsRebuild` returns `false` for an SVG that is newer than its `.ly` but un-post-processed, causing the script to skip it forever (probe-needsrebuild-unpostprocessed.cjs).
- `buildScore` still calls `process.exit(1)` on failure, aborting the entire multi-choir build (probe-exit-on-single-failure.cjs).

## 4. Test coverage

Added 2026-05-28 ([#261](https://github.com/wainwmr/spem-player/issues/261), PR [#396](https://github.com/wainwmr/spem-player/pull/396)): `src/test/buildScores.test.ts` provides Vitest unit tests for `parseArgs` and `buildPattern`. `buildScores.mjs` was refactored to export these helpers (added an `isMain` guard + `main()` wrapper) and a hand-written `.d.mts` ambient types file. Vera cycle 1 deferred a cluster of parser-hardening findings (unknown-flag tolerance, missing-value detection, empty-string acceptance, repeated-flag last-wins, `.d.mts` typing) to Workbench Item [#270](https://github.com/wainwright1000/spem-tools/issues/270).

Untested branches (pre-#261; some now covered, others still gaps tracked under [#270](https://github.com/wainwright1000/spem-tools/issues/270)):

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

A cold rebuild of all 16 Hugh Keyte SVGs (8 early + 8 modern) takes 10+ minutes — roughly 60 seconds per choir for LilyPond plus post-processing. This dominates `npm run ci` after a batch `.ly` edit; the resulting modified-SVG noise in `git status` is expected and can be discarded (`git restore src/scores/`) since rebuilds are functionally equivalent but not byte-identical to the committed versions (LilyPond reorders path definitions and the postprocessor varies staff-line dedup depending on input timing).

## 6. Static analysis findings

No syntax errors. File encoding is ASCII with CRLF line terminators. ESLint ignores this file (build directory is in eslint ignore patterns).

## 7. Refactor items

1. **Shell command injection risk in `execSync` calls (lines 107, 120).**
   The `ly` and `svg` paths are interpolated directly into shell command strings without escaping. A file path containing double quotes, backticks, or dollar signs would break or subvert the shell command. Replace string interpolation with `execSync` array form or use `child_process.spawn` with argument arrays.

2. **No input validation for `version`, `notation`, or `choir`.**
   Values from `process.argv` are passed into `lyDir` and `pattern` without sanitisation. Path traversal (`--version=../../`) or invalid characters could produce unexpected behaviour.

3. **No graceful error handling for `execSync` failures.**
   If `lilypond` or `postprocessSvg.py` exits non-zero on the Nth file, the script throws an unhandled exception. Files 1..N-1 have been generated but not post-processed, leaving `src/scores/` in an inconsistent state. Additionally, `stdio: "inherit"` on the `lilypond` call (line 107) means the actual error output goes to the terminal but is not captured in the `Error` object, making programmatic error reporting cryptic.

4. **`parseArgs` does not normalise flag keys.**
   `parseArgs` stores keys exactly as given. The documented flag is `--skip-if-missing` (kebab-case), which works correctly. If a user passes `--skipIfMissing` (camelCase), it is stored as `skipIfMissing` but `checkLilypond` reads `options["skip-if-missing"]`, so the camelCase variant is silently ignored. Consider normalising keys to kebab-case or rejecting unknown flags.

5. **No timeout on `execSync` calls (lines 61, 107, 120).**
   Could hang indefinitely if LilyPond or Python gets stuck.

6. **`process.exit(1)` on first failure aborts entire batch (lines 115, 123, 146).**
   One failed choir aborts the entire build. No `--continue` option to build remaining scores.

7. **CRLF line endings.**
   The file uses CRLF line terminators. Should be LF for consistency with other source files.

8. **`parseArgs` cannot disable boolean flags via `=false`.**
   Passing `--skip-if-missing=false` sets `options["skip-if-missing"]` to the string `"false"`, which is truthy. The script then behaves as if `--skip-if-missing` was passed without a value. There is no mechanism to explicitly set a boolean flag to false.

9. **Ensure the score output directory exists before invoking LilyPond.**
   The `execSync("lilypond --svg -o \"src/scores/${version}/${notation}/\" ...")` call at line 142 will fail with `fatal error: unable to change directory` if the target directory does not exist — LilyPond does not auto-create it (probed with LilyPond 2.26 on Windows, see `probes/lilypond-mkdir.cjs`). Currently latent because the four target dirs all contain committed SVGs. Fix: `fs.mkdirSync(\`src/scores/${version}/${notation}\`, { recursive: true })` immediately before the `execSync`. Surfaced by investigation of Item [#112](https://github.com/wainwright1000/spem-tools/issues/112).

10. **Centralise `LILYPOND_VERSION` across build workflows.**
    The version is hard-coded as `lilypond-2.26.0` in the PATH exports of `.github/workflows/ci.yml`, `.github/workflows/netlify-preview.yml`, and `netlify.toml`, while the authoritative pin is `LILYPOND_VERSION` in `build/install-lilypond.sh`. A bump that updates the script but misses a workflow's hard-coded path points PATH at a nonexistent dir on the cache-miss path. Give the version a single source so a bump cannot drift.

### Vera-deferred parser-hardening cluster (tracked as Workbench [#270](https://github.com/wainwright1000/spem-tools/issues/270))

From the Vera-261 cycle 1 gate (2026-05-28). All findings sit behind the now-exported `parseArgs` and `buildPattern` helpers; the deferred cluster captures what the new tests do not yet pin.

- **261-08** Unknown flags silently accepted; no allowlist.
- **261-09** Missing-value detection — `parseArgs(["--choir", "--version", "OUP"])` silently yields `{choir: true, version: "OUP"}`.
- **261-10** Empty string values silently accepted.
- **261-11** Repeated-flag last-wins is unpinned.
- **261-12** `.d.mts` types `choir` as `string`, hiding the `boolean` case that the runtime accepts.

## 8. Investigation items

1. **Does lilypond auto-create the output directory?**
   Line 107 passes `-o "src/scores/${version}/${notation}/"` without first ensuring the directory exists. If lilypond does not auto-create directories on all platforms/versions, the script will fail. Verify and, if needed, add `fs.mkdirSync(..., { recursive: true })`.
   Tracked as Item [#112](https://github.com/wainwright1000/spem-tools/issues/112).

   **Resolved 2026-05-27:** Refactor. Probed with the project's required
   LilyPond 2.26 on Windows (`probes/lilypond-mkdir.cjs`): LilyPond does
   **not** auto-create the output directory; it exits with
   `fatal error: unable to change directory to: ...` and status 1. In
   current practice the four target directories
   (`src/scores/Hugh Keyte/{early,modern}/`, `src/scores/OUP/{early,modern}/`)
   exist on every checkout because each contains committed SVGs, so
   `build:scores` works. Latent risk: any new `(version, notation)` pair, or
   a clean rebuild after removing the scores directory, would fail with an
   opaque error. The recommended fix has been promoted to Refactor item 9
   in this report. No board ticket filed (Refactor disposition).

2. **`needsRebuild` ignores postprocessSvg.py changes (lines 83-90).**
   If `postprocessSvg.py` is modified but `.ly` files are unchanged, SVGs will not be rebuilt because only `.ly` mtime is checked. Could lead to stale output.
   Tracked as Item [#136](https://github.com/wainwright1000/spem-tools/issues/136).
   **Resolved 2026-05-28:** Tooling bug — filed as board ticket [#393](https://github.com/wainwmr/spem-player/issues/393). Fix: include `build/postprocessSvg.mjs` mtime in `needsRebuild` check.

3. **`needsRebuild` uses old SVG if previous LilyPond run failed (lines 83-90).**
   If LilyPond fails to generate an SVG but an old one exists, the next run will skip rebuilding if the `.ly` mtime is not newer than the old SVG. Could hide persistent build failures.
   Tracked as Item [#137](https://github.com/wainwright1000/spem-tools/issues/137).
   **Resolved 2026-05-28:** Tooling bug — filed as board ticket [#394](https://github.com/wainwmr/spem-player/issues/394). Fix: delete SVG on Lilypond failure before exiting, matching the postprocessor failure pattern (PR #362).

4. **`needsRebuild` skips un-post-processed SVG after postprocessSvg.py failure.**
   If LilyPond succeeds but `postprocessSvg.py` fails, the SVG exists with a recent mtime. On the next run, `needsRebuild` returns `false` because the `.ly` mtime is not newer than the SVG. The un-post-processed SVG is then skipped forever (until the `.ly` file changes). Verify whether un-post-processed SVGs cause user-visible rendering issues.
   Tracked as Item [#214](https://github.com/wainwright1000/spem-tools/issues/214).
   **Resolved 2026-05-30:** False positive. PR #362 already deletes the SVG on post-processing failure, preventing the stale-SVG scenario. An un-post-processed SVG would cause user-visible rendering issues (missing `data-part` breaks part-dimming, retained dimensions break responsive scaling, leftover anchors interfere with interaction), but the condition is unreachable under normal operation.

## 9. Already tracked

- [#361](https://github.com/wainwmr/spem-player/issues/361) — (closed — completed) Stale SVG skipped after post-processing failure. Fixed in PR [#362](https://github.com/wainwmr/spem-player/pull/362); `postprocessSvg` failure now deletes the unprocessed SVG before re-throwing, so the next build retries it. New test "deletes SVG on post-processing failure" added.
- [#353](https://github.com/wainwmr/spem-player/issues/353) — (closed — completed) Rebuild SVGs when shared LilyPond include files change. Fixed in PR [#367](https://github.com/wainwmr/spem-player/pull/367); `needsRebuild` now takes a precomputed `maxLyMtime` covering notation siblings + edition-root includes. Items [#136](https://github.com/wainwright1000/spem-tools/issues/136) and [#137](https://github.com/wainwright1000/spem-tools/issues/137) both touch `needsRebuild` but remain open — they cover different failure modes (postprocessSvg.py mtime tracking, silent LilyPond failure reuse) not addressed by #353.
- [#261](https://github.com/wainwmr/spem-player/issues/261): Add Vitest tests for buildScores.mjs argument parsing (Todo, specified)
- [#302](https://github.com/wainwmr/spem-player/issues/302): build: buildScores.mjs uses hardcoded python3, breaking on Windows (In Progress)
- [#303](https://github.com/wainwmr/spem-player/issues/303): build: add prerequisite checks for Python and LilyPond to buildScores.mjs (Todo)
- [#306](https://github.com/wainwmr/spem-player/issues/306): buildScores.mjs cryptic failure when `--notation`, `--version`, or `--choir` lack values (Todo)
- Item [#112](https://github.com/wainwright1000/spem-tools/issues/112) — (closed — completed) Does lilypond auto-create output directories or does buildScores.mjs need to ensure they exist?
- Item [#136](https://github.com/wainwright1000/spem-tools/issues/136) — (closed — completed) needsRebuild ignores postprocessSvg.py changes — may produce stale SVG output
- Item [#137](https://github.com/wainwright1000/spem-tools/issues/137) — (closed — completed) needsRebuild may reuse stale SVG if a previous LilyPond run failed silently
- Item [#214](https://github.com/wainwright1000/spem-tools/issues/214) — (closed — completed) buildScores.mjs: needsRebuild skips un-post-processed SVG after postprocessSvg.py failure
