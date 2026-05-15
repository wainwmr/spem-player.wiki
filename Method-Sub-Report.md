# Submethod: Report

Internal submethod. Called by `method-bug-hunt.md` only.

## Purpose

Write or update the refactor report for the target. Two explicit branches:
per-file and group. Both end with wiki commit and investigation file updates.

---

## Per-file branch

1. Create or update `wiki/refactor-<filename>.md`. Use LF line endings.

2. Header block (required by validator):

   ```markdown
   ---
   Generated: <ISO timestamp>
   Updated: <ISO timestamp>
   Commit: <short hash>
   Scope: <target file path>
   Target file hash: <sha256 of target file>
   ---
   ```

3. Required sections — if a section has no content, write `None identified.`

   a. **File-level summary** — purpose, role in the application, consumption path
   b. **Code character** — style, complexity, emotional indicators
      (frustration markers, unusual comments, signs of past struggle)
   c. **Markers and attack vectors** — mapped markers with ticket links;
      unmapped markers with analysis
   d. **Test coverage** — percentages, untested branches, Must/Should/Skip
      categorisation
   e. **Call frequency** — how often invoked, known hot paths
   f. **Static analysis findings** — from the Opus 4.7 subagent output
   g. **Refactor items** — from classify
   h. **Investigation items** — from classify; link to investigation files
   i. **Already tracked** — ticket links with current board status

4. Validate:

   ```text
   python scripts/validate_refactor_report.py wiki/refactor-<filename>.md
   ```

   Fix any failures before proceeding.

---

## Group branch

1. Create or update `wiki/refactor-<groupname>.md`. Use LF line endings.

2. Header block:

   ```markdown
   ---
   Generated: <ISO timestamp>
   Updated: <ISO timestamp>
   Commit: <short hash>
   Scope: <list of files covered>
   Note: group report — target file hash field not applicable
   ---
   ```

3. Required sections:

   a. **Group-level summary** — what the files are, how they relate
   b. **File inventory** — one block per file: path, purpose, encoding,
      consumption path, last modified
   c. **Static errors** — syntax, encoding, parse failures
   d. **Cross-file inconsistencies** — variant drift, edition divergence,
      desync between source and generated artefacts
   e. **\[Type-specific section\]** — see architecture sub-page for what to check
      for this file type (e.g. voice-part consistency for LilyPond group)
   f. **Refactor items**
   g. **Investigation items**
   h. **Already tracked**

4. Validation note: `validate_refactor_report.py --group` is not yet implemented
   (prerequisite ticket filed). Note this limitation in the report header and
   skip validation for group reports.

---

## Both branches (continue here after per-file or group)

5. Update `scripts/investigations/` files.

   For each investigation item in the report:
   - If a file already exists for this target + finding: check its status.
     - If now resolved: update status to `resolved`.
     - If no longer relevant: update status to `archived`.
   - If new: create a new investigation file.

6. Commit and push to wiki.

   ```text
   cd wiki/
   git add refactor-<name>.md
   git commit -m "bug-hunt: refactor report for <target>"
   git push
   ```

7. Architecture update check.

   Did this session reveal cross-cutting knowledge not in the architecture
   sub-page? (New invariants, previously unknown constraints, cross-file
   dependencies?) If yes: note it in the handover — do not update architecture
   docs mid-session.

8. Update agent handover document.

   ```markdown
   ## Report
   - Path: wiki/refactor-<name>.md
   - Branch: per-file | group
   - Validation: passed | skipped (group) | failed (<reason>)
   - Architecture update needed: yes | no
   - Investigation files updated: <count>
   ```
