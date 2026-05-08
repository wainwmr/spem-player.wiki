Tickets in **Todo** are assessed and specified before work begins. The agent runs the `specify` command against a ticket (or tickets) and produces a specification that a developer can implement from directly.

## The Specify Method

The full procedure lives at [Method: Specify](Method-Specify). In summary:

1. Verify the issue exists on the board and is not debris.
2. Determine whether this is a new specification or a re-specification of an existing one.
3. Read the wiki refactor report for every file the ticket touches, then read the source code.
4. Scan for duplicates among open board items.
5. Set Type, Area, and Difficulty on the board.
6. Consult Bob on the draft specification.
7. Write the specification using the appropriate template.
8. Post the specification as a comment (or edit the issue body if permitted). For re-specification, post only the delta.
9. Move the ticket to **Specified**.
10. Delete temporary files.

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
