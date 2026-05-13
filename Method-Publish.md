```text
publish <branch-name>

Publish a feature branch as a pull request to `origin/main`.

Branch naming convention: `andrew/<ticket-number>-short-description`.
This makes ownership clear and traces the branch back to its ticket.

Run this from the feature branch. If you are not on the feature branch, the wrong commits will be pushed.

1. Verify you are on the correct branch.

   - `git branch --show-current` must match `<branch-name>`.

2. Pre-flight checks.

   - Verify a ticket exists for this change. The branch naming convention (`authorname/NNN-short-description`) requires a ticket number. If no ticket exists, run `ticket` before proceeding.
   - Verify the working tree is clean.
   - Verify `origin/main` has not moved since branching using `git merge-base --is-ancestor origin/main HEAD`. If `origin/main` is not an ancestor, rebase the feature branch onto `origin/main`. If rebase hits conflicts, stop, resolve, and restart publish.
   - If you have multiple tickets that modify the same file, consider bundling them into a single PR with separate commits. This avoids repeated merge conflicts in the same file. If bundling is inappropriate (the tickets are conceptually separate), ensure each branch is rebased onto the latest `origin/main` immediately before publishing, and accept that conflicts may still arise.
   - Run `npm run build:ohm` if the branch touches `src/ohmjs/` files.
   - Run the full Vitest suite. If tests fail, stop and fix before publishing.
   - Run e2e tests if the branch includes Playwright tests.
   - Verify `npm run build` or `npx vite build` succeeds.

3. Review commits on the branch not in `origin/main`.

   - Print the commit list with `git log origin/main..HEAD --oneline`.
   - Summarise each commit for the user.

4. Push the branch to origin (Mark's repository).

   - `git push -u origin <branch-name>`
   - The `-u` (or `--set-upstream`) flag ensures the local branch tracks `origin/<branch-name>`.
   - This publishes the branch inside Mark's repo, not your fork.

5. Open PR to `origin/main`.

   - The PR source is `wainwmr/spem-player:<branch-name>`.
   - The PR target is `wainwmr/spem-player:main`.

   - Include `Fixes #NNN` in the PR description to link the PR to the board item and auto-close the issue on merge to `main`.

6. Manually link the PR to the board item.

   `See #NNN` creates a timeline reference only. It does not create a formal board link.
   Open the board at `https://github.com/users/wainwmr/projects/2`, find the item, click it,
   then under `Development` click `Link pull request` and select the PR.
   This makes the PR visible directly on the board item.

   If you are bundling tickets into a single PR, remove the old closed PR from the board item's linked PRs and add the new one. Board items retain links to closed PRs unless manually updated.

7. Verify the PR opened successfully.

   - Confirm the PR URL is returned by `gh pr create`.
   - Open the URL in a browser or use `gh pr view` to confirm it is accessible.

8. Switch back to `main` and reset to `origin/main`.

   - `git checkout main`
   - `git reset --hard origin/main`

9. Add a reminder in `AGENTS-LOCAL.md` to delete the feature branch after Mark merges the PR.

   - Set `Ask on or after:` to 3 days hence.

## After merge

After Mark merges the PR to `origin/main`:

- Move board item Status to **Done**.
- Delete the feature branch from origin (Mark's repo): `git push origin --delete <branch-name>`

## After publish

After opening the PR:

- Move board item Status from **In Progress** to **Review**.

## Adjustment capture

After the publish is complete, review the session for process gaps before deciding whether any adjustment is needed.

### Consult Bob

The agent plays both roles.

Bob gives recommendations on:

- Whether anything went wrong during the session: PR workflow issues, review feedback patterns, or tooling failures.
- Whether any errors were one-off glitches or indicate a repeatable process gap.
- Whether any finding warrants retooling a script, method, or skill.

Kimi translates Bob's recommendations into concrete actions:

- One-off glitches → record in `temp/HANDOVER.md` only; no persistent adjustment.
- Repeatable process gaps → create an adjustment document in `scripts/adjustments/YYYY-MM-DD-publish-<topic>.md` and append to `scripts/ADJUSTMENTS.md`.

### Decision gate

Create an adjustment **only** if the session reveals a tool, script, or method that needs retooling. An adjustment is a todo, not a historical record. The goal is zero open adjustments.

If no retooling is needed, write a brief note in `temp/HANDOVER.md` and move on.

If a persistent adjustment is needed, write the adjustment document to `scripts/adjustments/YYYY-MM-DD-publish-<topic>.md`. Use the template in `tests-local/method-adjustment.md`. Set status to `unprocessed`. Append one line to `scripts/ADJUSTMENTS.md`.
