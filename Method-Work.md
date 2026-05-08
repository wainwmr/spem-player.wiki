```text
work <issue-number>
```

Work through a ticket.

<!-- markdownlint-disable MD007 MD029 -->

## Steering principles

- One coherent change per commit. A commit is a single thought that can be explained in one sentence.
- Default to TDD: write the failing test first, then the minimal code to pass.
- Do not expand scope without Bob's agreement. A trivial refactor is a separate commit; a non-trivial refactor is a new ticket.
- Do not reformat unrelated files as part of a bug-fix PR. Formatting debt is its own commit or PR.

## Steps

0. Pre-flight.

   - Check the working tree: `git status --short`. If dirty, stop and ask the user whether to stash, commit, or abort.
   - Check the current branch: `git branch --show-current`. Record it in `temp/HANDOVER.md` under `## Starting Branch` so a future session knows where to return if compaction occurs.
   - Verify `upstream` and `origin` remotes exist.

1. Read all relevant material.

   - The full ticket specification.
   - Refactor reports in `tests-local/` and `wiki/` for files the ticket will touch.
   - Any closely related tickets that are Specified or Todo.
   - Existing test coverage for the affected files.
   - The `method-publish.md` procedure if you have not published recently.
   - **Open PR overlap check:** list your open PRs (`gh pr list --repo wainwmr/spem-player --state open --author '@me' --json number,title`) and note any that touch the same files as this ticket. If overlap exists, flag it to Bob in Step 2.

2. Consult Bob. The agent plays both roles.

   Bob gives recommendations on:
   - Whether to bundle closely related tickets or keep the work atomic.
   - Whether the testing approach is adequate.
   - Whether any trivial refactor items should be included as separate commits.
   - What the branch should be named.
   - Whether overlapping open PRs create a sequencing risk.

   Kimi translates Bob's recommendations into concrete actions mapped to subsequent steps:
   - Bundling → which tickets are included in this branch (feeds Step 6: move bundled tickets to In Progress; Step 11: loop back for each bundled ticket).
   - Testing approach → which test files to write or modify (feeds Step 7: write unit/e2e tests).
   - Branch name → exact branch name (feeds Step 4: create feature branch).
   - Commit strategy → how many commits and what each contains (feeds Step 10: commit).
   - Overlap risk → whether to proceed, wait, or rebase (feeds Step 3: sync with upstream/dev).

   Kimi verifies that every topic Bob advised on has a corresponding concrete action. She records the mapping in `temp/HANDOVER.md` under `## Step 2 — Consult Bob`. She then proceeds with Step 3.

   The user must never be asked to answer Bob's questions.

3. Sync with `upstream/dev`.

   - `git fetch upstream`
   - If the current branch is behind `upstream/dev`, rebase: `git rebase upstream/dev`
   - If rebase conflicts: resolve them, then run `git diff --check` to detect leftover conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`). Fix any markers and re-run the check before continuing.

4. Create a feature branch from `upstream/dev`.

   - Use the name Bob agreed: `fix/<issue>-<brief-description>` or `feat/<issue>-<brief-description>`.
   - Record the starting branch in `temp/HANDOVER.md` before checkout (see Step 0).

5. Ensure board fields are populated.

   - Run `method-ensure-board-fields.md` for the ticket.
   - If Type, Area, or Difficulty are missing, infer and set them before proceeding.

6. Set the primary ticket status to **In Progress** on the board.

   - If bundling, move all bundled tickets to In Progress.
   - Remove the `specified` label from the ticket when moving to In Progress.

7. Write unit tests and e2e tests. Run them and confirm they fail (red).

   - Default to TDD.
   - Include at least one Playwright test if the ticket involves UI behaviour.
   - Ensure `npm run build:ohm` has been run if tests import the Ohm grammar bundle.

8. Write the fix.

9. Rerun all tests and confirm they pass (green).

   - Run the full Vitest suite to catch regressions.
   - Run `npm run lint` and `npx tsc --noEmit` to catch static errors that Vitest might miss.
   - Run e2e tests if Playwright tests were added. Ensure `npm run build` has been run first and browser binaries are installed.
   - If `npm run build` fails due to pre-existing formatting issues in unrelated files, use `npx vite build` to verify the production build. Do not reformat unrelated files.
   - **Mid-work rebase:** if the branch has been active for more than one session or `upstream/dev` has new commits since Step 3, rebase onto `upstream/dev` now and rerun the full test suite. Resolve conflicts with `git diff --check` as in Step 3.

10. Commit.

   - One commit per coherent thought: the fix, the tests, or a trivial refactor.
   - Write a clear commit message: `fix:`, `feat:`, `docs:`, `refactor:` prefix, imperative mood, no period at the end.
   - Do not amend commits that have already been pushed. Add new commits on top for corrections.

11. If bundling additional tickets, loop back to step 7 for each ticket and repeat steps 7-10 on the same branch.

12. Handover checkpoint.

    - Write progress to `temp/HANDOVER.md`: commits made, tests status, any blockers.
    - This preserves state across compaction before the publish step performs rebase or force-push.

13. Publish. Follow `method-publish.md`.

    - After the PR is successfully opened, move the board item from **In Progress** to **Review**.
    - This is the developer's out-tray: the PR is open and awaiting Mark's review.

14. Update refactor reports for every file touched.

    - Refresh the commit hash and file hash.
    - Update coverage percentages if tests were added.
    - Mark fixed items as closed and link to the ticket.
    - Add any new tickets created during the work.
    - Validate and push the wiki.

15. Tidy.

    - Delete temporary files in `temp/` and `probes/`.
    - Do not delete refactor reports or method files.
