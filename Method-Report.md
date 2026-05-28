```text
report
```

Fetch upstream and report repository state. No mutation.

`report` is the read-only counterpart to `method-sync.md`. Sync invokes
report's first three steps inline before claiming the workspace lock and
mutating; report itself can be run on its own at any time without
disturbing in-flight work.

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
  `gh pr list --repo wainwmr/spem-player --state open --author @me --json number,title,updatedAt,reviewDecision`
  Flag any with `CHANGES_REQUESTED`.

- Branch divergence against your fork:
  `git rev-list --left-right fork/main...main`
  Report commits ahead and behind.

### 4. Stop

Do not rebase, stash, or push. `report` is read-only; mutation requires
running `sync` explicitly (see `method-sync.md`).
