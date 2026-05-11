# Bug Hunting Group Plan for Spem Player — Generated SVG Scores

- **Last updated:** 2026-05-04
- **Commit:** `9b6bc37`
- **Scope:** All generated score SVGs in `src/scores/`

## Goal

Systematically audit the generated score SVG corpus for completeness, XML integrity, generated-source desync, and post-processing correctness. Treat the 32 files as a single unit and produce one refactor report.

**Output is a refactor report, not tickets.** Score SVGs are generated artifacts, not source code. User-facing bugs (e.g., missing score page, truncated rendering) are possible but must be proven via browser inspection before ticketing. Until proven, findings stay in the refactor report.

## Classification Principles

1. **User-facing bug.** A score SVG fails to render in `music-score` (e.g., missing file, truncated SVG, wrong bar count). Requires proof: load the affected choir/part in the app and observe the defect. If proven, ticket with full specify template.
2. **Tooling bug.** A score SVG breaks the build pipeline (Vite fails to copy it, or the SVG parser in `MusicScore.ts` crashes on unexpected markup). If the breakage is current, ticket as Type: `bug`, Area: `Tooling`.
3. **Refactor.** Artifact quality issue with no current user or tooling impact: oversized files, missing metadata, inconsistent `viewBox`, unnecessary embedded fonts.
4. **Investigation item.** Anomaly that needs more research before classification. Example: an SVG file is newer than its LilyPond source, suggesting manual editing.

## Scope and Target Files

### In scope

- `src/scores/Hugh Keyte/early/*.svg` — 8 files (Choir I A through Choir IV B)
- `src/scores/Hugh Keyte/modern/*.svg` — 8 files
- `src/scores/OUP/early/*.svg` — 8 files (Choir 1 through Choir 8)
- `src/scores/OUP/modern/*.svg` — 8 files

### Out of scope

- Source `.ly` files (covered by the LilyPond group plan).
- Icon SVGs in `src/svg/` and `src/icons/` (covered by the SVG icons group plan).

## Methodology: Group Recipe

### Step 1: Pre-group report

Query these data sources in parallel:

- `git log --follow` for each target file: frequency of change, last modifier, commit messages.
- File sizes and encoding.
- Structural inventory: which edition and variant each file belongs to.
- mtime comparison: are the SVGs newer or older than their corresponding `.ly` sources?

Report concisely:

- **File inventory:** list with purpose, encoding, last modified, size.
- **Generated freshness:** compare SVG mtime against `.ly` mtime for each pair.
- **Completeness:** are all expected files present? (Hugh Keyte expects 16, OUP expects 16.)
- **Emotional indicators:** inconsistent formatting, mixed line endings, hand-edited vs generated.

### Step 2: Static analysis with checklist

Read each file end to end (or sample key files if the corpus is too large). Apply categories adapted for generated SVGs:

- **XML well-formedness:** Does the file parse as valid XML? Is the SVG namespace declared?
- **Encoding compliance:** All files should be UTF-8 without BOM.
- **Post-processing verification:** The build strips `height` and `width` attributes from the first line. Verify that these attributes are actually absent. If present, the `sed` command in the build script failed.
- **ViewBox and dimensions:** Does each score have a sensible `viewBox`? Are dimensions correct for the intended container?
- **Bar detection compatibility:** `MusicScore.getBars()` parses `translate` attributes on `<g>` elements containing numeric `<tspan>` text. Verify that the SVG markup contains these elements and that they are not near the left edge (which would trigger false matches from clef symbols).
- **Metadata presence:** Does each SVG contain a `<title>` or `<desc>` element? LilyPond can embed metadata; verify it is present and accurate.
- **Font embedding:** Are fonts embedded or referenced? If referenced, do the font families match what the browser expects?
- **File size anomalies:** Unusually small files may be truncated; unusually large files may contain embedded raster images or excessive path data.

For each confirmed finding, document:

- **Category** (from the list above).
- **Files affected** (one or many).
- **Description** (what the markup says now).
- **Circumstance** (exact conditions under which a failure occurs, if any).
- **User-reproducible?** (yes, no, or only programmatically).

### Step 3: Consumption-path verification

For each score SVG, trace how it reaches the application:

1. **Build path:** Does `build/buildAllScores.sh` generate this file? Is it in the correct output directory?
2. **Runtime path:** How does `MusicScore.ts` load the SVG? Is the path constructed from `config.ts` values? Does the filename pattern match the actual files on disk?
3. **Edition wiring:** The application currently loads Hugh Keyte scores. Is there any code path that could load OUP scores? If not, the OUP set is dead data.
4. **Variant wiring:** Does the application correctly switch between `early/` and `modern/` based on the `period` state?

Document the consumption path for each file. Unverified paths become investigation items.

### Step 4: Classify findings

For each confirmed finding, decide:

- **User-facing bug:** Proven rendering failure in the score component. Ticket it.
- **Tooling bug:** Current breakage of build or post-processing. Ticket it.
- **Refactor:** Artifact quality issue with no current impact. Add to the group refactor report.
- **Investigation item:** Suspicious but unconfirmed. Add to the report with a note on what would confirm or rule it out.
- **False positive:** Discard with a one-line note.

### Step 5: Write group refactor report

Create `wiki/refactor-svg-scores.md`. When writing the file, use LF line endings (`newline="\n"` in Python, or ensure the editor saves LF). The wiki has `*.md text eol=lf` in `.gitattributes`; CRLF will cause spurious diffs.

1. **Group-level summary.** What files, what they do, how they relate to the build pipeline and the application.
2. **File inventory.** Description blocks for each file:
   - File path
   - Purpose
   - Encoding
   - Consumption path (loaded by app, built but orphaned, missing from build)
   - Last modified
   - Size
   - Generated freshness (fresh or stale relative to `.ly` source)
3. **Completeness and freshness.** Missing files, stale generated artifacts.
4. **Post-processing integrity.** `height`/`width` stripping, build script effectiveness.
5. **Bar detection compatibility.** SVG structure compatibility with `MusicScore.getBars()`.
6. **XML integrity.** Parse errors, namespace issues.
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
git add refactor-svg-scores.md
git commit -m "Add group refactor report for generated SVG scores"
git push origin master
```

If push fails, stop and ask the user.

### Tidy

1. Delete all session files (working notes, comparison scripts) in `temp/` and `probes/`.
2. Do not delete refactor reports or method files.
3. Verify `git status --short` shows no unexpected changes.

## Constraints

- Do not modify any SVG file content during the audit.
- Do not regenerate scores unless explicitly instructed.
- Do not introduce new dependencies.
- Output is a refactor report, not PRs.

## Differences from per-file bug hunt plan

- Target - One `.ts` source file - Homogeneous group of generated SVG files
- Output - `wiki/refactor-<filename>.md` - `wiki/refactor-svg-scores.md`
- Test coverage - Mandatory section - Omitted (generated artifacts have no tests)
- Call frequency - Mandatory section - Omitted
- Markers - HACK/TODO/BUG/ARGH scan - Omitted (generated files have no comments)
- Attack vectors - Edge-forcing probe tests - Omitted (static artifacts)
- Consumption path - Implicit - Explicit verification required
- Cross-file analysis - Optional - Central (completeness, freshness, edition wiring)
