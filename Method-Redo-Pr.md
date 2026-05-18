```text
redo-pr <pr-number>
```

Reopen and rework a PR that Mark has rejected with `CHANGES_REQUESTED` or commented on.

## Meta-instruction

Follow these instructions step by step. Do not proceed to the next step until the current step is fully completed and its required output has been written to the handover document.

At the end of each step, append the step number and a structured summary to the handover document. It is critical that no steps are omitted. If context compaction occurs, read the handover document to determine the current step before continuing.

**Ambiguity guard:** If the user says "do it again," "start over," "verify," "redo," or similar while a PR is open or a branch contains unmerged work, stop and ask: "Do you want me to show you the existing steps, or create a fresh PR?" Do not delete branches or close PRs without explicit confirmation.

For general PowerShell and GitHub CLI guidance, see `AGENTS-LOCAL.md` § Tooling Pitfalls.

## Scope

This method covers PRs that were closed after Mark requested changes or left substantive comments. It does not cover PRs that were merged or closed without feedback.

## Step 1 — Pre-flight Check

Before doing anything, check the current working tree.

```console
git status --short
git branch --show-current
```

- If the working tree is **dirty**, stop and ask the user:
  "Working tree has uncommitted changes on branch `<branch>`. Stash, commit, or abort?"

- If the working tree is **clean**, proceed automatically through the remaining steps.

This step exists so the agent can run humanless for steps 2–11. The user is only interrupted if the starting state is unsafe.

### After Step 1, the handover document must contain

```markdown
## Step 1 — Pre-flight Check

- **Branch:** <branch-name>
- **Working tree:** clean / dirty
- **Safe to proceed:** yes / no
```

---

## Step 2 — Gather Information

### Before starting Step 2, confirm Step 1 output exists in the handover document

Read the PR state, review feedback, and branch condition.

1. PR metadata

   ```console
   gh pr view <num> --repo wainwmr/spem-player --json number,title,state,body,headRefName,baseRefName,reviewDecision,closed,closedAt
   ```

   Note whether the state is `CLOSED` or `MERGED`.
   Note `reviewDecision`: `CHANGES_REQUESTED`, `APPROVED`, or absent.

   > Tooling tip: `gh pr view --json merged` is not a valid field. Use `state` or `closed` instead.

2. Review comments (general and inline)

   ```console
   gh pr view <num> --repo wainwmr/spem-player --json reviews,comments,latestReviews
   gh api repos/wainwmr/spem-player/pulls/<num>/comments
   ```

   The first command returns top-level review summaries and timeline comments.
   The second returns inline review threads (the actual lines Mark commented on).
   Read both. Look for irony or sarcasm: Mark sometimes states the opposite of what he means to make a point.

   > Tooling tip: `gh api repos/.../pulls/<num>/comments` returns inline review threads, which are separate from timeline comments returned by `gh pr view --json comments`.

3. Diff

   ```console
   gh pr diff <num> --repo wainwmr/spem-player
   ```

   Understand what the PR actually changed. Distinguish code changes from test changes.

4. Branch state

   ```console
   git branch -a
   git log --oneline <branch>..origin/main
   git log --oneline origin/main..<branch>
   ```

   Check whether the branch still exists locally and on origin.
   Check whether it needs rebasing onto `origin/main`.

5. Open PR overlap check

   List your other open PRs (`gh pr list --repo wainwmr/spem-player --state open --author '@me' --json number,title`) and note any that touch the same files as this ticket. If overlap exists, consider whether the rework should absorb changes from the other PR or whether sequencing is needed.

6. Reopenability

   If the branch exists on `origin`, the PR can be reopened with `gh pr reopen <num>`.
   If the branch was deleted, a new branch and new PR are required.

7. Record findings

   Summarise: PR state, branch existence, rebase needed, Mark's decision (`CHANGES_REQUESTED` vs comment), and the gist of his feedback.

### After Step 2, the handover document must contain

```markdown
## Step 2 — Gather Information

- **PR state:** <CLOSED / MERGED>
- **Review decision:** <CHANGES_REQUESTED / APPROVED / absent>
- **Branch exists locally:** yes / no
- **Branch exists on origin:** yes / no
- **Rebase needed:** yes / no
- **Mark's feedback summary:** <gist>
- **Open PR overlap:** <none / #NNN>
- **Reopenable:** yes / no
```

---

## Step 3 — Evaluate Each Point

