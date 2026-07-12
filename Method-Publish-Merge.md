```text
publish-merge
```

Continuation of `method-publish.md` on the no-conflict path. Opens or
updates the PR, verifies it, moves the board item to Review, then closes
out with the Repoint and Retrospective steps.

Called from `method-publish.md` step 7's decision when the conflict gate
found no conflict with any open Review PR. The lock is FREE and the
workspace is at its detached rest point at entry (publish steps 5-7 do not claim the
lock; the origin push moves here, into step 8a).

Step numbering continues from publish.md: this method's steps are 8-12,
matching the original linear publish flow before the split for
T18-friendly branching.

**End-of-step checkpoints (T18).** Every step ends with a checkpoint recording
its completion; `--method publish-merge` is required. The entry step (8a) uses
the **re-init form** (`--step "8a Push to origin"`, no `--from-step`/`--to-step`)
because it crosses the method boundary from `publish` step 7. The one
shared-state step is **8a, the push to origin**: claim the lock at its start,
**check the claim's exit code before the push** (exit 0; on exit 5 retry the
same-agent auto-release — never infer lock-holding from a later checkpoint
succeeding), push, release, then record the end-of-step checkpoint. Steps 8b-12
are lockless checkpoints — the board move (step 10) is item-scoped and the
return-to-home checkout (step 11) is local, so neither needs the lock. On a
FATAL (exit 3/4), stop and reconcile; on a failed step, do not checkpoint —
re-run it.

## Steps

### 8. Push to origin and open the PR

### 8a. Push to origin

```console
python ~/.local/bin/lock.py claim <AGENT> <branch> --method publish-merge --step "8a Push to origin"
git push --force-with-lease origin <branch>
python ~/.local/bin/lock.py release
```

The branch is pushed to origin so `gh pr create` (8b) can reference it.
No checkout needed; `git push origin <branch>` pushes from the local ref
without disturbing the working tree, so the workspace stays at its detached rest point.

Checkpoint the completed push (re-init entry — 8a is this method's first step):

```console
python ~/.local/bin/lock.py update <AGENT> --method publish-merge --step "8a Push to origin"
```

### 8b. Open or update the PR

Work mode: `gh pr create`, source `wainwmr/spem-player:<branch>`, target
`main`. The body includes `Fixes #NNN`, so the PR links to the board item and
closes the ticket on merge.

Redo-pr mode: update the PR body if needed (`gh pr edit <num> --body-file`).
Post a comment via
`python ~/.local/bin/gh_safe_post.py issue-comment <num> --body-file <path>`
explaining which Vera findings were addressed or deferred, and responding to
any contested feedback as questions; end it with a blank line and `- <Agent>`. Re-request Mark's review. There is
no reopen; PRs are not closed.

Both modes: run Andrea's six questions against the PR body and any comment
before posting them.

```console
python ~/.local/bin/lock.py update <AGENT> --method publish-merge --from-step "8a Push to origin" --to-step "8b Open or update the PR"
```

### 9. Verify the PR

`gh pr view <num>` — confirm the PR is open and its description current.

```console
python ~/.local/bin/lock.py update <AGENT> --method publish-merge --from-step "8b Open or update the PR" --to-step "9 Verify the PR"
```

### 10. Move the board item

Set the ticket's Status from In Progress to Review, then bring the labels in
line now the PR is open. Do these as one explicit block (previously split
across steps and easy to skip):

- **Move the Status column to Review.**
  `python scripts/op.py --agent <AGENT> board-move <NNN> --to "Review"` — the
  one canonical Status move (item-scoped, no lock, per `work` step 7's
  precedent; self-clears the Perseus board cache, #436/#624).

- **Set the spine to `.WS3`.** `python scripts/ws.py set <NNN>` recomputes from
  ground truth (an open PR now exists, read fresh per #624) and repaints the
  spine, clearing the prior `.WS2`.

- **Remove the deferral flags** that are present: `parked` (from a park) and
  `ready` (from a non-Vera-capable `work` hand-off), plus `rework!` if this was
  a redo-pr re-publish (the reworked PR is back in Review). Remove only the ones
  actually on the ticket so `gh` does not object:
  `python scripts/op.py issue-label <NNN> --repo wainwmr/spem-player --remove-if-present "parked" --remove-if-present "ready" --remove-if-present "rework!"`.

- **Close the park Workbench item** if the ticket was parked (had `parked`): find
  the `PR ready: <branch> (#NNN)` item and run
  `python scripts/workbench.py close <issue-number>`. Its job is done now the ticket
  is in Review, the same close `publish-queue` step 8 does for a swept park.
  Skip if there is none.

- **Turn the autonomous sweep off if the park is now empty** (only if the ticket
  was parked): `python scripts/sweep_switch.py`. It removes `~/.tele-sweep-on`
  when no parked tickets remain on the board; a `stop!`-held parked ticket still
  counts, so it stays on for those. Local, no lock. This is the off-half of the
  pair: `publish-park` arms the switch on a park, this disarms it when the last
  parked ticket clears.

```console
python ~/.local/bin/lock.py update <AGENT> --method publish-merge --from-step "9 Verify the PR" --to-step "10 Move the board item"
```

### 11. Repoint to detached origin/main

A local checkout in your own worktree needs no lock (P2). Repoint to the
detached rest point, then checkpoint:

```console
git checkout --detach origin/main
python ~/.local/bin/lock.py update <AGENT> --method publish-merge --from-step "10 Move the board item" --to-step "11 Repoint to detached origin/main"
```

Restores the detached rest point before the retrospective.

### 12. Retrospective

**Report PCDs.** In your handback, include a *Potentially controversial
decisions* block for publish's own calls (the Vera decision, conflict-gate
routing, UI sign-off, doc-update scoping) — see AGENTS-LOCAL § Potentially
controversial decisions.

Bob reviews the session for process gaps: was anything a one-off glitch or a
repeatable gap; does any finding warrant retooling a script, method, or skill.
Create a Local Workbench item only if retooling is genuinely needed; the goal
is zero open items. Fred backstop: any gap Bob surfaces leaves this step either
filed or explicitly declined with a reason — none left dangling.

If the Vera gate ran, also calibrate: how many findings Vera produced, how
many were genuine, whether any would have shipped undetected. Adjust the
step 3 indicators if the evidence warrants. No change is a valid outcome.

If this was a redo-pr (rework after rejection), also reflect as Fred: why was
the PR rejected — a one-off or a recurring class? Does the class warrant a
preventive change? Record the answer; file only if a change is warranted.

```console
python ~/.local/bin/lock.py update <AGENT> --method publish-merge --from-step "11 Repoint to detached origin/main" --to-step "12 Retrospective"
```
