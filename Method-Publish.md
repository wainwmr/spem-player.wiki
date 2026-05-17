```text
publish <branch-name>
```

Publish a feature branch as a pull request to `origin/main`. If the Review
queue is at or over its WIP limit, the branch is pushed but the PR is deferred;
the method parks the branch, creates a Workbench item, and switches back to main.

Branch naming convention: `andrew/<ticket-number>-short-description`.
Run this from the feature branch. If you are not on the feature branch, the
wrong commits will be pushed.

## Steps

1. Verify you are on the correct branch.

   - `git branch --show-current` must match `<branch-name>`.

2. Pre-flight checks.

   - Verify a ticket exists for this change. The branch naming convention
     (`authorname/NNN-short-description`) requires a ticket number. If no
     ticket exists, run `ticket` before proceeding.
   - Verify the working tree is clean.
   - Verify `origin/main` has not moved since branching using
     `git merge-base --is-ancestor origin/main HEAD`. If `origin/main` is not
     an ancestor, rebase the feature branch onto `origin/main`. If rebase hits
     conflicts, stop, resolve, and restart publish.
   - If you have multiple tickets that modify the same file, consider bundling
     them into a single PR with separate commits. This avoids repeated merge
     conflicts in the same file. If bundling is inappropriate (the tickets are
     conceptually separate), ensure each branch is rebased onto the latest
     `origin/main` immediately before publishing, and accept that conflicts may
     still arise.
   - Run `npm run build:ohm` if the branch touches `src/ohmjs/` files.
   - Run the full Vitest suite. If tests fail, stop and fix before publishing.
   - Run e2e tests if the branch includes Playwright tests.
   - Verify `npm run build` or `npx vite build` succeeds.

3. Review commits on the branch.

   - Print the commit list with `git log origin/main..HEAD --oneline`.
   - Summarise each commit for the user.

4. Push the branch to origin (Mark's repository).

   - `git push -u origin <branch-name>`
   - The `-u` flag ensures the local branch tracks `origin/<branch-name>`.
   - This publishes the branch inside Mark's repo, not your fork.

5. Review queue gate.

   - Read the current Review WIP limit from the board baseline:

     ```console
     python -c "import json; data=json.load(open('scripts/board_baseline.json')); print(data.get('limits', {}).get('Review', 3))"
     ```

   - Count items currently in the Review column on the board:

     ```console
     python ~/.local/bin/gh_project_helper.py items --project 2 --owner wainwmr
     ```

     Filter for `status == "Review"` and count.

   - If count >= limit (queue full):
     - Tell the user: "Review queue has N items (limit is L) — deferring PR for
       `<branch-name>`."
     - Create a Workbench item to track the parked branch:

       ```console
       python scripts/workbench.py add "PR ready: <branch-name> (#NNN) — Review queue full" --type Meta --source method-publish
       ```

     - Skip to step 9 (switch back to main). Do not open a PR.

   - If count < limit: proceed to step 6.

6. Open PR to `origin/main`.

   - The PR source is `wainwmr/spem-player:<branch-name>`.
   - The PR target is `wainwmr/spem-player:main`.
   - Include `Fixes #NNN` in the PR description to link the PR to the board
     item and auto-close the issue on merge to `main`. Both `Fixes #NNN` and
     `See #NNN` create the Development link on the board item automatically;
     `Fixes` also closes the issue on merge, `See` does not. Prefer `Fixes`
     when the PR fully resolves the ticket.

7. Verify the PR opened successfully.

   - Confirm the PR URL is returned by `gh pr create`.
   - Use `gh pr view` to confirm it is accessible.

8. Move board item Status from **In Progress** to **Review**.

9. Switch back to `main`.

   - `git checkout main`

10. Item capture.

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
