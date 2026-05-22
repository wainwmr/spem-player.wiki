```text
work <issue-number>
```

Work through a ticket.

<!-- markdownlint-disable MD007 MD029 MD046 -->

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

   This step exists so the agent can run humanless for steps 1–15. The user is only interrupted if the starting state is unsafe.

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

   The agent translates Bob's recommendations into concrete actions mapped to subsequent steps:

   - Bundling → which tickets are included in this branch (feeds Step 5: move bundled tickets to In Progress; Step 9: loop back for each bundled ticket).
   - Testing approach → which test files to write or modify (feeds Step 6: write unit/e2e tests).
   - Branch name → exact branch name (feeds Step 4: sync and create feature branch).
   - Commit strategy → how many commits and what each contains (feeds Step 9: commit).
   - Overlap risk → whether to proceed, wait, or rebase (feeds Step 4: sync with origin/main).
   - Spec gaps → whether to proceed, clarify with Mark, or adjust the scope.

   The agent verifies that every topic Bob advised on has a corresponding concrete action, records the mapping in the handover document under `## Step 3 — Consult Bob`, and then proceeds with Step 4.

   The user must never be asked to answer Bob's questions.

4. Sync and create branch.

   Before creating the feature branch, verify the following are present in the handover document:

   - [ ] `## Starting Branch` recorded
   - [ ] `## Step 2 — Evaluate Spec Consistency` with findings
   - [ ] `## Step 3 — Consult Bob` with concrete action mapping

   If any are missing, return to the missing step. Do not proceed.

   Run the full `sync` method (`tests-local/method-sync.md`). This fetches, rebases, pushes to fork, restores stashes, and checks `package-lock.json`.

   - If `package-lock.json` changed during the rebase, `npm install` is run automatically as part of sync.
   - If rebase conflicts: resolve them, then run `git diff --check` to detect leftover conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`). Fix any markers and re-run the check before continuing.

   Create a feature branch from `origin/main`:

   - Use the name Bob agreed: `authorname/<issue>-<brief-description>` (per `doc/CONTRIBUTING.md`).
   - Record the starting branch in the handover document before checkout (see Step 0).

   Claim the workspace for this work session.

   First, check and report current state:

   ```console
   python scripts/lock.py status
   ```

   Then claim:

   ```console
   python scripts/lock.py claim <AGENT> <branch-name> work
   ```

   Replace `<AGENT>` with your agent name (CLAUDE, KIMI, or COPILOT) and
   `<branch-name>` with the feature branch name agreed in step 3.
   If the claim fails (exit 1): run `workspace status`, report who holds it,
   and do not proceed.

5. Prepare board.

   - Run `method-ensure-board-fields.md` for the ticket.
   - If Type, Area, or Difficulty are missing, infer and set them before proceeding.
   - Set the primary ticket status to **In Progress** on the board. If bundling, move all bundled tickets to In Progress.

6. Write tests in accordance with guidance from step 3. Run the test and confirm they fail (red).

   - For UI, Controls, or Audio tickets, verify the feature in a real browser with Playwright. Cover the interaction end-to-end, playback state if applicable, and keyboard shortcuts against browser defaults. Run in Chromium, Firefox, and WebKit.
   - Ensure `npm run build:ohm` has been run if tests import the Ohm grammar bundle.

7. Write the fix.

8. Rerun all tests and confirm they pass (green).

   - Run the full Vitest suite to catch regressions.
   - Run `npm run lint` and `npx tsc --noEmit` to catch static errors that Vitest might miss.
   - Run e2e tests if Playwright tests were added. Ensure `npm run build` has been run first and browser binaries are installed.
   - If `npm run build` fails due to pre-existing formatting issues in unrelated files, use `npx vite build` to verify the production build. Do not reformat unrelated files.
   - **Mid-work rebase:** if the branch has been active for more than one session or `origin/main` has new commits since Step 4, rebase onto `origin/main` now and rerun the full test suite. Resolve conflicts with `git diff --check` as in Step 4.

9. Commit.

   - One commit per coherent thought: the fix, the tests, or a trivial refactor.
   - Write a clear commit message: `fix:`, `feat:`, `docs:`, `refactor:` prefix, imperative mood, no period at the end.
   - Do not amend commits that have already been pushed. Add new commits on top for corrections.
   - If bundling additional tickets, loop back to step 6 for each ticket and repeat steps 6-9.

9a. Vera assessment.

    Call `method-sub-vera-guidelines.md`. Record the decision and primary reason
    in the handover document.

    **If invoking Vera:**

    ```console
    gh issue edit <NNN> --add-label "Vera" --repo wainwmr/spem-player
    git push -u origin <branch-name>
    ```

    Then run `pause work` (commit any uncommitted changes, checkout main,
    release lock). Stop here. The user will later call `reopen NNN` then
    `publish NNN`.

    **If not invoking Vera:** continue to step 10.

10. Handover checkpoint.

    - Write progress to the handover document: commits made, tests status, any blockers.
    - This preserves state across compaction and across the UI sign-off pause below.

11. Update documentation.

    **Refactor reports** — for every file touched:

    - Refresh the commit hash and file hash.
    - Update the `Updated:` date to the current local time. Get the datetime from the system; do not use cached or assumed times. Run `[System.DateTime]::Now.ToString("yyyy-MM-dd HH:mm:ss")`.
    - Update coverage percentages if tests were added.
    - Mark fixed items as closed and link to the ticket.
    - Add any new tickets created during the work.
    - Validate and push the wiki.

    Architecture documentation is updated in `method-publish.md` (step 0c),
    after Vera is satisfied and all changes are final. Do not update architecture
    pages here.

12. Pre-publish checks.

    - Verify the working tree is clean: `git status --short`.
    - Verify `origin/main` has not moved since branching:
      `git merge-base --is-ancestor origin/main HEAD`. If it has, rebase onto
      `origin/main`, resolve conflicts with `git diff --check`, and rerun the
      full test suite before continuing.

    - Push the branch to origin: `git push -u origin <branch-name>`.

13. UI sign-off gate.

    Check the ticket's Area field (set in step 5).

    - If Area is **not** one of UI, Score, Canvas, Controls, Audio: skip this
      step and proceed to step 14.

    - If Area **is** one of UI, Score, Canvas, Controls, Audio:
      - Start the dev server: `npm run dev`.
      - List the UI-facing changes on this branch (files and a one-line
        description of each visible change).

      - Pause and tell the user: "UI sign-off needed. Changes are listed above.
        Start the dev server, review in a browser, then reply 'sign off' to
        proceed or describe what needs fixing."

      - Wait for explicit sign-off before continuing.
      - If the user requests fixes: implement them as one or more new commits,
        rerun tests (step 8), update refactor report hashes (step 11), then
        re-present this step.

      - Record in the handover document: UI sign-off received, date/time,
        any fix commits made.

14. Publish. Follow `method-publish.md`.

    - The branch has already been pushed in step 12. Publish opens the PR,
      checks the queue, and updates the board.

    - After the PR is successfully opened, the board item moves from
      **In Progress** to **Review** (handled inside method-publish.md).

    - This is the developer's out-tray: the PR is open and awaiting Mark's
      review.

    - The workspace lock is already held from step 4. When publish reaches
      step 7, skip its claim and release — the lock will be released at
      step 15 of this method.

15. Wrap up.

    Delete temporary files in `temp/` and `probes/`. Do not delete refactor
    reports or method files. Run `git checkout <starting-branch>` (use the
    branch recorded in Step 0; if it no longer exists, default to `main`).

    Release the workspace lock:

    ```console
    python scripts/lock.py release
    ```

    After the PR is published and the board is updated, review the session for
    process gaps before deciding whether any item is needed.

    ### 15a. Consult Bob

    The agent plays both roles.

    Bob gives recommendations on:

    - Whether anything went wrong during the session: tool failures, script errors, method ambiguities, or unexpected behaviour.
    - Whether any errors were one-off glitches or indicate a repeatable process gap.
    - Whether the work method itself has gaps: unclear steps, missing verification gates, or inadequate guidance.
    - Whether any finding warrants retooling a script, method, or skill.

    The agent translates Bob's recommendations into concrete actions:

    - One-off glitches → record in the handover document only; no persistent item.
    - Repeatable process gaps or method gaps → create a Workbench item via `python scripts/workbench.py add "<title>" --type Meta --source method-work`.

    ### 15b. Decision gate

    Create a Workbench item **only** if the session reveals a tool, script, or method that needs retooling. An item is a todo, not a historical record. The goal is zero open items.

    If no retooling is needed, write session continuity notes to the handover document only and skip the persistent item.

    If a persistent item is needed:

    1. Run `python scripts/workbench.py add "<title>" --type Meta --source method-work --body <body>`. See `tests-local/method-item.md` for the procedure.
    2. Also write session continuity notes to the handover document.

    ### 15c. Session continuity notes

    Write to the handover document under `## Lessons`:

    ```markdown
    ### Lesson

    - **File insight:** <what was learned about the file or pattern>
    - **What would have prevented the bug:** <process or tool change>
    - **Surprises:** <deviations from the spec>
    - **Retooling needed:** yes / no

    Include enough detail to survive compaction. Link the lesson to the ticket number so future sessions can trace the context.

### 15d. Bug hunt opportunity

Before wrapping up, assess whether this session leaves context worth exploiting now rather than losing to compaction.

Lead with an honest assessment of context temperature — this is the most important output of this step. If the fix was narrow and mechanical and the session taught you little about the surrounding code, say so plainly. There is no value in manufacturing suggestions. "We went deep on the bar-scroll mechanism in MusicCanvas.ts and have a feel for its edge cases" is warm; "we renamed a constant in config.ts" is not.

Things worth considering — not limited to these:

- Which files did you read deeply to understand this fix, beyond the files you actually changed?
- Did the work reveal architectural coupling, shared patterns, or mechanisms that span files?
- Were there things you noticed in the code that were out of scope for this ticket?
- Did the fix expose a class of problem that might recur elsewhere?
- How long ago was the last bug hunt on adjacent files? (Check `tests-local/bughunt-stats.json`.)

If context is warm enough to be useful, suggest up to three targets. For each: the target (a valid file or group per `wiki/Architecture.md`), one sentence on why now beats later, and whether it is in the queue and when it was last run.

If the user wants to proceed, run the bug hunt immediately.
