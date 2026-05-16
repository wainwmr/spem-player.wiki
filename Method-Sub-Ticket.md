# Submethod: Ticket

Internal submethod. Called by `method-bug-hunt.md` only, and only when at least
one Bug or Tooling Bug was confirmed in classify.

## Purpose

Specify and create board tickets for confirmed bugs. Bob reviews each
specification before it is filed.

## Steps

0. Determine mode.

   - **Ticket mode** (default): create GitHub issue and move to Specified.
   - **PR mode**: create issue AND open a branch with the fix applied.
   - If the entry command did not specify: ask the user before proceeding.

1. For each confirmed Bug or Tooling Bug:

   a. Early duplicate scan: search board for same symptom + file. If already
      found in classify, skip re-scan.

   b. Draft specification using the 11-section template:

      ```markdown
      1.  Title — ≤ 12 words, verb-first, user-visible symptom
      2.  User-visible symptom — sensory language: "the user sees / hears / cannot"
      3.  Steps to reproduce
      4.  Expected behaviour
      5.  Actual behaviour
      6.  Affected files — with line numbers
      7.  Root cause hypothesis
      8.  Test code — a failing test that proves the bug
      9.  Acceptance criteria — observable, not implementation-specific
      10. Risk and scope — what else might this touch?
      11. Notes — Mark's context, related tickets, open questions
      ```

   c. Bob review — specification pass.

      Play developer and Bob in alternating turns:
      - **Bob:** "Can I reproduce this from the steps?"
      - **Bob:** "Is the symptom described in terms I would use?"
      - **Bob:** "Is the acceptance criterion something I can verify without
        reading code?"
      Revise until Bob is satisfied. Do not file until Bob approves.

   d. Late duplicate scan: re-search after specification is complete — the
      precise language may reveal a match that the early scan missed.

   e. **If duplicate:** post the specification as a comment on the existing
      ticket. Stop — do not create a new ticket.

   f. **If related but not duplicate:** note the dependency in section 11.
      Proceed to create.

   g. **If new:** create the ticket via `tests-local/method-ticket.md`.
      Move to Specified.

   h. **If PR mode:** create a branch, write the fix, write a passing test,
      then run `tests-local/method-publish.md`. Remove probe/test code from
      working tree if not committed to the PR branch.

2. Update agent handover document.

   ```markdown
   ## Tickets
   - Mode: ticket | PR
   - Created: <numbers and titles>
   - Duplicates: <numbers and actions taken>
   - PR branch: <name or "n/a">
   ```
