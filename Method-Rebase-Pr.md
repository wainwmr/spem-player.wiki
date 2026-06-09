```text
rebase-pr [<pr-number>]
```

Rebase open PR branches onto the current `origin/main` so that Mark can merge
cleanly without doing his own rebase. Optionally squash messy commit sequences
where the split adds no review value.

Run this only when Mark is clearly not active on the PR — rebasing shifts line
anchors for existing review comments and re-triggers CI and GitHub
notifications. When in doubt, leave it.

<!-- markdownlint-disable MD007 MD029 -->

## End-of-step checkpoints (T18)

Every numbered step ends with a checkpoint — its last action is

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-pr --from-step "<n-1 Title>" --to-step "<n Title>"
```

Run entry and loop re-entry use the re-init form (`--step "<n Title>"`, no
`--from-step`/`--to-step`).

**Two-call rule for shared-state steps.** The push in step 3f touches shared
state (origin refs). This step makes **two** calls: a **claim at the step's
start** (wrapping the shared mutation), and the **checkpoint at the step's end**.
Check the claim's exit code before mutating.

**On failure, do not checkpoint.** If a step fails part-way (rebase conflict,
push rejected), do **not** run its checkpoint. Fix and re-run, or skip to the
next PR and revisit later.

**Lockless local steps.** Fetch, branch inspection, checkout, rebase, squash,
commit drop, and repointing to the detached rest point are local work in your isolated worktree and
need no lock.

## Steps

### 0. Pre-flight

- Check the working tree: `git status --short`. If dirty, stop and ask the
  user whether to stash, commit, or abort. Do not proceed with a dirty tree.
- Check and report current lock state:

  ```console
  python ~/.local/bin/lock.py status
  ```

- Confirm you are at rest (detached at `origin/main`): `git rev-parse --abbrev-ref HEAD` prints `HEAD`.

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-pr --step "0 Pre-flight"
```

### 1. Fetch and repoint the detached rest point

```console
git fetch origin
git checkout --detach origin/main
```

`git fetch` updates the remote-tracking ref (`origin/main`); `git checkout
--detach origin/main` repoints your detached rest HEAD onto the fresh
snapshot, so any tooling that reads the worktree sees current state rather
than stale data. There is no home branch to advance — at rest the worktree
*is* `origin/main` — and the clean-tree check in step 0 guarantees no local
work is at risk.

Do not proceed to branch inspection until both commands are complete.

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-pr --from-step "0 Pre-flight" --to-step "1 Fetch and repoint"
```

### 2. Identify target PR(s)

**If a PR number was given:** look up the branch name:

```console
gh pr view <number> --json headRefName,state,updatedAt,reviews,comments
```

Confirm the PR is still open. Record the branch name.

**If no PR number was given:** list all open PRs:

```console
gh pr list --json number,title,headRefName,updatedAt --limit 200
```

For each open PR, consider whether it is a candidate:

- **Candidate** — PR is open, no recent review activity from Mark
  (no new review comments, no `CHANGES_REQUESTED`, no active back-and-forth
  in the last few days). A clean rebase would reduce friction for Mark.
- **Skip** — Mark has posted review comments recently, or a review round is
  visibly in progress. Rebasing now would orphan his comment anchors.

Present the candidate list to the user for confirmation before proceeding.
Do not rebase any PR without explicit user confirmation.

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-pr --from-step "1 Fetch and repoint" --to-step "2 Identify target PRs"
```

### 3. For each target PR (in order)

Repeat this step for each confirmed PR. Record the outcome as you go.

#### 3a. Inspect commits

```console
git log origin/main..<branch> --oneline
```

Categorise:

