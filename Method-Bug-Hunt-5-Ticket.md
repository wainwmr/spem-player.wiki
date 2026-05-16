# Method: Bug Hunt — 5 Ticket

Ticket and PR creation for confirmed bugs and tooling bugs. Skipped if
no bugs or tooling bugs were found in step 4.

## Steps

0. Determine mode.

   - If `--pr` flag was set at entry: **PR mode**
   - Otherwise: **ticket mode** (default)

   Mode is already recorded in HANDOVER from step 1 (start).

1. For each confirmed bug or tooling bug.

   a. **Early duplicate scan.** Check the board for the same symptom before
      drafting.

   b. **Draft specification** using the 11-section template:

      1. Title (≤ 12 words, verb-first, user-visible symptom)
      2. User-visible symptom (sensory language: "the user sees / hears / cannot")
      3. Steps to reproduce
      4. Expected behaviour
      5. Actual behaviour
      6. Affected files (with line numbers)
      7. Root cause hypothesis
      8. Test code (failing test that proves the bug)
      9. Acceptance criteria (observable, not implementation-specific)
      10. Risk and scope (what else might this touch?)
      11. Notes (Mark's context, related tickets, open questions)

   c. **Bob review.**

      High risk or PR mode (full alternating-turns dialogue):
      - "Can I reproduce this from the steps?"
      - "Is the symptom described in terms I would use?"
      - "Is the acceptance criterion something I can verify?"
      - Deeper challenge on root cause and scope.

      Low risk and ticket mode (abbreviated):
      - "Can I reproduce this from the steps?"
      - "Is the symptom described in terms I would use?"
      - "Is the acceptance criterion something I can verify?"
      - If all yes: proceed. Otherwise: revise.

   d. **Late duplicate scan.** Re-check after specification is complete.

   e. If duplicate: post spec as comment on existing ticket. Stop for this bug.

   f. If related: note the dependency. Proceed.

   g. If new: create ticket via `method-ticket.md`.

   h. Move ticket to Specified.

   i. **If PR mode:** create branch, write fix, write passing test, then run
      `method-publish.md`.

   j. Delete any specification test code from the working tree if it was not
      committed to a PR branch.

2. Update HANDOVER.

   In the Tickets block, fill in:
   - Created (numbers and titles)
   - Duplicates found (numbers and actions taken)
   - Mode (ticket / PR)

   Update Submethod timings: Ticket timestamp.
