# Method: Audit Refactor Reports

```text
audit-refactor-reports
```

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

2. Fan out the per-report read across haiku subagents (the default path).

   Each report is a large read returning a small structured result, and there are
   30+ reports per run, so never read them in the main window. Resolve the
   spawn with the recipe helper (`python scripts/op.py spawn-recipe --need search`)
   and spawn one such subagent per report (or a small batch per subagent),
   each reading ONE report and
   returning only its counts and audit flags. Do not rely on regex to count items:
   they vary (`1.` vs `###` vs prose), which is exactly why this is haiku-shaped
   read-and-understand work, not a script (#422). Each subagent reads its sections
   as written, counts by understanding the content, and returns:

   a. Classify each report with `validate_refactor_report.detect_report_type`:
      `per-file`, `group`, or `grammar`. Grammar reports have a `Scope:`
      header plus grammar-specific detail sections; use the validator's
      grammar required-section set.

   b. Count classification entries: read each classification section
      ("Defects", "Tech Debt", "Investigations", "False Positives",
      "Known / Yeah-We-Know") and count
      numbered items (`1.`, `2.`, ...) or `###` subheadings. "None identified."
      = 0. For Defects, also note how many carry `user-facing` vs `internal`.
      ("Tech Debt" was "Refactor items"; "Investigations" was "Investigation
      items".)

   c. Note each ticketed entry's linked ticket ref `[#NNN](url)`
      (`apply_board_status` annotates it with board status) and each entry's
      section placement (active section vs the `## Resolved` tail). This is how
      disposition is read in v2; there are no disposition tags. See
      `tests-local/what-is-a-bug.md`.

   d. Note the `Generated` date from the header (used as `last_hunt` in stats).

   e. Audit flags for that report: the step-3 issue list (MISSING SECTION, EMPTY
      SECTION, NO LINE REF, VAGUE INVESTIGATION, NO ITEM REF, STALE STATUS,
      SUMMARY PRESENT). The subagent flags these as it reads; only the flags,
      never the report bodies, return to the parent.

   Fan-out is a #359 batch: spawn with `run_in_background`, treat any subagent past
   ~15 minutes as a stall and `TaskStop` it, and on a stopped member re-run it once
   then proceed without it (the gap rule), recording the skipped report. Collect the
   structured returns; only these compact results enter the main window.

3. Quality audit pass.

   These flags are the vocabulary each report's subagent returns (step 2e) as it
   reads; the parent collects them into a flat list:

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

   - `STALE STATUS` — a ticketed entry sits in an active section but its ticket
     is Done/closed (it should roll to `## Resolved`), or it sits in the
     Resolved tail but its ticket is still open. Read status from the
     `apply_board_status` annotation; spot-check a sample, do not query
     every ticket.

   - `SUMMARY PRESENT` — `## Summary` already exists; note it and update rather
     than insert.

   Record each finding as one line: `<report-filename> | <issue-type> | <detail>`

4. Spot-reconcile completion claims against `main`.

   This is the detection backstop for "closed on intent, not on merge" drift.
   When a report claims an item is "Resolved / Fixed in PR #N", "Done", or
   otherwise complete, spot-check a sample against the Spem `main` worktree:

   - Confirm the cited PR is merged to `main` (not merely open or closed
     unmerged). Use `gh pr view <N> --repo wainwmr/spem-player --json state,mergedAt`;
     count it as merged only when `mergedAt` is non-null.

   - Confirm the claimed change is present in the cited file or area on `main`
     (line numbers may have shifted). A closed ticket or merged PR alone is
     not enough; the specific evidence the report cites must be live.

   - For free-text factual claims that are easy to falsify (for example
     "this file is gitignored", "bundles are not tracked", "applied on main"),
     sample a few and check them directly against the repo
     (`git ls-files`, `git check-ignore`, `.gitignore`, `git log`).

   Record each mismatch as one line in the flat findings list:
   `<report-filename> | COMPLETION CLAIM DRIFT | <claim> expected <evidence>, found <reality>`.

   Do this on a small sample per report (for example up to five resolved claims
   plus up to three free-text claims). The goal is to catch systematic drift,
   not to re-verify every closed item. Record these findings only. Do not roll
   an entry to `## Resolved` and do not unroll an entry from it on the basis of
   a spot-reconcile mismatch. Rolling still follows step 5c.

5. Reconcile `## Summary` and roll resolved entries to the tail. These two are
   the housekeeper's sanctioned maintenance — the only place entries are
   relocated. Hand-edits elsewhere only add an entry in place (never move,
   never delete).

   5a. Summary block. Position: immediately after the header bullet list (the
   block ending with `Target file hash:` or `Scope:`), before the first numbered
   section. The canonical template is `method-bug-hunt-6-report.md` step 3
   (eight count lines, `Defects` through `Tech debt filed`, then `Audited`); do
   not restate it here — duplicated templates diverge. If `## Summary` already
   exists, update the section counts and the `Audited` date in place; otherwise
   insert the canonical template.

   Never overwrite `Bugs filed` or `Tech debt filed`: those counts are written
   by `method-bug-hunt-7-tidy.md` step 5 from the findings file. Preserve the
   existing values on every update; write `N/A` for both only when inserting a
   block where no count has ever been recorded.

   5b. Known / Yeah-We-Know. Under BH v5 this is a hand-written classification
   section (a bucket), not a generated index — the bug-hunter writes its
   entries directly. The housekeeper only counts it in the Summary (5a); it
   does not regenerate or rewrite it. See `tests-local/what-is-a-bug.md`.

   5c. Roll resolved entries to the tail. Move a resolved classification entry
   from its section to the `## Resolved` history tail, preserving its full
   text. An entry is resolved when its linked ticket is Done/closed (read from
   the `apply_board_status` annotation), or an rr-only entry has been marked
   resolved in place. Active entries (open ticket, or no resolution) stay put.
   This is the one sanctioned relocation: it keeps the live sections legible
   without losing history (never-delete).

   Ordering dependency: this reads the `apply_board_status` annotation, which
   is only as fresh as the last `apply_board_status` run. Run
   `apply_board_status` before this step, or accept that a ticket closed since
   the last run will not roll until the next audit.

   Do not modify any other part of the report.

6. Update `tests-local/bughunt-stats.json`.

   Keyed by **target name** (e.g. `"build/buildScores.mjs"`) — the same key the
   consumer (`rerank_bughunt.py`, `stats.get(target)`) and ARCH use, **not** the
   report filename. Write or update each entry:

   ```json
   {
     "refactor_items": N,
     "investigation_items": N,
     "bugs_filed": null,
     "ticketable_tech_debt": null,
     "last_audited": "YYYY-MM-DD",
     "last_hunt": "YYYY-MM-DD",
     "report_type": "per-file",
     "reviewer_coverage": "spawned|hand-applied|skipped|unrecorded"
   }
   ```

   `refactor_items` is the **Tech Debt** count and `investigation_items` the
   **Investigations** count: the stats keys keep their old names so
   `rerank_bughunt.py` is unaffected; only the report section names changed.

   `report_type` may be `per-file`, `group`, or `grammar`; preserve the
   validator's classification in the stats entry. `reviewer_coverage`
   follows the report's `- **Reviewers:**` header, the
   shared rule in `validate_refactor_report.extract_reviewer_coverage`:
   `spawned` / `hand-applied` / `skipped` from the header, `unrecorded` for a
   group report or a missing/malformed header.

   Preserve existing entries for reports not processed in this run.
   Preserve existing `bugs_filed` and `ticketable_tech_debt` values if they
   are not null (set by tidy). Preserve an existing `reviewer_coverage` value
   when already set.

7. Validate modified reports.

   Run `validate_refactor_report.py` on each report that was modified.

   ```console
   python scripts/validate_refactor_report.py wiki/refactor-<name>.md
   ```

   Fix any lint errors before committing.

8. Commit to wiki.

   Claim the workspace lock first (a concurrent `update_wiki.py` run or a
   peer's wiki commit would collide), stage only the reports this audit
   changed — never `git add -A` on the shared wiki — and run the commit
   guard before committing:

   ```console
   python ~/.local/bin/lock.py claim <AGENT> wiki --method audit-refactor-reports --step "8 Commit to wiki" --interval 1 --timeout 290
   cd wiki
   git add refactor-<name>.md          # each report this audit modified
   git diff --cached --name-only        # commit guard: ONLY the intended files?
   git commit -m "audit: refresh Summary blocks in refactor reports" && git push
   python ~/.local/bin/lock.py release
   ```

   If the commit guard lists anything beyond the files you staged, stop and
   investigate rather than committing it.

9. Back up `bughunt-stats.json`.

   `tests-local/` is git-excluded in the Spem repo (`.git/info/exclude`), so the
   file is not committed there. It is backed up to spem-tools by `sync_tools.py`
   (run at `bye`); no explicit commit step is needed here.

10. Report.

   Print:

- Total reports processed; count with `## Summary` added vs. updated.
- `bughunt-stats.json`: new entries vs. updated.
- Flat findings list from steps 3 and 4, grouped by issue type.

## Staleness-gated incremental audit (Layer 2, Item #518)

The full audit above is the heavy, periodic pass. The cheap per-boot backstop
is `scripts/refactor_audit_staleness.py`, wired into
`method-project-startup.md` step 1b. It hashes each `wiki/refactor-*.md`,
compares against `tests-local/refactor-report-hashes.json` (keyed by report
filename), and re-validates only the reports whose content changed since their
last validation, reusing `validate_refactor_report.py`. A report's baseline
hash is refreshed only when it passes, so a failing report keeps re-flagging
until fixed. This closes the ad-hoc-edit validation gap (an `isitabug`
Modify-rr write, an `apply-shared` note, a hand annotation) without a fragile
wiki git-hook, complementing the write-time check in `method-isitabug.md`
step 8.1 (Layer 1).
