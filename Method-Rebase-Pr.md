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

**Claim only around each push.** Step 3 pushes each rebased branch to origin,
the one shared-state touch (origin refs are lock-protected). Claim the lock
immediately before each `git push` and release immediately after; never hold it
across the local work (inspect, checkout, squash, drop, rebase, repoint). Check
the claim's exit code before pushing. Step 3 records a single end-of-step
checkpoint once the whole PR loop has run.

**On failure, do not checkpoint.** If a PR fails part-way (a rebase conflict, a
rejected push), abort cleanly, leave that PR on its old base, note it for the
step 4 report, and move to the next PR. Do not record step 3's checkpoint until
the loop completes.

**Lockless local steps.** Fetch, branch inspection, checkout, rebase, squash,
commit drop, and repointing to the detached rest point are local work in your
isolated worktree and need no lock.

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
python scripts/op.py --agent <AGENT> perseus prs --repo wainwmr/spem-player --state open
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

### 3. Process each target PR

Loop over the confirmed PRs from step 2, in order. Each PR runs the same cycle:
inspect, apply whichever single transformation fits, push, repoint. Record each
PR's outcome as you go. Everything here is local worktree work except the push,
which holds the lock for its moment only.

For each PR, in order:

1. **Inspect commits** with `git log origin/main..<branch> --oneline`, and
   categorise:
   - **Clean** — commits are each a coherent standalone change (for example, a
     code change plus a build-artifact regeneration). Keep them separate; rebase
     only.
   - **Squash candidate** — iterative fix-the-fix commits that add noise to the
     review history. Squash without pausing for approval; report the squashed
     message in the retrospective.
   - **Drop candidate** — a leftover commit from an older base (for example, a
     shared doc commit that no longer belongs). Drop it with `git rebase --onto`.
2. **Checkout** with `git checkout <branch>`.
3. **Apply exactly one transformation**, matching the categorisation. Rebase
   first in every case, so a stale `reset --soft` cannot pick up the accumulated
   `origin/main` diff:
   - **Squash:** count the branch's own commits with
     `n=$(git rev-list --count origin/main..HEAD)`, then `git rebase origin/main`,
     `git reset --soft HEAD~$n`, and one `git commit -m "<agreed message>"`.
   - **Drop:** identify the commit to remove from the inspect log. Run
     `git rebase --onto <parent-of-commit-to-drop> <commit-to-drop> <branch>`.
     For a leftover commit at the start of the branch, the parent is `origin/main`.
   - **Clean (no squash or drop):** `git rebase origin/main`.
   - **On any rebase conflict**, run `git rebase --abort`, leave the PR on its
     old base, note the conflict for step 4, and move to the next PR. rebase-pr
     does not resolve conflicts inline (a conflicting open PR is Mark's to see);
     never leave the repo mid-rebase.
4. **Verify clean and push**:
   - Run `git diff --check` to catch leftover conflict markers.
   - **Re-run the check gate on the rebased tip, before the push.** A clean rebase
     is not a working branch: git detects clashing *text*, and cannot know that
     this branch's own new rule makes a file that arrived on main afterwards
     illegal. This push goes to origin, in front of Mark, so it has the same
     exposure as `publish`, and this is a rare manual command, so one run costs
     nothing.

     ```console
     pnpm --filter @spem/pwa check
     pnpm test
     ```

     If the gate fails, **do not push**. Leave the PR on its old base, note it for
     the step 4 report, and move to the next PR: the branch needs a repair, not a
     rebase. (PR #808 reached Mark with red CI exactly this way on 2026-07-13; Item
     [#1305](https://github.com/wainwright1000/spem-tools/issues/1305).)
   - Check for external commits:
     `git log origin/main..<branch> --format='%an' | sort -u`.
     If any author other than the agent appears, do not force-push; release the
     lock, repoint to detached `origin/main`, and note the PR for step 4.
   - Push to origin under a momentary lock claim (commands below).
5. **Repoint and move on** with `git checkout --detach origin/main`, then take
   the next PR. If a peer is queued and PRs remain, the queue-pressure line is
   your cue to `pause work` between PRs.

The push in item 4 is the only shared-state action, so it is the only point that
claims the lock (claim, push to origin, release):

```console
python ~/.local/bin/lock.py claim <AGENT> <AGENT> --method rebase-pr --step "3 Process PRs" --interval 1 --timeout 290
git push --force-with-lease origin <branch>
python ~/.local/bin/lock.py release
```

`--force-with-lease` refuses if the remote branch moved since your last fetch; if
it does, run `git fetch origin` and inspect what changed before retrying rather
than forcing blindly.

Record step 3's checkpoint once, after the loop has run for every PR (this holds
even when step 2 confirmed no PRs, because the step still completes):

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-pr --from-step "2 Identify target PRs" --to-step "3 Process PRs"
```

### 4. Confirm at rest and report

Confirm you are detached at `origin/main` (`git rev-parse --abbrev-ref HEAD`
prints `HEAD`). Step 3 repoints after each PR, so this should already hold; if it
does not, run `git checkout --detach origin/main`.

Summarise outcomes in the handover document and report to the user, as a list
rather than a table:

```markdown
## rebase-pr — YYYY-MM-DD HH:MM

- #284 andrew/268-svg-dedup: rebase only, clean.
- #291 andrew/3xx-...: squashed (<one-line message>), then rebased clean.
- #293 andrew/3yy-...: conflict on <file>, skipped (left on old base).
```

Cover which PRs were rebased cleanly, which were squashed or had commits dropped,
which hit conflicts and were skipped (with what conflicted), and any PRs skipped
because Mark appeared active.

```console
python ~/.local/bin/lock.py update <AGENT> --method rebase-pr --from-step "3 Process PRs" --to-step "4 Confirm at rest and report"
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