### Before starting Step 3, confirm Step 2 output exists in the handover document

Assess Mark's feedback against project conventions, TDD principles, and established patterns. Evaluate each point independently.

- If a point is valid, note what change it implies.
- If a point is debatable, note the unshared assumption.
- If a point is flat wrong, note why.

After evaluation, ask: **would accepting the valid points produce code or tests that differ from the previous PR?**

- **Yes:** proceed to step 4.
- **No:** proceed to step 8 (reopen unchanged, but add a comment explaining your position on the debatable points).

### After Step 3, the handover document must contain

```markdown
## Step 3 — Evaluate Each Point

| Feedback point | Valid / Debatable / Wrong | Implied change |
|---|---|---|
| <point 1> | <verdict> | <change or reasoning> |
| <point 2> | <verdict> | <change or reasoning> |

- **Changes needed:** yes / no
- **If no:** proceeding to step 8
```

---

## Step 4 — Record Lesson

### Before starting Step 4, confirm Step 3 output exists in the handover document

Write the lesson to the handover document under `## Lessons` immediately, before any git work, to survive compaction:

```markdown
### <ticket-number> — <short description>

- **PR:** <pr-number>
- **Mark's feedback:** <summary of what Mark said>
- **Our assessment:** <which points we accepted, which we rejected, and why>
- **Root cause:** <why we made the original mistake>
- **Prevent:** <how to avoid this in future>
- **Changes made:** <to be filled in after step 7>
```

Include enough detail to survive compaction. A future session must be able to read this and understand the reasoning without access to the PR diff.

Update the lesson record after step 5 if Bob's conclusions change the root cause, assessment, or prevention strategy. Update the "Changes made" field after step 7.

#### After Step 4, the handover document must contain

```markdown
## Step 4 — Record Lesson

- **Lesson recorded:** yes
- **Ticket:** <number>
- **Root cause:** <why the original PR failed>
- **Prevention:** <how to avoid recurrence>
```

---

## Step 5 — Consult Bob

### Before starting Step 5, confirm Step 4 output exists in the handover document

The agent plays both roles. Do not ask the user to answer Bob's questions.

Bob gives recommendations on:

- Whether the testing approach is adequate.
- Whether any additional tests should be added, removed, or modified beyond what Mark asked.
- Whether to bundle closely related changes or keep the rework atomic.
- Commit strategy for the rework.

The agent translates Bob's recommendations into concrete actions mapped to subsequent steps:

- Testing approach → which existing tests to modify and which new tests to add (feeds Step 7: implement changes).
- Additional tests → specific test cases beyond what Mark asked (feeds Step 7: implement changes).
- Bundling → whether rework stays atomic or absorbs related changes (feeds Step 7: implement changes).
- Commit strategy → number of commits and their contents (feeds Step 7: commit).

The agent verifies that every topic Bob advised on has a corresponding concrete action, records the mapping in the handover document under `## Step 5 — Consult Bob`, and then proceeds with Step 6.

### After Step 5, the handover document must contain

```markdown
## Step 5 — Consult Bob

- **Bob consulted:** yes
- **Concrete actions mapped:** <list>
- **Testing approach:** <approved / modified>
- **Commit strategy:** <atomic / split>
```

---

## Step 6 — Prepare Branch

### Before starting Step 6, verify the following are present in the handover document

- [ ] `## Lessons` section with ticket number, Mark's feedback, assessment, root cause, and prevention
- [ ] `## Bob Consultation` section with the agent's question, Bob's response, and the agent's synthesis
- [ ] `## Starting Branch` recorded

If any are missing, return to the missing step. Do not proceed.

1. Claim the workspace.

   First, check and report current state:

   ```console
   python scripts/workspace.py status
   ```

   Then claim:

   ```console
   python scripts/workspace.py claim <AGENT> <current-branch> redo-pr
   ```

   Replace `<AGENT>` with your agent name (CLAUDE, KIMI, or COPILOT) and
   `<current-branch>` with the branch recorded in step 1.
   If the claim fails (exit 1): run `workspace status`, report who holds it,
   and do not proceed.

2. Record the starting branch before switching:

   ```console
   git branch --show-current
   ```

   Write the output to the handover under a `## Starting Branch` heading.
   If the output is empty (detached HEAD), record `main` as the return target.

3. Check out the PR branch:

   ```console
   git checkout <branch>
   ```

   If the branch does not exist locally but exists on `origin`:

   ```console
   git checkout -b <branch> origin/<branch>
   ```

