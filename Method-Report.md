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

### 1a. Pre-flight

- Verify the `origin` remote exists; note whether the `fork` remote exists (`fork` is optional per `AGENTS-LOCAL.md` § Staying current).
- Verify `gh` CLI is authenticated for github.com.
- Report the current branch or detached HEAD state; `report` is safe to run from the resting detached HEAD.
- Report uncommitted changes if present.

### 1b. Load Eric nuggets

Run `python scripts/op.py --agent <AGENT> eric load --method report` and read the output before the steps below. These are the method-tier rules for `report`. An empty result is normal, not a failure.

### 2. Fetch

- `git fetch origin`
- If the `fork` remote exists: `git fetch fork`

### 3. Repository intelligence report

Run Andrea's six questions against the report before sending it.

- Mark's commits on `origin/main` not yet in your branch:
  `git log --oneline HEAD..origin/main`

- Your open PRs to Mark's repo with review status:
  `python scripts/op.py --agent <AGENT> perseus prs --repo wainwmr/spem-player --state open --author wainwright1000`
  Flag any with `CHANGES_REQUESTED`.

- If the `fork` remote exists, branch divergence against the current branch:
  `git rev-list --left-right fork/main...HEAD`
  Report commits ahead and behind.

### 4. Stop

Do not rebase, stash, or push. `report` is read-only by design.
