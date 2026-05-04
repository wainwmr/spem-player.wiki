# Method: Publish

```text
publish <branch-name>
```

Publish a feature branch as a pull request to `upstream/dev`.

1. Pre-flight checks.

   - Verify the working tree is clean.
   - Verify `upstream/dev` has not moved since branching. If it has, rebase the feature branch onto `upstream/dev`.
   - Run the full Vitest suite. If tests fail, stop and fix before publishing.
   - Run e2e tests if the branch includes Playwright tests.
   - Verify `npm run build` or `npx vite build` succeeds.

2. Review commits on the branch not in `upstream/dev`.

   - Print the commit list with `git log upstream/dev..HEAD --oneline`.
   - Summarise each commit for the user.

3. Push the branch to origin.

   - `git push origin <branch-name>`

4. Open PR to `upstream/dev`.

   - Include `Fixes #NNN` in the description only if the PR actually implements or resolves the issue.
   - Do not use `Fixes` for documentation-only PRs, specification work, or partial changes.
   - If the PR is related but does not close the issue, use `Related to #NNN`.

5. Switch back to `main` and reset to `upstream/dev`.

   - `git checkout main`
   - `git reset --hard upstream/dev`

6. Add a reminder in `AGENTS-LOCAL.md` to delete the feature branch after Mark merges the PR.

   - Set `Ask on or after:` to 3 days hence.

## After merge

After Mark merges the PR to `upstream/dev`:

- Move board item Status to **Ready for Main**.
- Delete the feature branch from origin: `git push origin --delete <branch-name>`
