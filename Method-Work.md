# Method: Work

```text
work <issue-number>
```text

Work through a ticket.

## Steering principles

- One coherent change per commit. A commit is a single thought that can be explained in one sentence.
- Default to TDD: write the failing test first, then the minimal code to pass.
- Do not expand scope without Bob's agreement. A trivial refactor is a separate commit; a non-trivial refactor is a new ticket.
- Do not reformat unrelated files as part of a bug-fix PR. Formatting debt is its own commit or PR.

## Steps

1. Read all relevant material.

   - The full ticket specification.
   - Refactor reports in `tests-local/` and `wiki/` for files the ticket will touch.
   - Any closely related tickets that are Specified or Todo.
   - Existing test coverage for the affected files.
   - The `method-publish.md` procedure if you have not published recently.

2. Consult Bob. This is a two-part self-review where the agent plays both roles.

   a. **Agent presents the situation to Bob:**

      - Ticket summary and recommended fix.
      - Related tickets identified, and whether they share a root cause or files.
      - Coverage gaps found in refactor reports.
      - Planned testing approach: unit tests (Vitest), e2e tests (Playwright), or both.

   b. **Agent responds as Bob** to answer:

      - Whether to bundle closely related tickets or keep the work atomic.
      - Whether the testing approach is adequate.
      - Whether any trivial refactor items should be included as separate commits.
      - What the branch should be named.

   The user must never be asked to answer Bob's questions. Use a separator
   (for example, a horizontal rule or "Bob here.") between the presentation
   and Bob's response. Present Bob's conclusions before proceeding.

3. Sync with `upstream/dev`.

4. Create a feature branch from `upstream/dev`.

   - Use the name Bob agreed: `fix/<issue>-<brief-description>` or `feat/<issue>-<brief-description>`.

5. Set the primary ticket status to **In Progress** on the board.

   - If bundling, move all bundled tickets to In Progress.
   - Remove the `specified` label from the ticket when moving to In Progress.

6. Write unit tests and e2e tests. Run them and confirm they fail (red).

   - Default to TDD.
   - Include at least one Playwright test if the ticket involves UI behaviour.
   - Ensure `npm run build:ohm` has been run if tests import the Ohm grammar bundle.

7. Write the fix.

8. Rerun all tests and confirm they pass (green).

   - Run the full Vitest suite to catch regressions.
   - Run e2e tests if Playwright tests were added. Ensure `npm run build` has been run first and browser binaries are installed.
   - If `npm run build` fails due to pre-existing formatting issues in unrelated files, use `npx vite build` to verify the production build. Do not reformat unrelated files.

9. Commit.

   - One commit per coherent thought: the fix, the tests, or a trivial refactor.
   - Write a clear commit message: `fix:`, `feat:`, `docs:`, `refactor:` prefix, imperative mood, no period at the end.

10. If bundling additional tickets, loop back to step 6 for each ticket and repeat steps 6-9 on the same branch.

11. Publish. Follow `method-publish.md`.

   - After the PR is successfully opened, move the board item from **In Progress** to **Ready for Dev**.
   - This is the developer's out-tray: the PR is open and awaiting Mark's review.

12. Update refactor reports for every file touched.

    - Refresh the commit hash and file hash.
    - Update coverage percentages if tests were added.
    - Mark fixed items as closed and link to the ticket.
    - Add any new tickets created during the work.
    - Validate and push the wiki.

13. Tidy.

    - Delete temporary files in `temp/` and `probes/`.
    - Do not delete refactor reports or method files.
