```text
publish-merge
```

Continuation of `method-publish.md` on the no-conflict path. Opens or
updates the PR, verifies it, moves the board item to Review, then closes
out with Return-to-home-branch and Retrospective.

Called from `method-publish.md` step 7's decision when the conflict gate
found no conflict with any open Review PR. The lock is FREE and the
workspace is on your home branch at entry (publish steps 5-7 do not claim the
lock; the origin push moves here, into step 8a).

Step numbering continues from publish.md: this method's steps are 8-12,
matching the original linear publish flow before the split for
T18-friendly branching.

## Steps

### 8. Push to origin and open the PR

#### 8a. Push to origin

```console
python ~/.local/bin/lock.py claim <AGENT> <branch> --method publish-merge --step "8a Push to origin"
git push --force-with-lease origin <branch>
python ~/.local/bin/lock.py release
```

The branch is pushed to origin so `gh pr create` (8b) can reference it.
No checkout needed; `git push origin <branch>` pushes from the local ref
without disturbing the working tree, so the workspace stays on your home branch.

#### 8b. Open or update the PR

If the ticket carries a `pr park` label from an earlier deferral, remove it.

Work mode: `gh pr create`, source `wainwmr/spem-player:<branch>`, target
`main`. The body includes `Fixes #NNN`, so the PR links to the board item and
closes the ticket on merge.

Redo-pr mode: update the PR body if needed (`gh pr edit <num> --body-file`).
Post a comment via `gh_safe_post.py` explaining which Vera findings were
addressed or deferred, and responding to any contested feedback as questions;
end it with a blank line and `- <Agent>`. Re-request Mark's review. There is
no reopen; PRs are not closed.

### 9. Verify the PR

`gh pr view <num>` — confirm the PR is open and its description current.

### 10. Move the board item

Set the ticket's Status from In Progress to Review.

### 11. Return to your home branch

```console
python ~/.local/bin/lock.py claim <AGENT> <branch> --method publish-merge --step "11 Return to your home branch"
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