4. Rebase onto `origin/main` if needed:

   ```console
   git rebase origin/main
   ```

   If rebase conflicts: resolve them, then run:

   ```console
   git diff --check
   ```

   This detects leftover conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) before you continue. If any markers remain, fix them and re-run the check.

5. Verify clean state:

   ```console
   git status --short
   ```

   Must be empty before proceeding.

### After Step 6, the handover document must contain

```markdown
## Step 6 — Prepare Branch

- **Workspace claimed:** yes
- **Starting branch:** <name>
- **PR branch checked out:** yes / no
- **Rebased onto origin/main:** yes / no
- **Conflicts resolved:** yes / no / N/A
- **Working tree clean:** yes
```

---

## Step 7 — Implement Changes

### Before starting Step 7, confirm Step 6 output exists in the handover document

Make the minimal changes required to address the valid feedback.

### Read relevant material

Before writing code, re-read:

- The ticket specification.
- Refactor reports in `tests-local/` and `wiki/` for files the ticket will touch.
- Existing test coverage for the affected files.

### Test-first discipline

- If Mark wants a **new test** added: write the failing test first, then the code to pass it.
- If Mark wants an **existing test rewritten**: modify the test so it fails against the current code, then fix the code.
- If Mark wants a **test removed**: remove it, then verify the remaining tests still pass.
- If Mark wants **code changed without test changes**: change the code, then verify existing tests still pass (or add a test that would have caught the issue).

### Quality checks

After changes:

1. Run the full Vitest suite to catch regressions.
2. Run e2e tests if Playwright tests were added or modified. Ensure `npm run build` has been run first and browser binaries are installed.
3. If `npm run build` fails due to pre-existing formatting issues in unrelated files, use `npx vite build` to verify the production build. Do not reformat unrelated files.

   > Tooling tip: On Windows, `prettier --write` produces LF line endings while git may convert them to CRLF on checkout. Run `prettier --check` after checkout and before commit to catch line ending drift.

4. Commit.
   - Add new commits on top for rework. Do not amend existing commits unless the change is a trivial correction (typo, removing a mistakenly added file, fixing line endings).
   - One commit per coherent thought: the fix, the tests, or a trivial refactor.
   - Write a clear commit message: `fix:`, `feat:`, `docs:`, `refactor:` prefix, imperative mood, no period at the end.

If any check fails: stop. Fix before proceeding.

After committing, update the "Changes made" field in the lesson record from step 4.

#### After Step 7, the handover document must contain

```markdown
## Step 7 — Implement Changes

- **Tests pass:** yes
- **Lint / typecheck pass:** yes
- **Marker audit pass:** yes
- **Commits made:** <count>
- **Commit hashes:** <list>
```

---

## Step 8 — Update PR Description and Add Comment

### Before starting Step 8, confirm Step 7 output exists in the handover document

1. Update the PR description if needed.
   - Remove any closing keywords (`Fixes`, `Closes`, `Resolves`) if the issue should not auto-close. Replace with `Related to` or `See`.
   - Use `gh pr edit <num> --body-file <file>` to update the description.
   - Note: `Related to` and `See` do not create formal GitHub links. If the PR should be formally linked to the issue on the board, link it manually via the GitHub web UI.
2. Post a PR comment that explains:
   - Which feedback points you accepted and what you changed.
   - Which points you disagree with and why, framed as questions.
   - Example: "I have removed the spy test as suggested. I kept the behaviour tests because they verify the hide logic without binding to implementation details. On the point about X: if we do Y, then how do we guard against Z?"
   - End the comment with a blank line followed by `- Kimi`, `- Claude`, or `- Copilot` (whichever agent you are).
   - Use `gh pr comment <num> --body-file <file>` to post the comment.

### After Step 8, the handover document must contain

```markdown
## Step 8 — Update PR Description and Add Comment

- **Description updated:** yes / no
- **Comment posted:** yes / no
- **Comment URL:** <url>
```

---

## Step 8.5 — Update Refactor Reports

Update refactor reports for every file touched in Step 7.

- Refresh the commit hash and file hash.
- Update coverage percentages if tests were added.
- Mark fixed items as closed and link to the ticket.
- Validate and push the wiki.

### After Step 8.5, the handover document must contain

```markdown
## Step 8.5 — Update Refactor Reports

- **Reports updated:** yes / no
- **Wiki pushed:** yes / no
```

