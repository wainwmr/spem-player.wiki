```text
publish-park
```

Continuation of `method-publish.md` on the conflict path. Pushes the
candidate branch to fork, sets the `pr park` label, files a Workbench
item naming the blocking PR, then closes out with Return-to-main and
Retrospective.

Called from `method-publish.md` step 7's decision when the conflict gate
found a conflict with an open Review PR. The lock is FREE and the
workspace is on `main` at entry (publish steps 5-7 do not claim the
lock; the only remote push for this path lives here, in step 7b).

The parked branch will be rebased onto `origin/main` periodically by
`rebase-parked`. Once Mark merges the conflicting PR, the next
`rebase-parked` will pull the conflicting change into `main`; the rebase
will surface the conflict for local resolution. After resolution, rerun
`publish` — the trial merge will then pass.

Step numbering continues from publish.md: this method's steps are 7b, 11,
and 12. The 7b prefix preserves the historical label (the park action
used to live inside publish.md step 7); the 11 and 12 numbers match the
parallel `method-publish-merge.md` so the post-action retrospective is
described once across both paths.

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
  python scripts/lock.py claim <AGENT> <branch> --method publish-park --step "7b Park"
  git push fork <branch>
  python scripts/lock.py release
  ```

  `git push` names the branch explicitly; no checkout needed. The
  workspace stays on `main`.

- Add the `pr park` label to the candidate's ticket:
  `gh issue edit <NNN> --add-label "pr park" --repo wainwmr/spem-player`.
- Create a Workbench item: `PR ready: <branch> (#NNN) — conflict with PR #<R_num>`.

### 11. Return to main

```console
python scripts/lock.py claim <AGENT> <branch> --method publish-park --step "11 Return to main"
git checkout main
python scripts/lock.py release
```

Restores the lock-FREE-on-main invariant before the retrospective.

### 12. Retrospective

Bob reviews the session for process gaps: was anything a one-off glitch or a
repeatable gap; does any finding warrant retooling a script, method, or skill.
Create a Meta Workbench item only if retooling is genuinely needed; the goal
is zero open items. Fred backstop: any gap Bob surfaces leaves this step either
filed or explicitly declined with a reason — none left dangling.

If the Vera gate ran, also calibrate: how many findings Vera produced, how
many were genuine, whether any would have shipped undetected. Adjust the
step 3 indicators if the evidence warrants. No change is a valid outcome.

If this was a redo-pr (rework after rejection), also reflect as Fred: why was
the PR rejected — a one-off or a recurring class? Does the class warrant a
preventive change? Record the answer; file only if a change is warranted.
