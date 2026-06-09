# Method: Audit Refactor Reports

Read every refactor report in `wiki/`, count structured items, insert `## Summary`
blocks, update `tests-local/bughunt-stats.json`, and produce a flat audit findings
list.

## When to call

- On first run: to backfill `## Summary` blocks and create `bughunt-stats.json`.
- Periodically to catch quality drift and keep stats current.
- After bulk edits to reports.

## Steps

1. List all reports.

   ```console
   ls wiki/refactor-*.md
   ```

2. For each report, read the full file. Do not rely on regex to count items —
   read each section as written and count by understanding the content.

   a. Identify report type from the header:

      - Per-file: header contains "Target file hash".
      - Group: header has "Scope:" but no "Target file hash".

   b. Count refactor items: read the "Refactor items" section. Count numbered
      items (`1.`, `2.`, ...) or `###` subheadings. "None identified." = 0.

   c. Count investigation items: same method for "Investigation items" section.

   d. Note the `Generated` date from the header (used as `last_hunt` in stats).

3. Quality audit pass.

   While reading, note these issues in a flat list:

   - `MISSING SECTION` — a required section heading is absent.
   - `EMPTY SECTION` — section heading present but body is only "None identified."
     when substantive content is expected (e.g. Refactor items is empty but the
     Markers section identified attack vectors).

   - `NO LINE REF` — a refactor item describes a bug but gives no file:line
     reference.

   - `VAGUE INVESTIGATION` — an investigation item has no concrete question or
     evidence ("may be an issue" without a specific test or observation).

   - `NO ITEM REF` — an investigation item exists but no `Item #N` link
     (linked or plain-text, including legacy `Workbench #N` from
     pre-2026-05 reports) appears anywhere in the report.

   - `STALE STATUS` — a ticket in "Already tracked" is listed as Todo or In
     Progress but the board shows it Done or closed. Spot-check a sample; do not
     query every ticket.

   - `SUMMARY PRESENT` — `## Summary` already exists; note it and update rather
     than insert.

   Record each finding as one line: `<report-filename> | <issue-type> | <detail>`

4. Insert or update `## Summary` block.

   Position: immediately after the header bullet list (the block ending with
   `Target file hash:` or `Scope:`), before the first numbered section.

   If `## Summary` already exists: update the counts and `Audited` date in place.
   Otherwise insert:

   ```markdown
   ## Summary

   - Refactor items: N
   - Investigation items: N
   - Bugs filed: N/A
   - Audited: YYYY-MM-DD
   ```

   `Bugs filed` is always `N/A` in this method — it is only populated by
   `method-bug-hunt-7-tidy.md` from HANDOVER Findings data.

   Do not modify any other part of the report.

5. Update `tests-local/bughunt-stats.json`.

   Keyed by **target name** (e.g. `"build/buildScores.mjs"`) — the same key the
   consumer (`rerank_bughunt.py`, `stats.get(target)`) and ARCH use, **not** the
   report filename. Write or update each entry:

   ```json
   {
     "refactor_items": N,
     "investigation_items": N,
     "bugs_filed": null,
     "last_audited": "YYYY-MM-DD",
     "last_hunt": "YYYY-MM-DD",
     "report_type": "per-file"
   }
   ```

   Preserve existing entries for reports not processed in this run.
   Preserve existing `bugs_filed` values if they are not null (set by tidy).

6. Validate modified reports.

   Run `validate_refactor_report.py` on each report that was modified.

   ```console
   python scripts/validate_refactor_report.py wiki/refactor-<name>.md
   ```

   Fix any lint errors before committing.

7. Commit to wiki.

   ```console
   cd wiki && git add -A && git commit -m "audit: add Summary blocks to refactor reports" && git push
   ```

8. Back up `bughunt-stats.json`.

   `tests-local/` is git-excluded in the Spem repo (`.git/info/exclude`), so the
   file is not committed there. It is backed up to spem-tools by `sync_tools.py`
   (run at `bye`); no explicit commit step is needed here.

9. Report.

   Print:

   - Total reports processed; count with `## Summary` added vs. updated.
   - `bughunt-stats.json`: new entries vs. updated.
   - Flat findings list from step 3, grouped by issue type.
