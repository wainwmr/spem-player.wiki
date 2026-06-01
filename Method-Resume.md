```text
resume <NNN>
```

Return to the feature branch for ticket `NNN` and route to the right next
method. `resume` replaces the former `reopen` and `resume work` commands.

## Steps

### 1. Pre-flight

`git status --short` must be clean. On a dirty working tree, stop and ask the
user whether to stash, commit, or abort before going further.

### 2. Claim and check out

Resolve `NNN` to the feature branch. First try the branch glob
`andrew/<NNN>-*`. If `NNN` is a PR number rather than a ticket number, read
the PR's head branch (`gh pr view <NNN> --repo wainwmr/spem-player --json
headRefName`). If the glob matches more than one branch, ask the user which.

```console
python ~/.local/bin/lock.py claim <AGENT> <branch> --method resume --step "2 Claim and check out"
git checkout <branch>
```

Claim with the resolved branch name, not the glob. The claim reports the git
state: the branch is expected to exist and not be behind `origin/main`. On a
mismatch, report it and ask. If the checkout fails, release the lock and
report to the user.

### 3. Report state and route

- Run `git log --oneline -3` and show the top commits.
- Run `git status --short` to confirm the working tree is clean.
- Show the work-stack breadcrumb (`temp/<AGENT>/work-stack.json`, if present)
  so the nested-task context is visible, not just the branch — see
  `tests-local/method-stack.md`.
- If the top commit message starts with `WIP:`, flag it: it must be amended
  or replaced with a proper message before publish.
- Re-derive the situation from git and the PR, and recommend the next method:
  - an open PR with unaddressed Mark feedback (his most recent review or
    comment is more recent than the agent's most recent PR comment): run
    `redo-pr`;
  - a branch mid-implementation with no PR: continue `work`;
  - a branch that looks complete, with no PR or a parked PR: run `publish`.
