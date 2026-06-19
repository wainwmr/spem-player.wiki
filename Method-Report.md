```text
report
```

Fetch upstream and report repository state. No mutation.

`report` fetches `origin` and `fork` and prints a repository intelligence
report: Mark's new commits, your open PRs and their review state, and your
branch divergence from the fork. It mutates nothing and can be run at any
time without disturbing in-flight work. For the deeper review-and-react on new
commits, run `consequences`.

## Steps

### 1. Pre-flight

- Verify `origin` and `fork` remotes exist.
- Verify `gh` CLI is authenticated for github.com.
- Verify current branch is not detached HEAD.
- Report uncommitted changes if present.

### 2. Fetch

- `git fetch origin`
- `git fetch fork`

### 3. Repository intelligence report

- Mark's commits on `origin/main` not yet in your branch:
  `git log --oneline HEAD..origin/main`

- Your open PRs to Mark's repo with review status:
  `python scripts/op.py --agent <AGENT> perseus prs --repo wainwmr/spem-player --state open --author wainwright1000`
  Flag any with `CHANGES_REQUESTED`.

- Branch divergence against your fork:
  `git rev-list --left-right fork/main...main`
  Report commits ahead and behind.

### 4. Stop

Do not rebase, stash, or push. `report` is read-only by design.