- **Clean** — commits are each a coherent standalone change (e.g. "code
  change" + "regenerate build artifacts"). Keep them separate.
- **Squash candidate** — iterative fix-the-fix sequences that add noise to
  the review history. Squash them without pausing for approval; the squashed
  message is reported in the retrospective.
- **Drop candidate** — a commit that is a leftover from an older base
  (e.g. a shared doc commit that no longer belongs). Use `git rebase --onto`
  to drop it.

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-pr --from-step "2 Identify target PRs" --to-step "3a Inspect <branch>"
```

On subsequent PRs, use the re-init form:

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-pr --step "3a Inspect <branch>"
```

#### 3b. Checkout

```console
git checkout <branch>
```

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-pr --from-step "3a Inspect <branch>" --to-step "3b Checkout <branch>"
```

#### 3c. Squash (if a squash candidate in Step 3a)

Rebase first, then squash from the rebased position:

```console
git rebase origin/main
git reset --soft HEAD~<n>
git commit -m "<agreed commit message>"
```

Rebase before squashing — `git reset --soft origin/main` on a stale branch
picks up the accumulated diff between the old and new origin/main, producing
an unexpectedly large staged change.

If the rebase exits non-zero, abort (`git rebase --abort`), note the
conflict, and proceed to step 3g. Do not leave the repo mid-rebase.

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-pr --from-step "3b Checkout <branch>" --to-step "3c Squash <branch>"
```

#### 3d. Drop a shared commit (if identified in Step 3a)

```console
git rebase --onto origin/main <commit-to-drop> <branch>
```

This replays commits after `<commit-to-drop>` onto `origin/main`, removing
the unwanted commit entirely.

If the rebase exits non-zero, abort (`git rebase --abort`), note the
conflict, and proceed to step 3g. Do not leave the repo mid-rebase.

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-pr --from-step "3b Checkout <branch>" --to-step "3d Drop commit <branch>"
```

#### 3e. Rebase (if no squash or drop)

```console
git rebase origin/main
```

If the rebase exits non-zero:

- Note the conflict in the handover document.
- Run `git rebase --abort`.
- Proceed to step 3g. Do not leave the repo mid-rebase.

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-pr --from-step "3b Checkout <branch>" --to-step "3e Rebase <branch>"
```

#### 3f. Push

Claim the workspace for the shared-state mutation:

```console
python ~/.local/bin/lock.py claim <AGENT> <AGENT> --method rebase-pr --step "3f Push <branch>" --interval 1 --timeout 290
```

Then push:

```console
git push --force-with-lease origin <branch>
```

Release immediately after the push:

```console
python ~/.local/bin/lock.py release
```

`--force-with-lease` refuses if the remote branch has been updated since
your last fetch. If it fails, run `git fetch origin` and inspect what changed
before retrying.

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-pr --from-step "3c Squash <branch>" --to-step "3f Push <branch>"
```

(If squash was skipped, use whichever of 3d or 3e ran instead:
`--from-step "3d Drop commit <branch>"` or `--from-step "3e Rebase <branch>"`.)

#### 3g. Repoint to detached origin/main and yield

```console
git checkout --detach origin/main
```

If the rebase in 3c, 3d, or 3e failed, use the re-init form (the rebase step
was never recorded):

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-pr --step "3g Next PR"
```

Otherwise:

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-pr --from-step "3f Push <branch>" --to-step "3g Next PR"
```

If a queued peer is waiting and the remaining PRs will take a while,
the queue-pressure line is your cue to `pause-work`. Then proceed to the
next PR.

### 4. Confirm at rest

Verify you are detached at `origin/main` (`git rev-parse --abbrev-ref HEAD` prints `HEAD`). Step 3g repoints to
detached `origin/main` after each PR, so this should always be true. If not, run
`git checkout --detach origin/main`.

If step 3 ran (PRs were processed):

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-pr --from-step "3g Next PR" --to-step "4 Confirm at rest"
```

If no PRs were confirmed (step 3 did not run):

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-pr --step "4 Confirm at rest"
```

### 5. Report

Summarise outcomes:

```markdown
## rebase-pr — YYYY-MM-DD HH:MM

| PR | Branch | Action | Result |
|----|--------|--------|--------|
| #284 | andrew/268-svg-dedup | rebase only | clean |
```

Report:

- Which PRs were rebased cleanly.
- Which were squashed or had commits dropped.
- Which had conflicts and were skipped (with a note on what conflicted).
- Any PRs skipped because Mark appeared active.

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-pr --from-step "4 Confirm at rest" --to-step "5 Report"
```

## Error handling

- **Dirty working tree at Step 0:** Stop. Do not stash automatically. Ask
  the user.
- **Rebase conflict:** Abort the rebase (`git rebase --abort`), note the
  branch, continue to the next PR. Never leave the repo mid-rebase.
- **Push fails (`--force-with-lease` rejected):** Do not retry blindly.
  Run `git fetch origin` and inspect what changed before deciding.
- **Branch not found locally:** Run `git checkout -t origin/<branch>` to
  track it, then proceed.

## When not to use

- Mark has **line-anchored** review comments you want to preserve.
  Rebasing shifts the anchor lines and orphans the comments.
- A review round is visibly mid-flow (back-and-forth in the last few
  hours, multiple recent comments). Rebasing re-triggers notifications
  and disrupts Mark's review.
- You are unsure whether Mark is active on the PR — when in doubt, leave it.

A `CHANGES_REQUESTED` review with only general (non-line-anchored)
comments is **not** automatically a "do not rebase" case. If the CI
failure might be drift-related, a clean rebase is worth trying before
redo-pr.
