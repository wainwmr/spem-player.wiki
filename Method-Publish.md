# Method: Publish

```text
publish <branch-name>
```text

Publish a feature branch as a pull request to `upstream/dev`.

Run this from the feature branch. If you are not on the feature branch, the wrong commits will be pushed.

1. Verify you are on the correct branch.

   - `git branch --show-current` must match `<branch-name>`.

2. Pre-flight checks.

   - Verify the working tree is clean.
   - Verify `upstream/dev` has not moved since branching using `git merge-base --is-ancestor upstream/dev HEAD`. If `upstream/dev` is not an ancestor, rebase the feature branch onto `upstream/dev`. If rebase hits conflicts, stop, resolve, and restart publish.
   - Run `npm run build:ohm` if the branch touches `src/ohmjs/` files.
   - Run the full Vitest suite. If tests fail, stop and fix before publishing.
   - Run e2e tests if the branch includes Playwright tests.
   - Verify `npm run build` or `npx vite build` succeeds.

3. Review commits on the branch not in `upstream/dev`.

   - Print the commit list with `git log upstream/dev..HEAD --oneline`.
   - Summarise each commit for the user.

4. Push the branch to origin.

   - `git push origin <branch-name>`

5. Open PR to `upstream/dev`.

   - Include `See #NNN` in the PR description to link the PR to the board item.
   - Never use `Fixes`, `Closes`, or `Resolves`. The default branch is `dev`, so these keywords would close the issue upon merge to `dev`, bypassing `Ready for Main`.
   - Mark intends to change the repository so PRs target `main` directly after 2026-06-09 (post-concert freeze). At that point, `Fixes #NNN` will become safe and preferred. Until then, use `See #NNN` only.

6. Verify the PR opened successfully.

   - Confirm the PR URL is returned by `gh pr create`.
   - Open the URL in a browser or use `gh pr view` to confirm it is accessible.

7. Switch back to `main` and reset to `upstream/dev`.

   - `git checkout main`
   - `git reset --hard upstream/dev`

8. Add a reminder in `AGENTS-LOCAL.md` to delete the feature branch after Mark merges the PR.

   - Set `Ask on or after:` to 3 days hence.

## After merge

After Mark merges the PR to `upstream/dev`:

- Move board item Status to **Ready for Main**.
- Delete the feature branch from origin: `git push origin --delete <branch-name>`

## After publish

After opening the PR:

- Move board item Status from **In Progress** to **Review**.
