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

## Steps

### 0. Pre-flight

- Check the working tree: `git status --short`. If dirty, stop and ask the
  user whether to stash, commit, or abort. Do not proceed with a dirty tree.
- Claim the workspace. First, check and report current state:

  ```console
  python ~/.local/bin/lock.py status
  ```

  Then claim:

  ```console
  python ~/.local/bin/lock.py claim <AGENT> <AGENT> --method rebase-pr --step "0 Pre-flight"
  ```

  Replace `<AGENT>` with your agent name (CLAUDE, KIMI, COPILOT, VERA, TELE, or ZIMI).
  If the claim fails (exit 1): run `workspace status`, report who holds it,
  and do not proceed.
- Confirm you are on your home branch (`<AGENT>`): `git branch --show-current`.

### 1. Fetch and fast-forward your home branch

```console
git fetch origin
git merge --ff-only origin/main
```

`git fetch` updates the remote-tracking ref (`origin/main`) but does **not**
move your home branch. Fast-forwarding your home branch to `origin/main`
keeps it current, so any tooling that reads it sees fresh state rather than
stale data. The `--ff-only` flag refuses any non-fast-forward, guarding
against accidentally merging local work onto your home branch.

Do not proceed to branch inspection until both commands are complete.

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

### 3. For each target PR (in order)

Repeat this step for each confirmed PR. Record the outcome as you go.

#### 3a. Inspect commits

```console
python ~/.local/bin/lock.py update <AGENT> --step "3a Inspect <branch>" --from-step "0 Pre-flight" --to-step "3a Inspect <branch>"
git log origin/main..<branch> --oneline
```

(First PR: `--from-step "0 Pre-flight"`. Subsequent PRs: `--from-step "3g Next PR"`.)

Categorise:

- **Clean** — commits are each a coherent standalone change (e.g. "code
  change" + "regenerate build artifacts"). Keep them separate.
- **Squash candidate** — iterative fix-the-fix sequences that add noise to
  the review history. Squash them without pausing for approval; the squashed
  message is reported in the retrospective.
- **Drop candidate** — a commit that is a leftover from an older base
  (e.g. a shared doc commit that no longer belongs). Use `git rebase --onto`
  to drop it.

#### 3b. Checkout

```console
python ~/.local/bin/lock.py update <AGENT> --step "3b Checkout <branch>" --from-step "3a Inspect <branch>" --to-step "3b Checkout <branch>"
git checkout <branch>
```

#### 3c. Squash (if a squash candidate in Step 3a)

Rebase first, then squash from the rebased position:

```console
python ~/.local/bin/lock.py update <AGENT> --step "3c Squash <branch>" --from-step "3b Checkout <branch>" --to-step "3c Squash <branch>"
git rebase origin/main
git reset --soft HEAD~<n>
git commit -m "<agreed commit message>"
```

Rebase before squashing — `git reset --soft origin/main` on a stale branch
picks up the accumulated diff between the old and new origin/main, producing
an unexpectedly large staged change.

#### 3d. Drop a shared commit (if identified in Step 3a)

```console
python ~/.local/bin/lock.py update <AGENT> --step "3d Drop commit <branch>" --from-step "3b Checkout <branch>" --to-step "3d Drop commit <branch>"
git rebase --onto origin/main <commit-to-drop> <branch>
```

This replays commits after `<commit-to-drop>` onto `origin/main`, removing
the unwanted commit entirely. Resolve any resulting conflicts the same way as
Step 3e.

#### 3e. Rebase (if no squash or drop)

```console
python ~/.local/bin/lock.py update <AGENT> --step "3e Rebase <branch>" --from-step "3b Checkout <branch>" --to-step "3e Rebase <branch>"
git rebase origin/main
```

If the rebase exits non-zero:

- Note the conflict in the handover document.
- Run `git rebase --abort`.
- Proceed to step 3g. Do not leave the repo mid-rebase.

#### 3f. Push

```console
python ~/.local/bin/lock.py update <AGENT> --step "3f Push <branch>" --from-step "3e Rebase <branch>" --to-step "3f Push <branch>"
git push --force-with-lease origin <branch>
```

(`--from-step` is whichever of 3c/3d/3e ran. If squash, `--from-step "3c Squash <branch>"`; if drop, `--from-step "3d Drop commit <branch>"`.)

`--force-with-lease` refuses if the remote branch has been updated since
your last fetch. If it fails, run `git fetch origin` and inspect what changed
before retrying.

#### 3g. Return to your home branch and yield

Return to your home branch:

```console
git checkout <AGENT>
```

If more PRs remain, update the step so peers can see your progress
through the loop:

```console
python ~/.local/bin/lock.py update <AGENT> --step "3g Next PR" --from-step "3f Push <branch>" --to-step "3g Next PR"
```

`update --step` is an in-place label update; it does not yield. Peers
see you advance and the T18 gate records the transition. If a queued
peer is waiting and the remaining PRs will take a while, the
queue-pressure line is your cue to `pause-work`. Then proceed to the
next PR.

### 4. Confirm on your home branch

Verify you are on your home branch (`git branch --show-current`). Step 3g returns to
your home branch (`<AGENT>`) after each PR, so this should always be true. If not, run
`git checkout <AGENT>`.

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

Release the workspace:

```console
python ~/.local/bin/lock.py release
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
