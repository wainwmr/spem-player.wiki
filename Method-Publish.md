```text
publish <branch-name>
```

Open a PR for a feature branch that has already been pushed to origin. If the
Review queue is at or over its WIP limit, the PR is deferred; the method parks
the branch, pushes a backup to fork, creates a Workbench item, and switches
back to main.

**Contract:** the branch must already be pushed to `origin` before calling
this method. When called from `method-work.md`, this is done in step 12.
For manual calls, push first: `git push -u origin <branch-name>`.

Branch naming convention: `andrew/<ticket-number>-short-description`.
Run this from the feature branch.

## Steps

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

4. Open PR to `origin/main`.

   - If the ticket has a `pr park` label (it was previously deferred), remove
     it now:

     ```console
     gh issue edit <NNN> --remove-label "pr park" --repo wainwmr/spem-player
     ```

   - The PR source is `wainwmr/spem-player:<branch-name>`.
   - The PR target is `wainwmr/spem-player:main`.
   - Include `Fixes #NNN` in the PR description to link the PR to the board
     item and auto-close the issue on merge to `main`. Both `Fixes #NNN` and
     `See #NNN` create the Development link on the board item automatically;
     `Fixes` also closes the issue on merge, `See` does not. Prefer `Fixes`
     when the PR fully resolves the ticket.

5. Verify the PR opened successfully.

   - Confirm the PR URL is returned by `gh pr create`.
   - Use `gh pr view` to confirm it is accessible.

6. Move board item Status from **In Progress** to **Review**.

7. Switch back to `main`.

   Unless calling from method-work (where the workspace lock is already held
   for the entire work session), claim the workspace before the checkout and
   release it after:

   ```console
   python scripts/lock.py claim <AGENT> <branch-name> publish
   git checkout main
   python scripts/lock.py release

   If calling from method-work: run only `git checkout main`. The workspace
   lock is already held and will be released at method-work step 15.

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

   The agent translates Bob's recommendations into concrete actions:

   - One-off glitches → record in the handover document only; no persistent
     item.
   - Repeatable process gaps → create a Workbench item via
     `python scripts/workbench.py add "<title>" --type Meta --source method-publish`.

   Create a Workbench item **only** if the session reveals a tool, script, or
   method that needs retooling. An item is a todo, not a historical record.
   The goal is zero open items.

## Note: after Mark merges

`Fixes #NNN` in the PR body auto-closes the issue on merge. Branch cleanup
(deleting the feature branch from origin) is handled by `branch-tidy`.
