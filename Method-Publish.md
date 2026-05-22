```text
publish <branch-name>
```

Open a PR for a feature branch that has already been pushed to origin. If the
Review queue is at or over its WIP limit, the PR is deferred; the method parks
the branch, pushes a backup to fork, creates a Workbench item, and switches
back to main.

Contract: the branch must already be pushed to `origin` before calling
this method. When called from `method-work.md`, this is done in step 12.
For manual calls, push first: `git push -u origin <branch-name>`.

Branch naming convention: `andrew/<ticket-number>-short-description`.
Run this from the feature branch.

## Steps

### Step 0 — Detect mode

Check whether a closed PR already exists for the current branch:

```console
gh pr list --repo wainwmr/spem-player --head <branch> --state closed \
  --json number,title
```

- Closed PR found: redo-pr mode. Record the PR number.
- No closed PR: work mode. No prior PR.

Record the mode in the handover document.

### Step 0b — Vera gate

Check whether the `Vera` label is set on the ticket:

```console
gh issue view <NNN> --repo wainwmr/spem-player --json labels
```

If set: call `method-sub-vera-gate.md`. This runs all five toolkit agents,
works through findings interactively, and deletes `VERA-NNN.md` when the gate
is clean. The `Vera` label is not removed (it is permanent). Return here when
clean.

If not set: skip.

### Step 0c — Refactor report updates

For every file touched on this branch (identify via
`git diff --name-only origin/main...HEAD`):

1. Locate the corresponding refactor report(s) in `wiki/`.

2. Classify the proposed changes:
   - **Safe to commit now:** timestamp (`Updated:` date), commit hash,
     closing items as `Fixed in #NNN`, linking new tickets filed during
     this work. These are permanent facts regardless of merge status.

   - **Branch-specific (not yet on main):** coverage percentages, new
     sections describing behaviour introduced by this branch, structural
     changes that depend on the fix being merged.

3. For branch-specific changes: write them to
   `temp/refactor-reminder-NNN.md` and create a post-merge reminder:

   ```console
   python scripts/workbench.py add \
     "Post-merge: update refactor reports for #NNN" \
     --type Meta --source method-publish
   ```

   Do not commit branch-specific changes now.

4. Commit the safe changes: edit each report, run `delint`, then:

   ```console
   python scripts/update_wiki.py
   ```

If no refactor report exists for a touched file, skip it — creating a new
report is a bug hunt task.

### Step 0d — Architecture documentation

Run `method-sub-update-architecture.md` to capture any cross-cutting
architectural knowledge revealed by the implementation.

This step is intentionally in publish (not in work or redo-pr) so that
architecture pages are committed only once — after Vera is satisfied and all
changes are final. If redo-pr required reversing a previous arch-doc decision,
explicitly review and correct the relevant architecture page here.

### Step 0e — UI sign-off gate

Check the ticket's Area field.

- If Area is not one of UI, Score, Canvas, Controls, Audio: skip this step.

- If Area is one of UI, Score, Canvas, Controls, Audio:
  - List the UI-facing changes on this branch (files and a one-line description
    of each visible change).

  - Pause and tell the user: "UI sign-off needed. Changes are listed above.
    Start the dev server, review in a browser, then reply 'sign off' to proceed
    or describe what needs fixing."

  - Wait for explicit sign-off before continuing.
  - If the user requests fixes: implement them as one or more new commits,
    rerun tests, re-run step 0c to refresh report hashes, then re-present
    this step.

  - Record in the handover document: UI sign-off received, date/time, any fix
    commits made.

---

1. Verify you are on the correct branch and the working tree is clean.

   - `git branch --show-current` must match `<branch-name>`.
   - `git status --short` must be clean.
   - Verify a ticket exists for this change. The branch naming convention
     (`authorname/NNN-short-description`) requires a ticket number. If no
     ticket exists, run `ticket` before proceeding.

2. Review commits on the branch.

   - Print the commit list with `git log origin/main..HEAD --oneline`.
   - Summarise each commit for the user.

3. Review queue gate.

   - Read the current Review WIP limit from the board baseline:

     ```console
     python -c "import json; data=json.load(open('scripts/board_baseline.json')); print(data.get('limits', {}).get('Review', 3))"
     ```

   - Count items currently in the Review column on the board:

     ```console
     python scripts/board_check.py
     ```

     Count the items listed under `=== Review ===`. Do not count from
     truncated or paginated output — if the result is ambiguous, abort.

   - If count >= limit (queue full):
     - Tell the user: "Review queue has N items (limit is L) — deferring PR for
       `<branch-name>`."

     - Push a backup to fork: `git push fork <branch-name>`.
     - Add the `pr park` label to the ticket:

       ```console
       gh issue edit <NNN> --add-label "pr park" --repo wainwmr/spem-player
       ```

     - Create a Workbench item to track the parked branch:

       ```console
       python scripts/workbench.py add "PR ready: <branch-name> (#NNN) — Review queue full" --type Meta --source method-publish
       ```

     - Skip to step 7 (switch back to main). Do not open a PR.

   - If count < limit: proceed to step 4.