---

## Step 9 — Reopen and Publish

### Before starting Step 9, confirm Step 8 output exists in the handover document

1. Reopen the PR: `gh pr reopen <num>`.
2. Force-push the rebased branch: `git push --force-with-lease origin <branch>`.
3. Re-request Mark's review.
4. Update the board and verify fields:
   - Run `method-ensure-board-fields.md` for the ticket if Type, Area, or Difficulty are missing.
   - If you made changes in step 7: move the ticket to `Review`.
   - If you reopened unchanged (step 3, "No" branch): move the ticket to `Review`.
   - If you are waiting for Mark's reply before deciding: keep the ticket in `In Progress`.

5. Delete temporary files in `temp/` and `probes/` created during the rework.

6. Return to the starting branch:

   ```console
   git checkout <starting-branch>
   ```

   Use the branch recorded in step 6.2. If that branch no longer exists, default to `main`.

7. Release the workspace:

   ```console
   python scripts/workspace.py release
   ```

### After Step 9, the handover document must contain

```markdown
## Step 9 — Reopen and Publish

- **PR reopened / published:** yes
- **Force-pushed:** yes
- **Board updated:** yes
- **Fields verified:** yes
- **Temp files deleted:** yes
- **Returned to branch:** <name>
- **Workspace released:** yes
```

---

## Step 10 — Consider Process Fixes

### Before starting Step 10, confirm Step 9 output exists in the handover document

For each lesson recorded in step 4, consult Bob. The agent plays both roles. Do not ask the user to answer Bob's questions.

Bob gives recommendations on:

- Whether this is a clear, simple case where a method or script can be fixed directly.
- Or whether it requires discussion with the user.
- Whether the lesson represents a repeatable process gap that warrants retooling, or a one-off observation that does not.

The agent translates Bob's recommendations into concrete actions mapped to subsequent steps:

- Direct fixes → which method files or scripts to edit now (feeds Step 11: implement direct fixes).
- Discussion needed → which items need user input and what the question is (feeds Step 11: create Workbench items).
- One-off observations → record in the handover document only; no persistent item.
- Repeatable process gaps → create a Workbench item via `python scripts/workbench.py add "<title>" --type Meta --source method-redo-pr`.

**Decision gate:** Create a Workbench item **only** if the session reveals a tool, script, or method that needs retooling. An item is a todo, not a historical record. The goal is zero open items. If no retooling is needed, record a brief note in the handover document and skip the persistent item.

The agent verifies that every topic Bob advised on has a corresponding concrete action. The mapping is recorded in the handover document under `## Step 10 — Consider Process Fixes`. Then proceed with Step 11.

Record Bob's assessment for each lesson.

### After Step 10, the handover document must contain

```markdown
## Step 10 — Consider Process Fixes

- **Bob consulted on process:** yes
- **Process fixes identified:** <count>
- **Direct fixes:** <list>
- **Discussion needed:** <list>
```

---

## Step 11 — Report and Implement Low-Risk Fixes

### Before starting Step 11, confirm Step 10 output exists in the handover document

1. Report all process-fix findings to the user, grouped by type:
   - **Direct fixes:** clear code or script changes that can be implemented now.
   - **Discussion needed:** changes that require user input before implementation.

   If no discussion-needed items exist, report briefly: "All process fixes applied; no discussion needed."

2. Implement all direct fixes immediately.
   - Exception: changes to method files (`method-*.md`, `AGENTS.md`, `AGENTS-LOCAL.md`, `SKILL.md`) are never auto-implemented. Treat them as discussion-needed regardless of apparent simplicity.

3. Delete any remaining temporary files in `temp/` and `probes/`.

4. For each discussion-needed item, create a Workbench item (type Meta) with enough detail to survive compaction:

   ```markdown
   ### <short title>

   - **Set:** YYYY-MM-DD (get from system: `[System.DateTime]::Now.ToString("yyyy-MM-dd")`)
   - **Ask on or after:** YYYY-MM-DD (get from system; do not use cached or assumed times)
   - **Question:** "<exact question to ask, including context from the lesson>"
   ```

#### After Step 11, the handover document must contain

```markdown
## Step 11 — Report and Implement Low-Risk Fixes

- **Direct fixes applied:** <list>
- **Discussion needed:** <list>
- **Reminders added:** <list>
- **Temp files deleted:** yes
- **Method complete:** yes
