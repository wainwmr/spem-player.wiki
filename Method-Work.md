```text
work <issue-number>
```

Work through a ticket.

<!-- markdownlint-disable MD007 MD029 -->

## Meta-instruction

Follow these instructions step by step. Do not proceed to the next step until the current step is fully completed and its required output has been written to the handover document.

At the end of each step, append the step number and a structured summary to the handover document. It is critical that no steps are omitted. If context compaction occurs, read the handover document to determine the current step before continuing.

## Steering principles

- One coherent change per commit. A commit is a single thought that can be explained in one sentence.
- Default to TDD: write the failing test first, then the minimal code to pass.
- Do not expand scope without Bob's agreement. A trivial refactor is a separate commit; a non-trivial refactor is a new ticket.
- Do not reformat unrelated files as part of a bug-fix PR. Formatting debt is its own commit or PR.

## Steps

0. Pre-flight.

   - Check the working tree: `git status --short`. If dirty, stop and ask the user whether to stash, commit, or abort.
   - Check the current branch: `git branch --show-current`. Record it in the handover document under `## Starting Branch` so a future session knows where to return if compaction occurs.
   - Verify `upstream` and `origin` remotes exist.

   This step exists so the agent can run humanless for steps 1–19. The user is only interrupted if the starting state is unsafe.

1. Read all relevant material.

   - The full ticket specification (issue body).
   - **All comments on the ticket.** The issue body may be outdated; comments from the maintainer or the user may contain corrections, clarifications, or scope changes that supersede the original description.
   - Refactor reports in `tests-local/` and `wiki/` for files the ticket will touch.
   - Any closely related tickets that are Specified or Todo.
   - Existing test coverage for the affected files.
   - The `method-publish.md` procedure if you have not published recently.
   - **Open PR overlap check:** list your open PRs (`gh pr list --repo wainwmr/spem-player --state open --author '@me' --json number,title`) and note any that touch the same files as this ticket. If overlap exists, flag it in Step 3.
   - After reading refactor reports, check `wiki/Architecture.md` for architecture pages relevant to the ticket's Area. If an architecture page exists, read it before proceeding. Architecture pages contain cross-cutting knowledge that refactor reports do not cover.

2. Evaluate spec consistency.

   - Compare the ticket's recommended fix against the current codebase and refactor reports.
   - If the spec suggests a pattern that contradicts established conventions, note the contradiction.
   - If the spec's scope touches files not mentioned, flag the expanded scope.
   - If the spec is unclear or incomplete, note the gaps.
   - Ask: does the recommended fix differ from what the code currently does in a way that requires justification?
   - Record findings in the handover document. If contradictions or gaps exist, flag them to Bob in Step 3.

3. Consult Bob. The agent plays both roles.

   Bob gives recommendations on:

   - Whether to bundle closely related tickets or keep the work atomic.
   - Whether the testing approach is adequate and appropriate.
   - Whether any trivial refactor items should be included as separate commits.
   - What the branch should be named. Branch format must follow `doc/CONTRIBUTING.md`: `authorname/<issue>-<brief-description>`.
   - Whether overlapping open PRs create a sequencing risk.
   - Whether contradictions or gaps identified in Step 2 require clarification before coding.

   Kimi translates Bob's recommendations into concrete actions mapped to subsequent steps:

   - Bundling → which tickets are included in this branch (feeds Step 6: move bundled tickets to In Progress; Step 11: loop back for each bundled ticket).
   - Testing approach → which test files to write or modify (feeds Step 7: write unit/e2e tests).
   - Branch name → exact branch name (feeds Step 5: create feature branch).
   - Commit strategy → how many commits and what each contains (feeds Step 10: commit).
   - Overlap risk → whether to proceed, wait, or rebase (feeds Step 4: sync with origin/main).
   - Spec gaps → whether to proceed, clarify with Mark, or adjust the scope.

   Kimi verifies that every topic Bob advised on has a corresponding concrete action. She records the mapping in the handover document under `## Step 3 — Consult Bob`. She then proceeds with Step 4.

   The user must never be asked to answer Bob's questions.

4. Run `sync` before starting work.

   - Run the full `sync` method (`tests-local/method-sync.md`). This fetches, rebases, pushes to fork, restores stashes, and checks `package-lock.json`.
   - If `package-lock.json` changed during the rebase, `npm install` is run automatically as part of sync.
   - If rebase conflicts: resolve them, then run `git diff --check` to detect leftover conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`). Fix any markers and re-run the check before continuing.

5. Verification gate and branch creation.

   Before creating the feature branch, verify the following are present in the handover document:

   - [ ] `## Starting Branch` recorded
   - [ ] `## Step 2 — Evaluate Spec Consistency` with findings
   - [ ] `## Step 3 — Consult Bob` with concrete action mapping

   If any are missing, return to the missing step. Do not proceed.

   Create a feature branch from `origin/main`:

   - Use the name Bob agreed: `authorname/<issue>-<brief-description>` (per `doc/CONTRIBUTING.md`).
   - Record the starting branch in the handover document before checkout (see Step 0).

