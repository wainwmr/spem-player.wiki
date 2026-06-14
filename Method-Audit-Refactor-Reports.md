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

   b. Count classification entries: read each classification section
      ("Defects", "Tech Debt", "Investigations", "False Positives") and count
      numbered items (`1.`, `2.`, ...) or `###` subheadings. "None identified."
      = 0. For Defects, also note how many carry `user-facing` vs `internal`.
      ("Tech Debt" was "Refactor items"; "Investigations" was "Investigation
      items".)

   c. Note each entry's disposition tag (`open`, `fixed #NNN`, `accepted:`,
      `resolved`): these drive the Known index (step 4b) and the roll to the
      Resolved tail (step 4c).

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

   - `MISSING TAG` — a classification entry (Defects, Tech Debt, Investigations,
     False Positives) carries no backtick-wrapped disposition tag.

   - `STALE STATUS` — an entry tagged `open #NNN` or `fixed #NNN` disagrees with
     the board: `open #NNN` but the ticket is Done/closed (should be `fixed`), or
     `fixed #NNN` but the ticket is still open. Spot-check a sample; do not query
     every ticket.

   - `SUMMARY PRESENT` — `## Summary` already exists; note it and update rather
     than insert.

   Record each finding as one line: `<report-filename> | <issue-type> | <detail>`

4. Reconcile `## Summary`, regenerate the Known index, and roll resolved
   entries to the tail. These three are the housekeeper's sanctioned
   maintenance — the only place entries are relocated or indexes regenerated.
   Hand-edits elsewhere only add or retag an entry in place (never move, never
   delete).

   4a. Summary block. Position: immediately after the header bullet list (the
   block ending with `Target file hash:` or `Scope:`), before the first numbered
   section. If `## Summary` already exists, update the counts and `Audited` date
   in place; otherwise insert:

   ```markdown
   ## Summary

   - Defects: N (user-facing: N, internal: N)
   - Tech Debt: N
   - Investigations: N
   - False Positives: N
   - Dispositions: open N, fixed N, accepted N, resolved N
   - Bugs filed: N/A
   - Audited: YYYY-MM-DD
   ```

   `Bugs filed` is always `N/A` in this method — it is only populated by
   `method-bug-hunt-7-tidy.md` from HANDOVER Findings data.

   4b. Known / Yeah-We-Know index. Regenerate the `## Known / Yeah-We-Know`
   section as a fresh index of every Defect tagged `accepted`: one line per
   accepted Defect, quoting its text and its `accepted: <reason>`. This is a
   generated view — overwrite it wholesale from the current `accepted` tags;
   never hand-curate it. If no Defect is accepted, write "None identified."

   4c. Roll resolved entries to the tail. Move every classification entry tagged
   `fixed #NNN` or `resolved` from its section to the `## Resolved` history tail,
   preserving its full text and tag. This is the one sanctioned relocation: it
   keeps the live classification sections legible without losing history
   (never-delete). Entries tagged `open`, `open #NNN`, or `accepted:` stay in
   place.

   Do not modify any other part of the report.

   <!-- BEGIN guard_mark_visibility (Item #519, Epic #481) -->

   4d. Mirror accepted user-facing defects to Mark (guard (a)). The accepted
   Defects regenerated into the Known index (4b) must stay auditable by Mark,
   so `scripts/accepted_defects_mirror.py` mirrors every Defect tagged both
   `user-facing` and `accepted` into Mark's sight. Scope is user-facing only;
   internal accepts never reach his board.

   Run it **plan-only** as part of the audit (no flag): it reports how many
   accepts would mirror and writes nothing, so it is safe on every audit and
   never touches Mark's board.

   ```console
   python scripts/accepted_defects_mirror.py
   ```

   When the plan shows accepts owed, perform the outward write
   **deliberately, under the workspace lock**. It mutates two shared
   resources (Mark's board and the script's dedup state); the lock plus the
   dedup state keep it idempotent even if two agents' audits collide.

   ```console
   python ~/.local/bin/lock.py claim <AGENT> <branch> --method audit-refactor-reports --step "4d Mirror to Mark"
   python scripts/accepted_defects_mirror.py --apply
   python ~/.local/bin/lock.py release
   ```

   The mechanism is flag-switchable in the script's `guard_mark_visibility`
   block: default **a2** (one rolling issue on `wainwmr/spem-player`,
   lazy-created on the first accept and closed `not planned` so it sits in
   Mark's closed-issue history with a working Reopen, appended thereafter);
   **a1** writes a wiki digest instead; **off** disables it. Drop the guard
   by deleting this block, the script, and its test.

   <!-- END guard_mark_visibility -->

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

   `refactor_items` is the **Tech Debt** count and `investigation_items` the
   **Investigations** count: the stats keys keep their old names so
   `rerank_bughunt.py` is unaffected; only the report section names changed.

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