4. Open or reopen PR to `origin/main`.

   - If the ticket has a `pr park` label (it was previously deferred), remove
     it now:

     ```console
     gh issue edit <NNN> --remove-label "pr park" --repo wainwmr/spem-player
     ```

   Work mode (no prior closed PR):

   - The PR source is `wainwmr/spem-player:<branch-name>`.
   - The PR target is `wainwmr/spem-player:main`.
   - Include `Fixes #NNN` in the PR description to link the PR to the board
     item and auto-close the issue on merge to `main`. Both `Fixes #NNN` and
     `See #NNN` create the Development link on the board item automatically;
     `Fixes` also closes the issue on merge, `See` does not. Prefer `Fixes`
     when the PR fully resolves the ticket.

   Redo-pr mode (closed PR exists):

   1. Update PR description if needed:
      `gh pr edit <num> --body-file <file>`

   2. Post a PR comment (via `gh_safe_post.py`) explaining:
      - Which Vera findings were addressed and which were deferred (if Vera ran).
      - Responses to any of Mark's prior feedback points that remain contested,
        framed as questions.

      - End the comment with a blank line followed by `- <Agent>`.
   3. Reopen the PR: `gh pr reopen <num>`
   4. Force-push the branch: `git push --force-with-lease origin <branch>`
   5. Re-request Mark's review.

5. Verify the PR is open.

   Work mode: `gh pr create` returns the PR URL. Run `gh pr view` to
   confirm it is accessible and the description is correct.

   Redo-pr mode: `gh pr view <num>` to confirm the PR is open, the
   description is current, and the force-push landed.

6. Move board item Status from In Progress to Review.

7. Switch back to `main`.

   Unless calling from method-work (where the workspace lock is already held
   for the entire work session), claim the workspace before the checkout and
   release it after:

   ```console
   python scripts/lock.py claim <AGENT> <branch-name> publish
   git checkout main
   python scripts/lock.py release
   ```

   If calling from `method-work` or `method-redo-pr`: run only
   `git checkout main`. The workspace lock is already held and will be
   released at the end of the calling method.

8. Item capture.

   After the publish is complete, review the session for process gaps before
   deciding whether any item is needed.

   The agent plays both roles (developer and Bob).

   Bob gives recommendations on:

   - Whether anything went wrong: PR workflow issues, review feedback
     patterns, or tooling failures.

   - Whether any errors were one-off glitches or indicate a repeatable
     process gap.

   - Whether any finding warrants retooling a script, method, or skill.
   - (Redo-pr mode) Whether Mark's feedback pattern reveals a systematic gap
     in how we approach this area of the code.

   The agent translates Bob's recommendations into concrete actions:

   - One-off glitches → record in the handover document only; no persistent
     item.

   - Repeatable process gaps → create a Workbench item via
     `python scripts/workbench.py add "<title>" --type Meta --source method-publish`.

   Create a Workbench item only if the session reveals a tool, script, or
   method that needs retooling. An item is a todo, not a historical record.
   The goal is zero open items.

### Step 8b — Vera guidelines review

This step runs only if the Vera gate ran in step 0b.

#### Retrieve the findings

`VERA-NNN.md` has been deleted, but gate step 6 posted its full contents as a
GitHub comment before deletion.

Check whether `VERA-NNN.md` is still present (edge case: gate was interrupted
exactly at the deletion step):

```console
git ls-files VERA-NNN.md
```

- File present: load findings from it directly.
- File absent (normal): retrieve the GitHub comment posted by gate step 6.
  The comment body starts with `# VERA-`. Mode was recorded in step 0:

  - Work mode: `gh issue view <NNN> --repo wainwmr/spem-player --json comments`
  - Redo-pr mode: `gh pr view <PR_num> --repo wainwmr/spem-player --json comments`

  Find the most recent comment matching the pattern and load it as context.

#### Retrospective

1. Summarise what Vera found: count of critical and important findings, how
   many addressed vs deferred, and any that were genuinely surprising or would
   have shipped undetected without her.

2. Update `method-sub-vera-guidelines.md` if the evidence suggests the
   indicators need adjusting — add, remove, or reword indicators, or adjust
   the general threshold.

3. Record the assessment and any changes in the handover.

The goal is calibration. No change is a valid outcome.

## Note: after Mark merges

`Fixes #NNN` in the PR body auto-closes the issue on merge. Branch cleanup
(deleting the feature branch from origin) is handled by `branch-tidy`.
