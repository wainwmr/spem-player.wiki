Tickets in **Todo** are assessed and specified before work begins. The agent runs the `specify` command against a ticket (or tickets) and produces a specification that a developer can implement from directly.

## The Specify Method

The full procedure lives at [Method: Specify](Method-Specify). In summary:

1. **Verify the ticket exists.** Cross-check against the live board. Do not trust local files for issue numbers. List your own open PRs and flag any overlap to Bob in Step 6.
2. **Determine spec or re-spec.** If the ticket is in **Todo** with no `specified` label and no existing specification comment, treat as a new specification. Otherwise treat as re-specification and read the existing specification first.
3. **Read prior investigation, then source code.** For every file the ticket touches, read the group's refactor report first, then the ticket, comments, and relevant source. Do not re-discover what is already documented.
4. **Late duplicate scan.** With technical detail now available, search open board items again. If the root cause, function, and fix are identical to an existing ticket, post the draft on the original and recommend closing the current ticket as a duplicate.
5. **Ensure board fields are populated.** Run the ensure-board-fields method. Infer Type, Area, and Difficulty from the context gathered above if they are missing.
6. **Consult Bob.** Bob gives recommendations on root cause strength, test plan specificity, observable-outcome testing, scope control, minimal change, and PR overlap bundling. Kimi translates each recommendation into a concrete action mapped to a subsequent step, records the mapping in `temp/HANDOVER.md`, and proceeds. The user is never asked to answer Bob's questions.
7. **Write the specification** using the template matched to the ticket's type and Difficulty.

   **Posting rules:** Edit permission is confirmed on Mark's repository. Update the issue body in place if the specification is concise, preserving Mark's original context at the top. If the specification is long enough to bury the original description, post it as a top-level comment instead and add a summary to the issue body. For re-specification, post a comment titled **Re-specification** containing only the delta: new findings, corrected root cause, revised scope, withdrawn recommendations, and updated test plan.

8. **Apply the `specified` label.** Do **not** change the board status; the item remains in **Todo**.
9. **Delete temporary files** created during specification.

## Quality Feedback Loop

A specification is a hypothesis. If a PR based on it is later rejected because the specification was incomplete, wrong, or led to poor tests, update the specification comment with a delta and record the adjustment in `temp/HANDOVER.md`. Link the adjustment to the ticket so future `redo-pr` sessions can trace the root cause.

## If Blocked by a Question for Mark

Post a comment with the question, sign it with `Kimi.` on a new line at the end, add the `question` label, at-mention `@wainwmr`, and leave the status as **Todo**.

## Templates

Use the template that matches the ticket's nature, not just its Difficulty:

- [XS / S template](Specification-Template-XS-S) — for small fixes, clean-ups, configuration changes, and single-file refactors.
- [M / L template](Specification-Template-M-L) — for structural changes, new features, cross-file refactors, or bugs with non-obvious root causes.
- [Architectural template](Specification-Template-Architectural) — for repository restructuring, build pipeline changes, technology choices, dependency migrations, and decisions about data ownership or copyright. Applies to all Difficulties.

**How to decide:**

1. If the ticket's primary output is a decision, use the Architectural template.
2. If the primary output is code changes to fix a bug or implement a feature, use XS/S or M/L based on Difficulty.
3. If unsure, default to the more detailed template.

All three templates require the same rigour; the difference is shape. An XS ticket needs precise root cause and test plan, not a twelve-section dissertation. An architectural ticket needs options, trade-offs, and pilot verification, not bug-report mechanics.
