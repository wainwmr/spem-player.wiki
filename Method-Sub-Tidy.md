# Submethod: Tidy

Internal submethod. Called by `method-bug-hunt.md` only.

## Purpose

Clean up the session artefacts, identify process gaps, and run the Bob
post-mortem. Leave the working tree clean and the method better than you found it.

## Steps

1. Delete probe files.

   ```text
   ls probes/
   ```

   Delete every file created by this bug hunt session. Verify none remain.
   Do not delete probe files from other sessions if any are present — check
   filenames against the target.

2. Clean up session artefacts.

   Delete what this bug hunt created, sending each to its canonical destination:
   - Specifications → already uploaded as ticket body → delete local copy
   - Refactor reports → already committed to wiki/ → no local copy remains
   - Probe scripts → deleted in step 1
   - Scratch notes, coverage dumps, temp outputs → delete from `temp/`

   Do NOT delete: method files, wiki/ files, scripts/, or HANDOVER-*.md files.

3. Verify working tree.

   ```text
   git status --short
   ```

   Should be clean. If not: investigate before closing the session. Unexpected
   changes are a finding, not noise.

4. Adjustment step.

   Review the session for process gaps — steps that were unclear, missing,
   or caused backtracking. For each gap:

   Write a brief note to `scripts/adjustments/YYYY-MM-DD-bughunt-<topic>.md`:
   - One-line title
   - What happened
   - What the fix is (method change, script change, or skill change)

   Append one line to `scripts/ADJUSTMENTS.md`.

   Do not write an adjustment for one-off mistakes or context-loss errors —
   only for repeatable process gaps where the method or tooling was at fault.

5. Bob post-mortem.

   Play developer and Bob in alternating turns:
   - **Developer:** "Here is what we found and how the session went.
     [findings summary, time taken, any backtracking]"
   - **Bob:** "What would have made this faster or more reliable? What were
     the friction points?"

   Be candid. Do not filter for politeness. Capture anything that should
   change the method or tooling.

   Write key findings to the agent handover document.

6. Update agent handover document (final entry).

   ```markdown
   ## Tidy
   - Probes deleted: yes | no | n/a
   - Session files deleted: yes | no
   - Working tree clean: yes | no
   - Adjustments written: <list or "none">
   - End timestamp: <ISO>

   ## Post-mortem notes
   <Bob post-mortem findings>
   ```
