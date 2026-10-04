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

**What `git status` does not cover.** It is authoritative for source state and
for nothing else. The rest of the worktree may be another agent's, left as they
had it, so rebuild rather than trust:

- `dist/` is the last build, possibly theirs. Rebuild before using it, and do
  not trust e2e or preview against it.
- `node_modules/` is fine as it stands unless `pnpm-lock.yaml` changed, in which
  case run `pnpm install`. **Never leave a renamed backup copy of it inside a
  worktree** (`node_modules.npm-old` and the like): the rename escapes every
  name-anchored ignore, exclude and watcher rule at once, and one such backup
  fed `git status` about 9,000 untracked files per refresh and froze the
  window's extension host for hours (2026-06-10).
- Running processes survive on their old state and may not be yours. Check the
  port before starting your own (`netstat -ano | findstr :<port>`): the dev port
  is 5173 plus the worktree's offset, the preview port 4173 plus the same
  offset (`packages/pwa/worktree-ports.ts`).

### 2. Check out the feature branch

Resolve `NNN` to the feature branch. First try the branch glob
`andrew/<NNN>-*`. If `NNN` is a PR number rather than a ticket number, read
the PR's head branch (`gh pr view <NNN> --repo wainwmr/spem-player --json
headRefName`). If the glob matches more than one branch, ask the user which.

Checking out your own worktree is a local operation — no lock (P2):

```console
git checkout <branch>
```

Use the resolved branch name, not the glob. The branch is expected to exist;
on a mismatch (or if the checkout fails), report it and ask the user.

**Epic-parent guard.** An epic (a ticket with native sub-issues) is an
umbrella, not a unit of work. Query its sub-issue count (the native summary,
not a label — see `method-work.md` step 1 for the exact query). If the total
is greater than 0, refuse and redirect: run `work` or `publish` on a child
instead.

**Catch up with `origin/main`.** After checking out the branch, fetch before counting commits behind:

```console
git fetch origin
git rev-list --count HEAD..origin/main
```

If the fetch fails, report that current remote state is unverified. Continue only where the requested work does not depend on claiming the branch is current.

- **Zero** — branch is current; proceed.
- **Non-zero, clean rebase available** (test with `git rebase origin/main`,
  no conflicts) — re-rebase silently before proceeding. This is the common
  case when `origin/main` moved while the branch was parked.

- **Non-zero, rebase conflicts** — abort the rebase, report which files
  conflicted, and ask the user. Manual resolution required.

### 3. Report state and route

- Run `git log --oneline -3` and show the top commits.
- Run `git status --short` to confirm the working tree is clean.
- Show the work-stack breadcrumb (`temp/work-stack.json`, if present)
  so the nested-task context is visible, not just the branch — see
  `tests-local/method-stack.md`.

- If the top commit message starts with `WIP:`, flag it: it must be amended
  or replaced with a proper message before publish.

- Re-derive the situation from git and the PR, and recommend the next method:
  - an open PR exists (regardless of feedback state; `publish` detects and
    stops on unaddressed feedback): run `redo-pr`;

  - a branch mid-implementation with no PR: continue `work` (re-enter it
    mid-method at your last checkpoint; do not re-run it from step 1 — its
    detached-at-`origin/main` pre-flight applies only to starting fresh);
  - a branch that looks complete, with no PR or a parked PR: run `publish`.
- **First checkpoint of the resumed run = re-init.** When you resume into a
  method (especially mid-method), make your first `lock.py update` the re-init
  form — `--step "<your current step>"`, **no** `--from-step`. A prior session
  of the same method may have left a later step in your per-agent step-log;
  `current_step` returns it (same method), so it would false-trip the from-step
  gate. The re-init reseeds the baseline without an adjacency check; continue
  with `--from-step` on subsequent steps as normal. See AGENTS-LOCAL
  § Step checkpoints (T18).
