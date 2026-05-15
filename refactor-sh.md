- **Generated:** 2026-05-10 09:18 local time
- **Updated:** 2026-05-15 14:17 local time
- **Commit:** 96b905c
- **Scope:** `build/buildScore.sh`, `build/buildAllScores.sh` (replaced by `build/buildScores.mjs`)

## Group-level summary

Both build scripts were created on 2026-05-03 as part of ticket #187 ("Tidy Spem folders"). They replace an older build pipeline that was refactored to support the Hugh Keyte edition directory structure. The scripts are simple but lack error handling, platform compatibility, and argument validation. They also have Windows-style CRLF line endings, which can cause failures on Unix systems.

`buildAllScores.sh` drives the loop over part files; `buildScore.sh` handles the per-file `lilypond` invocation and post-processing. Only Hugh Keyte files are built; the OUP edition is silently skipped.

## File inventory

- `build/buildAllScores.sh` (190 bytes, UTF-8 with CRLF line endings, last modified 2026-05-03 15:53) — Batch driver. Loops over `src/lilypond/Hugh Keyte/**/Choir*.ly` and calls `buildScore.sh` for each.
- `build/buildScore.sh` (526 bytes, UTF-8 with CRLF line endings, last modified 2026-05-03 15:53) — Single-file build. Invokes `lilypond --svg`, then strips `height` and `width` from the first line with `sed`.

## Syntax and shell compatibility

Both scripts are syntactically valid Bash. They were validated conceptually (no `bash -n` could be run locally because WSL is not installed on this Windows machine).

**Line endings:** Both files contain CR+LF sequences (0x0D 0x0A). Shell scripts should use LF-only line endings. When executed directly (via shebang), CRLF can cause a "bad interpreter" error on Unix because the kernel sees `#!/bin/bash\r`. The `package.json` script runs them as `bash ./build/buildAllScores.sh`, which bypasses the shebang and may tolerate CRLF, but this is not guaranteed across all Bash versions.

**Trailing newline:** Neither file ends with a newline character. This is a minor POSIX non-compliance that can cause issues when concatenating or piping files.

## Platform compatibility

The `buildScore.sh` script uses macOS `sed` syntax:

```sh
sed -i '' -E '1,1s/ height="[0-9.]+[a-zA-Z]*"//g; 1,1s/ width="[0-9.]+[a-zA-Z]*"//g' "$svg"
```

On Linux, `sed -i ''` creates a backup file literally named `''` instead of editing in place. On Windows (Git Bash), the behaviour depends on the `sed` implementation. This is a known cross-platform risk.

The scripts also assume `lilypond` is on `PATH` with no version check.

## Error handling

Neither script uses `set -e`, `set -u`, or `set -o pipefail`:

- If `lilypond` fails (missing binary, syntax error in `.ly`), `buildScore.sh` continues to the `sed` step, which may operate on a missing or partially written file.
- If `buildScore.sh` fails, `buildAllScores.sh` continues to the next file in the loop.
- If invoked with no arguments, `buildScore.sh` sets `ly=""` and proceeds with empty values.

## Path and dependency assumptions

- **`lilypond` availability:** No check for `lilypond` on PATH or version compatibility.
- **Directory depth assumption:** `buildScore.sh` extracts edition and type with `cut -d'/' -f3` and `-f4`. This assumes the path is always `src/lilypond/EDITION/TYPE/file.ly`. If the directory structure changes, the extraction silently produces wrong values.
- **Output directory existence:** `lilypond --svg -o "src/scores/$edition/$type/"` assumes the output directory already exists. If it does not, `lilypond` may fail or create unexpected output paths.

## Refactor items

1. **Fix line endings.** Convert both files to LF-only line endings. This can be done with `dos2unix` or by rewriting the files on a Unix system. Consider adding a `.gitattributes` rule (`*.sh text eol=lf`) to prevent future CRLF contamination.

2. **Add trailing newlines.** Ensure both files end with a newline character.

3. **Add `set -euo pipefail`.** This would cause the scripts to fail fast on any error, preventing silent partial builds.

4. **Add argument validation to `buildScore.sh`.** Check that `$1` is non-empty and that the file exists before proceeding:

   ```bash
   if [ -z "$1" ] || [ ! -f "$1" ]; then
     echo "Usage: $0 <lilypond-file>" >&2
     exit 1
   fi
   ```

5. **Add `lilypond` version check.** Verify that `lilypond` is installed and report its version at the start of the build:

   ```bash
   command -v lilypond >/dev/null 2>&1 || { echo "lilypond not found"; exit 1; }
   ```

6. **Cross-platform `sed` fix.** Replace `sed -i ''` with a pattern that works on both macOS and Linux:

   ```bash
   sed -i.bak -E '...' "$svg" && rm -f "$svg.bak"
   ```

   Or use `sed` without `-i` and redirect to a temp file:

   ```bash
   sed -E '1s/ height="[0-9.]+[a-zA-Z]*"//g; 1s/ width="[0-9.]+[a-zA-Z]*"//g' "$svg" > "$svg.tmp" && mv "$svg.tmp" "$svg"
   ```

## Investigation items

1. **`buildAllScores.sh` OUP exclusion.**
**Status (2026-05-15): Resolved by Ticket #94.** The replacement script `build/buildScores.mjs` defaults to `Hugh Keyte` and requires an explicit `--version OUP` flag to build OUP scores. This design choice is documented in the script's `--help` output and in `doc/BUILD.md`.

2. **Script provenance.**
**Status (2026-05-15): Superseded by Ticket #94.** The shell scripts have been replaced by `build/buildScores.mjs`. Any prior build process is no longer relevant to the current pipeline.

3. **CRLF origin.**
**Status (2026-05-15): Moot.** The shell scripts have been deleted as part of Ticket #94. The replacement `build/buildScores.mjs` is a Node.js script with LF line endings.

## Already tracked

- Ticket #187 — "[build]: Tidy Spem folders" (Done or Ready for Main). This is the ticket that introduced both scripts on 2026-05-03.
- **Ticket #94 — "build: generate SVG from lilypond as part of build process" (Review, PR #271).** Replaced both shell scripts with `build/buildScores.mjs`, a cross-platform Node.js script with error handling, mtime caching, and all-notation support.
