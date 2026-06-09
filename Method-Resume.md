```text
resume <NNN>
```

Return to the feature branch for ticket `NNN` and route to the right next
method. `resume` replaces the former `reopen` and `resume work` commands.

`resume` holds **no workspace lock** and is not a T18 step-gated method (it is
short and order-harmless — see `t18-lock-principles.md` § Method list). Checking
out a branch in your own worktree is a local operation (no shared state), and the
routing in step 3 is read-only, so the method claims nothing.

## Steps

### 1. Pre-flight

`git status --short` must be clean. On a dirty working tree, stop and ask the
user whether to stash, commit, or abort before going further.

### 2. Check out the feature branch

Resolve `NNN` to the feature branch. First try the branch glob
`andrew/<NNN>-*`. If `NNN` is a PR number rather than a ticket number, read
the PR's head branch (`gh pr view <NNN> --repo wainwmr/spem-player --json
headRefName`). If the glob matches more than one branch, ask the user which.

Checking out your own worktree is a local operation — no lock (P2):

```console
git checkout <branch>
```

Use the resolved branch name, not the glob. The branch is expected to exist and
not be behind `origin/main`; on a mismatch (or if the checkout fails), report it
and ask the user.

### 3. Report state and route

- Run `git log --oneline -3` and show the top commits.
- Run `git status --short` to confirm the working tree is clean.
- Show the work-stack breadcrumb (`temp/work-stack.json`, if present)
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
- **First checkpoint of the resumed run = re-init.** When you resume into a
  method (especially mid-method), make your first `lock.py update` the re-init
  form — `--step "<your current step>"`, **no** `--from-step`. A prior session
  of the same method may have left a later step in your per-agent step-log;
  `current_step` returns it (same method), so it would false-trip the from-step
  gate. The re-init reseeds the baseline without an adjacency check; continue
  with `--from-step` on subsequent steps as normal. See AGENTS-LOCAL
  § Step checkpoints.
