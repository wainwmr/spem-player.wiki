# Method: Publish

```text
publish <branch-name>
```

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

   - Include `Fixes #NNN` in the description only if the PR actually implements or resolves the issue.
   - Do not use `Fixes` for documentation-only PRs, specification work, or partial changes.
   - If the PR is related but does not close the issue, use `Related to #NNN`.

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

- Move board item Status from **In Progress** to **Ready for Dev**.
