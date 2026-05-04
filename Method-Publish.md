# Method: Publish

```text
publish <branch-name>
```

The agent:

1. Reviews commits on the branch not in `upstream/dev`.
2. Confirms which commits to include (interactive).
3. Pushes the branch to origin.
4. Opens PR to `upstream/dev`. Include `Fixes #NNN` in the description **only if the PR actually implements or resolves the issue**. Do not use `Fixes` for documentation-only PRs, specification work, or partial changes. If the PR is related but does not close the issue, use `Related to #NNN` or mention it in the body without the closing keyword.
5. Assigns PR to Mark.
6. Switches back to `main`.
7. Adds a reminder in `AGENTS-LOCAL.md` to delete the feature branch after Mark merges the PR. Set `Ask on or after:` to 3 days hence.
8. After the PR is merged to `upstream/dev`, move board item Status to Ready for Main.
9. Deletes the feature branch from origin: `git push origin --delete <branch-name>`
