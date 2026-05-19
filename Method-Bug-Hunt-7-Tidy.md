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

5. Update the bug hunt queue.

   Read `tests-local/bughunt-queue.json`. Find the entry for the current target.

   - Set `last_run` to today's date (YYYY-MM-DD).
   - Clear `status` to `""`.
   - Set `priority` to `max(priority across all entries) + 1`.
   - Set `reason` to a one-line summary: `"Scanned YYYY-MM-DD. <N> bugs, <N> tooling, <N> refactor, <N> investigations."`. Use the classification counts from the HANDOVER Findings block.
   - Write the file back.

   Full re-ranking is done at project-startup, not here.

6. Bob post-mortem.

   Play developer and Bob in alternating turns.

   - **Developer:** "Here is what we found and how the session went."
   - **Bob:** "What would have made this faster or more reliable?"

   Capture candid observations. Do not filter for politeness. Write key
   post-mortem findings to HANDOVER.

7. Update HANDOVER.

   In the Tidy block, fill in:
   - Probes deleted: yes | no
   - Session files deleted: yes | no
   - Working tree clean: yes | no
   - Workbench items created (list)

   Add post-mortem notes to the Post-mortem notes section.

   Update Submethod timings: Tidy and End timestamps.
