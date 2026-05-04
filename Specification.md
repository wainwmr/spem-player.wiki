# Specifications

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

Specification depth matches ticket difficulty. Use the template that fits:

- [XS / S template](Specification-Template-XS-S) — for small fixes, clean-ups, and one-line changes.
- [M / L template](Specification-Template-M-L) — for structural changes, new features, and cross-file refactors.

Both templates require the same rigour; the difference is breadth. An XS ticket needs precise root cause and test plan, not a twelve-section dissertation.
