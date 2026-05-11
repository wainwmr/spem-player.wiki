# Bug Hunting Group Plan for Spem Player — Bash Build Scripts

- **Last updated:** 2026-05-04
- **Commit:** `9b6bc37`
- **Scope:** All `.sh` build scripts in `build/`

## Goal

Systematically audit the Bash build script corpus for syntax errors, platform incompatibilities, missing error handling, and path assumptions. Treat the two scripts as a single unit and produce one refactor report.

**Output is a refactor report, not tickets.** Build scripts are tooling, not application logic. Tooling bugs (e.g., build fails on Windows, partial generation due to unhandled errors) are the primary finding category here. User-facing bugs are indirect and require proof that the script failure produced a broken artifact that reached the user.

## Classification Principles

1. **User-facing bug.** A build script produces a corrupted artifact (e.g., un-stripped SVG, wrong score variant) that is deployed and visible to users. Requires proof: identify the bad artifact in `dist/` or `src/scores/` and show the user-visible defect. If proven, ticket with full specify template.
2. **Tooling bug.** A build script fails on the current platform, produces incomplete output, or silently ignores errors. This is the primary expected category. If the breakage is current, ticket as Type: `bug`, Area: `Tooling`.
3. **Refactor.** Script quality issue with no current user or tooling impact: redundant commands, unclear variable names, missing comments, inconsistent quoting.
4. **Investigation item.** Anomaly that needs more research before classification. Example: the script assumes `lilypond` is on PATH but does not check version; a future LilyPond upgrade may break the SVG generation.

## Scope and Target Files

### In scope

- `build/buildScore.sh` — single-score build script
- `build/buildAllScores.sh` — batch build script

### Out of scope

- Any shell scripts in `node_modules/`.
- Git hooks or CI scripts outside `build/`.

## Methodology: Group Recipe

### Step 1: Pre-group report

Query these data sources in parallel:

- `git log --follow` for each target file: frequency of change, last modifier, commit messages.
- File sizes and encoding.
- Platform context: which OS the scripts were written for (macOS `sed -i ''` suggests macOS).

Report concisely:

- **File inventory:** list with purpose, encoding, last modified, size.
- **Execution context:** when are these scripts invoked? By `npm run build:scores`? By hand? By CI?
- **Emotional indicators:** inconsistent formatting, mixed line endings, hand-edited vs generated.

### Step 2: Static analysis with checklist

Read each file end to end. Apply categories adapted for shell scripts:

- **Syntax validity:** Does `bash -n` parse the script without errors? Are there any undefined variables or syntax extensions specific to one shell (e.g., `zsh` vs `bash`)?
- **Encoding compliance:** All files should be UTF-8 without BOM, with LF line endings.
- **Platform compatibility:** The scripts use `sed -i ''`, which is macOS syntax. On Linux, `sed -i ''` creates a backup file named `''`; on Windows (Git Bash/WSL), it may fail or behave differently. Report the exact behaviour on each platform.
- **Error handling:** Does the script use `set -e`, `set -u`, or `set -o pipefail`? If not, does it check exit codes manually? Does a failed `lilypond` invocation stop the script or does the loop continue?
- **Path assumptions:** Are paths hard-coded with forward slashes? Do they assume a specific working directory? Are relative paths resolved correctly regardless of where the script is invoked from?
- **Dependency checks:** Does the script verify that `lilypond` is installed and on PATH? Does it check the version? Does it verify that the input `.ly` files exist before processing?
- **Output idempotency:** If the script is run twice, does it produce the same output? Does it overwrite or append? Does it leave temporary files behind?
- **Argument validation:** Does `buildScore.sh` validate its arguments (choir, part, variant, edition)? Does it provide usage help if invoked incorrectly?

For each confirmed finding, document:

- **Category** (from the list above).
- **Files affected** (one or many).
- **Description** (what the script does now).
- **Circumstance** (exact conditions under which a failure occurs, if any).
- **User-reproducible?** (yes, no, or only programmatically).

