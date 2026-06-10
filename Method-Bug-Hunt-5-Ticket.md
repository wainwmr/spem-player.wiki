# Method: Bug Hunt — 5 Ticket

Ticket and PR creation for confirmed bugs and tooling bugs. Skipped if
no bugs or tooling bugs were found in step 4.

## Steps

1. For each confirmed bug or tooling bug.

   a. **Definition check.** Re-read the bug and tooling bug definitions in
      `AGENTS-LOCAL.md` and confirm this finding meets one of them. If not,
      stop — it should not be ticketed as a bug or tooling bug.

   b. **Early duplicate scan.** Check the board for the same symptom before
      drafting.

   c. **Draft specification** using the 11-section template:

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

   d. **Bob review.**

      High risk (full alternating-turns dialogue):
      - "Can I reproduce this from the steps?"
      - "Is the symptom described in terms I would use?"
      - "Is the acceptance criterion something I can verify?"
      - Deeper challenge on root cause and scope.

      Low risk (abbreviated):
      - "Can I reproduce this from the steps?"
      - "Is the symptom described in terms I would use?"
      - "Is the acceptance criterion something I can verify?"
      - If all yes: proceed. Otherwise: revise.

   e. **Late duplicate scan.** Re-check after specification is complete.

   f. If duplicate: post spec as comment on existing ticket. Stop for this bug.

   g. If related: note the dependency. Proceed.

   h. If new: create ticket via `method-ticket.md`.

   i. Move ticket to Specified.

   j. Delete any specification test code from the working tree.

2. Update HANDOVER.

   In the Tickets block, fill in:
   - Created (numbers and titles)
   - Duplicates found (numbers and actions taken)

   Update Submethod timings: Ticket timestamp.
