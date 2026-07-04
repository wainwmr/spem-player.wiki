```text
publish-park
```

Continuation of `method-publish.md` on the conflict path. Pushes the
candidate branch to fork, sets the `parked` and `ready` labels, files a
Workbench item naming the blocking PR, then closes out with the Repoint and Retrospective
steps.

Entry preconditions: lock FREE, workspace at its detached rest point (per publish step 7's
exit state).

**End-of-step checkpoints (T18).** Every step ends with a checkpoint recording
its completion; `--method publish-park` is required. The parsed step sequence is
`7b -> 11 -> 12` (numerically non-contiguous but list-adjacent, which is what the
gate checks). The entry step (7b) uses the **re-init form** (`--step "7b Park on
conflict"`, no `--from-step`/`--to-step`) because it crosses the method boundary
from `publish` step 7. The one shared-state step is **7b, the push to fork**:
claim the lock at its start, check the claim's exit code before the push, push,
release, then checkpoint. The `parked` label and Workbench item (still step 7b)
and the return-to-home checkout (step 11) are item-scoped or local — lockless. On
a FATAL (exit 3/4), stop and reconcile; on a failed step, do not checkpoint —
re-run it.

## Steps

### 7b. Park on conflict

- Clean up any temp ref(s) left from the conflict-gate procedure:

  ```bash
  git for-each-ref --format='%(refname)' 'refs/tmp/r-*' \
    | xargs -r -I {} git update-ref -d {}
  ```

- Push the candidate branch to fork (claim the lock around the push,
  since it writes a remote ref):

  ```console
  python ~/.local/bin/lock.py claim <AGENT> <branch> --method publish-park --step "7b Park on conflict"
  git push --force-with-lease fork <branch>
  python ~/.local/bin/lock.py release
  ```

  Confirm the claim succeeded (exit 0; on exit 5 retry) before the push. The
  `git push` names the branch explicitly; no checkout needed. The
  workspace stays at its detached rest point.

- **Verify both gates are settled before parking.** Read the ticket's trust
  labels. Parking requires the Vera gate and the UI sign-off both settled
  (`vera done`/`vera skip` and `UI done`/`UI skip`), so the parked branch is
  safe to auto-unpark with no human step owed. If `vera...` or `UI...` is still
  owed, stop and report: the gates run in `publish` steps 3-4 before the
  conflict gate, so an owed gate here is the #598 mongrel, not a normal state.

- Set `parked` and `ready` on the candidate's ticket (parked work is complete
  and queue-held, so it carries both):
  `python scripts/op.py issue-label <NNN> --add "parked" --add "ready" --repo wainwmr/spem-player`.

- Create a Workbench item (subtype=pr) naming the park reason — one of
  `PR ready: <branch> (#NNN) — conflict with PR #<R_num>` (conflict gate),
  `PR ready: <branch> (#NNN) — Review WIP limit reached (<count> >= <limit>)`
  (soft Review WIP limit; work mode only),
  `PR ready: <branch> (#NNN) — throttle: usage <overallStatus>, only High publishes`
  (usage throttle; work mode only; Item #646),
  `PR ready: <branch> (#NNN) — blocked by #<MMM> (not yet merged)`
  (blocked-by dependency; work mode only), or
  `PR ready: <branch> (#NNN) — expensive batching: an expensive PR is already in Review`
  (SVG-cache-bust batching; work mode only).
  Pass no readiness flag: `workbench.py add` defaults a `pr` subtype to
  `blocked`, which is correct — a parked branch waits on the queue draining, a
  non-issue dependency the sweep owns (Item #1046). Never pass `--buildable`: that
  surfaces the park on the dashboard's ready-to-dispatch panel.

- Arm the autonomous sweep so this parked branch is picked up when Review
  drains: `touch ~/.tele-sweep-on` (local, no lock; idempotent). Any agent's
  park arms the switch; TELE actions it when up, and `scripts/sweep_switch.py`
  removes the switch once the park fully drains (invoked from `publish-merge` step 10 and
  from the autonomous sweep).

The `parked` label and the Workbench item are item-scoped — no lock. Checkpoint
the completed step (re-init entry — 7b is this method's first step):

```console
python ~/.local/bin/lock.py update <AGENT> --method publish-park --step "7b Park on conflict"
```

### 11. Repoint to detached origin/main

A local checkout in your own worktree needs no lock (P2). Repoint to the
detached rest point, then checkpoint:

```console
git checkout --detach origin/main
python ~/.local/bin/lock.py update <AGENT> --method publish-park --from-step "7b Park on conflict" --to-step "11 Repoint to detached origin/main"
```

Restores the detached rest point before the retrospective.

### 12. Retrospective

**Report PCDs.** In your handback, include a *Potentially controversial
decisions* block for publish's own calls (the Vera decision, conflict-gate
routing, the park decision) — see AGENTS-LOCAL § Potentially controversial
decisions.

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
python ~/.local/bin/lock.py update <AGENT> --method publish-park --from-step "11 Repoint to detached origin/main" --to-step "12 Retrospective"
```
