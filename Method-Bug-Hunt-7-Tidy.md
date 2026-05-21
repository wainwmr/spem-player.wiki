# Method: Bug Hunt — 7 Tidy

Probe cleanup, session file cleanup, Workbench gap items, and Bob post-mortem.

## Steps

1. Delete all probe files.

   ```console
   ls probes/
   rm probes/<probe-files>
   ```

   Verify none remain.

2. Session file cleanup.

   Canonical destinations for files this bug hunt created:

   - Specifications → ticket body (already uploaded) → delete local copy
   - Refactor reports → `wiki/` (already committed) → no local copy remains
   - Probe scripts → deleted in step 1
   - Scratch notes, coverage dumps → delete from `temp/`

   Do not delete method files, `wiki/` files, `scripts/`, or `HANDOVER-*.md` files.

3. Verify working tree.

   ```console
   git status --short
   ```

   Check for unexpected changes. Resolve before ending the session.

4. Process gap review.

   Review the session for steps that were unclear, missing, or caused
   backtracking. For each gap, create a Workbench Meta item:

   ```console
   python scripts/workbench.py add "<title>" --type Meta --source method-bug-hunt-7-tidy
   ```

5. Update the bug hunt queue and refactor report stats.

   Read `tests-local/bughunt-queue.json`. Find the entry for the current target.

   - Set `last_run` to today's date (YYYY-MM-DD).
   - Clear `status` to `""`.
   - Set `priority` to `max(priority across all entries) + 1`.
   - Set `reason` to a one-line summary: `"Scanned YYYY-MM-DD. <N> bugs, <N> tooling, <N> refactor, <N> investigations."`. Use the classification counts from the HANDOVER Findings block.
   - Write the file back.

   Full re-ranking is done at project-startup, not here.

   Then update the refactor report and stats file:

   a. Open `wiki/refactor-<target>.md`. Locate the `## Summary` block
      (inserted by `method-bug-hunt-6-report.md` step 1).

      If it exists: replace `Bugs filed: TBD` with `Bugs filed: N` (from the
      HANDOVER Findings block bug count) and update `Audited:` to today.

      If it does not exist (older report without a Summary block): insert one
      immediately after the header bullet list, before the first `##` section:

      ```text
      ## Summary

      - Refactor items: N
      - Investigation items: N
      - Bugs filed: N
      - Audited: YYYY-MM-DD
      ```

      Use counts from the HANDOVER Findings block.

   b. Commit the report change to the wiki repo:

      ```console
      cd wiki && git add refactor-<target>.md && git commit -m "tidy: update Summary in refactor-<target>.md" && git push
      ```

   c. Write or update `tests-local/bughunt-stats.json` for this target. If the
      file does not exist, create it as an empty JSON object first. Preserve all
      other entries. The entry format:

      ```json
      {
        "refactor_items": N,
        "investigation_items": N,
        "bugs_filed": N,
        "last_audited": "YYYY-MM-DD",
        "last_hunt": "YYYY-MM-DD",
        "report_type": "per-file"
      }
      ```

6. Bob post-mortem.

   Play developer and Bob in alternating turns.

   - **Developer:** "Here is what we found and how the session went."
   - **Bob:** "What would have made this faster or more reliable?"

   Capture candid observations. Do not filter for politeness. Write key
   post-mortem findings to HANDOVER.

7. Next hunt recommendation.

   Assess whether the context built up during this hunt is worth exploiting
   immediately — in this session, or by running `bug-hunt related` before
   the session ends.

   Lead with an honest assessment of context temperature. A hunt that found
   cross-file patterns, revealed unexpected architectural coupling, or produced
   investigation items pointing at adjacent files is hot. A hunt that stayed
   entirely within the target and found nothing pointing outward is not. Be
   specific: "we traced the bar-scroll coupling into MusicScore.ts and know
   exactly where the edge cases are" is a useful signal; "four self-contained
   refactor items, no cross-file threads" is not worth exploiting.

   Things worth drawing on — not exhaustive:

   - Investigation items found: do they name specific adjacent files?
   - Cross-file patterns from the Survey block: which other files share them?
   - Architecture knowledge built up: what else in the same area would benefit
     while that knowledge is live?

   - Files read during the hunt beyond the target itself
   - How long since candidate files were last hunted? (Check
     `tests-local/bughunt-stats.json`.)

   If context is worth exploiting, suggest up to three targets. For each: the
   target, one sentence on why now beats later, and when it was last run.

   Record the recommendation in HANDOVER under `## Next Hunt` — even if the
   answer is "nothing to recommend." This is what `bug-hunt related` reads.

8. Update HANDOVER.

   In the Tidy block, fill in:

   - Probes deleted: yes | no
   - Session files deleted: yes | no
   - Working tree clean: yes | no
   - Workbench items created (list)

   Add post-mortem notes to the Post-mortem notes section.

   Record the next hunt recommendation under `## Next Hunt` (from step 7).

   Update Submethod timings: Tidy and End timestamps.
