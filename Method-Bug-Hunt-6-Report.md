# Method: Bug Hunt — 6 Report

Refactor report creation or update, investigation file management, wiki sync,
and architecture update check.

## Per-file branch

1. Create or update `wiki/refactor-<filename>.md`. Use LF line endings.

2. Header block (required fields):

   ```text
   Generated: <YYYY-MM-DD HH:MM>
   Updated: <YYYY-MM-DD HH:MM>
   Commit: <short hash>
   Scope: <target file path>
   Target file hash: <sha256 of target file>
   ```

   Set both `Generated` and `Updated` to the current timestamp (`YYYY-MM-DD HH:MM`)
   on every bug hunt run. On non-bug-hunt edits (post-work updates, re-specs),
   change `Updated` only.

3. Required sections (write "None identified." if a section has no content):

   a. File-level summary (purpose, role, consumption path)
   b. Code character (style, complexity, emotional indicators)
   c. Markers and attack vectors
   d. Test coverage (percentages, untested branches, Must/Should/Skip).
      Note: for tooling files (`build/*.mjs`, `build/*.py`), custom-element
      analysis items (DOM lifecycle, `attributeChangedCallback`, etc.) do not
      apply.
   e. Call frequency (how often invoked, hot paths)
   f. Static analysis findings
   g. Refactor items
   h. Investigation items
   i. Already tracked (ticket links with board status)

## Group branch

1. Create or update `wiki/refactor-<groupname>.md`. Use LF line endings.

2. Header block:

   ```text
   Generated: <YYYY-MM-DD HH:MM>
   Updated: <YYYY-MM-DD HH:MM>
   Commit: <short hash>
   Scope: <list of files covered>
   ```

   Set both `Generated` and `Updated` to the current timestamp on every bug hunt
   run. On non-bug-hunt edits, change `Updated` only.

   No target file hash (group reports are exempt from this field).

3. Required sections (write "None identified." if a section has no content):

   a. Group-level summary (what the files are, how they relate)
   b. File inventory (one block per file: path, purpose, encoding,
      consumption path, last modified)
   c. Static errors (syntax, encoding, parse failures)
   d. Cross-file inconsistencies (variant drift, edition divergence,
      desync between source and generated artefacts)
   e. Type-specific section — see the relevant architecture sub-page for scope
   f. Refactor items
   g. Investigation items
   h. Already tracked

   Note: group report type is auto-detected from the header (absence of
   "Target file hash"). The type-specific section (whose name varies by
   group type) is not enforced by the validator — only the seven named
   sections are checked.

## Both branches

1. Workbench items for investigation findings.

   For each investigation item in the report:
   - If new: create a Workbench Spem item.
   - If a Workbench item for this finding already exists and is now resolved: close it.
   - Legacy (pre-v3): check `scripts/investigations/` for any existing files for
     this target. If resolved: update status to "resolved". If stale: mark "archived".

2. Validate (per-file only until `--group` flag ships).

   ```console
   python scripts/validate_refactor_report.py wiki/refactor-<name>.md
   ```

3. Update `wiki/Home.md` if the report is not already listed.

4. Commit and push to wiki.

   ```console
   cd wiki && git add -A && git commit -m "bug-hunt: update refactor-<name>.md" && git push
   ```

5. Architecture doc update check.

   Did this session reveal cross-cutting knowledge not already on an
   architecture page? If yes: note it in HANDOVER under "Architecture update
   needed: yes" for follow-up. Do not update architecture docs mid-session.

6. Update HANDOVER.

   In the Report block, fill in:
   - Path (wiki/refactor-<name>.md)
   - Validation (passed | failed <reason>)
   - Architecture update needed (yes | no)

   Update Submethod timings: Report timestamp.
