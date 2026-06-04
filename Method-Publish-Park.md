```text
publish-park
```

Continuation of `method-publish.md` on the conflict path. Pushes the
candidate branch to fork, sets the `pr park` label, files a Workbench
item naming the blocking PR, then closes out with Return-to-home-branch and
Retrospective.

Entry preconditions: lock FREE, workspace on your home branch (per publish step 7's
exit state). For the parking concept, evolution, and unparking lifecycle
see ARCH.md § PR parking lifecycle.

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
  python ~/.local/bin/lock.py claim <AGENT> <branch> --method publish-park --step "7b Park"
  git push fork <branch>
  python ~/.local/bin/lock.py release
  ```

  `git push` names the branch explicitly; no checkout needed. The
  workspace stays on your home branch.

- Add the `pr park` label to the candidate's ticket:
  `gh issue edit <NNN> --add-label "pr park" --repo wainwmr/spem-player`.
- Create a Workbench item: `PR ready: <branch> (#NNN) — conflict with PR #<R_num>`.

### 11. Return to your home branch

```console
python ~/.local/bin/lock.py claim <AGENT> <branch> --method publish-park --step "11 Return to your home branch"
git checkout <AGENT>
python ~/.local/bin/lock.py release
```

Restores the lock-FREE-on-home-branch invariant before the retrospective.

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