### Step 3: Consumption-path verification

For each build script, trace how it is invoked:

1. **npm script path:** Is the script listed in `package.json` scripts (e.g., `build:scores`)? What command runs it?
2. **CI path:** Is the script invoked by GitHub Actions or Netlify build?
3. **Manual path:** Is the script intended to be run by developers directly? Is this documented?
4. **Call chain:** Does `buildAllScores.sh` call `buildScore.sh`, or does it duplicate logic?

Document the invocation path for each script. Unverified paths become investigation items.

### Step 4: Classify findings

For each confirmed finding, decide:

- **User-facing bug:** Proven bad artifact reached production. Ticket it.
- **Tooling bug:** Current script failure or platform incompatibility. Ticket it.
- **Refactor:** Script quality issue with no current impact. Add to the group refactor report.
- **Investigation item:** Suspicious but unconfirmed. Add to the report with a note on what would confirm or rule it out.
- **False positive:** Discard with a one-line note.

### Step 5: Write group refactor report

Create `wiki/refactor-sh.md`. When writing the file, use LF line endings (`newline="\n"` in Python, or ensure the editor saves LF). The wiki has `*.md text eol=lf` in `.gitattributes`; CRLF will cause spurious diffs.

1. **Group-level summary.** What files, what they do, how they relate to the build pipeline.
2. **File inventory.** Description blocks for each file:
   - File path
   - Purpose
   - Encoding and line endings
   - Invocation path (npm script, CI, manual)
   - Last modified
   - Size
3. **Syntax and shell compatibility.** Parse errors, non-portable constructs.
4. **Platform compatibility.** macOS-specific commands, Windows/Git Bash behaviour.
5. **Error handling.** Missing `set -e`, unhandled `lilypond` failures, loop continuation on error.
6. **Path and dependency assumptions.** Hard-coded paths, missing `lilypond` version checks.
7. **Refactor items.** Brief description plus recommended fix.
8. **Investigation items.** Suspicious but unconfirmed. Note what would be needed to confirm or rule them out.
9. **Already tracked.** Bugs or tickets already covering these files, with ticket numbers.

If a section has no content, write "None identified." Do not omit sections.

#### Header block at the top of the file

```markdown
- **Generated:** YYYY-MM-DD HH:MM local time
- **Updated:** YYYY-MM-DD HH:MM local time
- **Commit:** <short git rev-parse HEAD>
- **Scope:** <list of files covered>
```

Get the current local time from the system: `[System.DateTime]::Now.ToString("yyyy-MM-dd HH:mm:ss")`. Do not use cached or assumed times.

After writing the report, validate it with the refactor report validator if appropriate. Group reports may fail a per-file validator; note the limitation in the header and move on.

Then commit and push:

```console
cd wiki
git add refactor-sh.md
git commit -m "Add group refactor report for Bash build scripts"
git push origin master
```

If push fails, stop and ask the user.

### Tidy

1. Delete all session files (working notes, schema dumps, comparison scripts) in `temp/` and `probes/`.
2. Do not delete refactor reports or method files.
3. Verify `git status --short` shows no unexpected changes.

## Constraints

- Do not modify any script file content during the audit.
- Do not run the scripts unless explicitly instructed (LilyPond may not be installed).
- Do not introduce new dependencies.
- Output is a refactor report, not PRs.

## Differences from per-file bug hunt plan

- Target - One `.ts` source file - Homogeneous group of shell scripts
- Output - `wiki/refactor-<filename>.md` - `wiki/refactor-sh.md`
- Test coverage - Mandatory section - Omitted (scripts have no tests)
- Call frequency - Mandatory section - Omitted
- Markers - HACK/TODO/BUG/ARGH scan - Retained (shell scripts support comments)
- Attack vectors - Edge-forcing probe tests - Omitted (scripts are tooling, not user-facing logic)
- Consumption path - Implicit - Explicit verification required
- Cross-file analysis - Optional - Central (single-script vs batch-script logic duplication)