6. Prepare board.

   - Run `method-ensure-board-fields.md` for the ticket.
   - If Type, Area, or Difficulty are missing, infer and set them before proceeding.
   - Set the primary ticket status to **In Progress** on the board. If bundling, move all bundled tickets to In Progress.

7. Write tests in accordance with guidance from step 3. Run the test and confirm they fail (red).

   - For UI, Controls, or Audio tickets, verify the feature in a real browser with Playwright. Cover the interaction end-to-end, playback state if applicable, and keyboard shortcuts against browser defaults. Run in Chromium, Firefox, and WebKit.
   - Ensure `npm run build:ohm` has been run if tests import the Ohm grammar bundle.

8. Write the fix.

9. Rerun all tests and confirm they pass (green).

    - Run the full Vitest suite to catch regressions.
    - Run `npm run lint` and `npx tsc --noEmit` to catch static errors that Vitest might miss.
    - Run e2e tests if Playwright tests were added. Ensure `npm run build` has been run first and browser binaries are installed.
    - If `npm run build` fails due to pre-existing formatting issues in unrelated files, use `npx vite build` to verify the production build. Do not reformat unrelated files.
    - **Mid-work rebase:** if the branch has been active for more than one session or `origin/main` has new commits since Step 4, rebase onto `origin/main` now and rerun the full test suite. Resolve conflicts with `git diff --check` as in Step 4.

10. Commit.

    - One commit per coherent thought: the fix, the tests, or a trivial refactor.
    - Write a clear commit message: `fix:`, `feat:`, `docs:`, `refactor:` prefix, imperative mood, no period at the end.
    - Do not amend commits that have already been pushed. Add new commits on top for corrections.

11. If bundling additional tickets, loop back to step 7 for each ticket and repeat steps 7-10 on the same branch.

12. Handover checkpoint.

    - Write progress to the handover document: commits made, tests status, any blockers.
    - This preserves state across compaction before the publish step performs rebase or force-push.

13. Publish. Follow `method-publish.md`.

    - After the PR is successfully opened, move the board item from **In Progress** to **Review**.
    - This is the developer's out-tray: the PR is open and awaiting Mark's review.

14. Update refactor reports for every file touched.

    - Refresh the commit hash and file hash.
    - Update the `Updated:` date to the current local time. Get the datetime from the system; do not use cached or assumed times. Run `[System.DateTime]::Now.ToString("yyyy-MM-dd HH:mm:ss")`.
    - Update coverage percentages if tests were added.
    - Mark fixed items as closed and link to the ticket.
    - Add any new tickets created during the work.
    - Validate and push the wiki.

15. Architecture documentation reconciliation.

    Review whether the ticket revealed cross-cutting architectural knowledge.

    - Does the knowledge explain how multiple files or components interact?
    - Would a future agent working on a different ticket in the same area need to know this?
    - Is the knowledge stable (unlikely to change with the next bug fix)?

    If all three are yes, run `method-update-architecture-doc.md` to capture it.

    Record in the handover document whether architecture docs were updated.

16. Tidy and return.

    - Delete temporary files in `temp/` and `probes/`. Do not delete refactor reports or method files.
    - `git checkout <starting-branch>`. Use the branch recorded in Step 0. If that branch no longer exists, default to `main`.

17. Post-mortem and adjustment capture.

    After the PR is published and the board is updated, review the session for process gaps before deciding whether any adjustment is needed.

    ### 17a. Consult Bob

    The agent plays both roles.

    Bob gives recommendations on:

    - Whether anything went wrong during the session: tool failures, script errors, method ambiguities, or unexpected behaviour.
    - Whether any errors were one-off glitches or indicate a repeatable process gap.
    - Whether the work method itself has gaps: unclear steps, missing verification gates, or inadequate guidance.
    - Whether any finding warrants retooling a script, method, or skill.

    Kimi translates Bob's recommendations into concrete actions:

    - One-off glitches → record in the handover document only; no persistent adjustment.
    - Repeatable process gaps → create an adjustment document in `scripts/adjustments/` and append to `scripts/ADJUSTMENTS.md`.
    - Method gaps → fix directly if low-risk, or create a Workbench item (type Meta) if discussion is needed.

    ### 17b. Decision gate

    Create an adjustment **only** if the session reveals a tool, script, or method that needs retooling. An adjustment is a todo, not a historical record. The goal is zero open adjustments.

    If no retooling is needed, write session continuity notes to the handover document only and skip the persistent adjustment.

    If a persistent adjustment is needed:

    1. Write the adjustment document to `scripts/adjustments/YYYY-MM-DD-work-<topic>.md`. Use the template in `tests-local/method-adjustment.md`. Set status to `unprocessed`. Append one line to `scripts/ADJUSTMENTS.md`.
    2. Also write session continuity notes to the handover document.

    ### 17c. Session continuity notes

    Write to the handover document under `## Adjustments`:

    ```markdown
    ### Adjustment

    - **File insight:** <what was learned about the file or pattern>
    - **What would have prevented the bug:** <process or tool change>
    - **Surprises:** <deviations from the spec>
    - **Retooling needed:** yes / no
    ```

    Include enough detail to survive compaction. Link the adjustment to the ticket number so future sessions can trace the context.
