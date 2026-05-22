```text
publish <branch-name>
```

Open or update the pull request for a feature branch, and carry it through the
Vera gate, the documentation prep, the Review queue gate, and the board move.
Run from the feature branch.

`publish` may be called from `method-work.md` or `method-redo-pr.md`, or
directly by the user. It owns both the Vera decision and the Vera gate.

`publish` claims the workspace lock only around its own mutations — the push
in step 6, the park backup in step 7, the checkout in step 11. The Vera gate
manages its own claims. Every claim records the method and step, so the lock
file shows what is in progress.

## Steps

### 1. Detect mode

Check for an open PR on this branch:

```console
gh pr list --repo wainwmr/spem-player --head <branch> --state open \
  --json number,title,reviewDecision
```

- Open PR found: redo-pr mode. Record the PR number.
- None: work mode.

Backstop: in redo-pr mode, if Mark's feedback is unaddressed — his most recent
review or comment is more recent than the agent's most recent PR comment —
stop and tell the user to run `redo-pr` first. Do not bounce the PR back
unchanged.

### 2. Verify entry state

- `git branch --show-current` is the feature branch for `NNN`.
- `git status --short` is clean.
- Expected git state: on the feature branch, clean, not behind `origin/main`.
  On any mismatch, report what was expected against what was found, and ask
  the user. Do not proceed on a guess.
- A ticket exists for the change. The branch name `andrew/NNN-...` requires a
  ticket number; if none exists, run `ticket` first.

### 3. Vera

If the `Vera` label is not set on the ticket, assess whether to invoke Vera.
Indicators to invoke: a large change (many lines or files); the Area is UI,
Canvas, Controls, or Audio; new user-facing behaviour; async or error-handling
code; the change crosses component or module boundaries; it felt difficult.
Indicators to skip: a single file, a narrow defect fix, no TypeScript logic
changed, a trivial rename. If in doubt, invoke. If the assessment says invoke:

```console
gh issue edit <NNN> --add-label "Vera" --repo wainwmr/spem-player
```

If the `Vera` label is set — now, or from a prior cycle — run the Vera gate
(`method-sub-vera-gate.md`). The gate runs the toolkit, works through the
findings, commits fixes to the branch, and manages its own lock claims.

If the gate ran, run the bug-hunt-opportunity assessment while the gate's code
work is still warm: an honest context-temperature read, and up to three
suggested targets if the context is worth exploiting now.

### 4. UI sign-off

If the ticket's Area is UI, Score, Canvas, Controls, or Audio: list the
UI-facing changes (each file with a one-line description of the visible
change), then pause and ask the user to review in a browser and reply "sign
off" or describe fixes. Wait for explicit sign-off. If fixes are requested,
make them as new commits, rerun tests, and re-present this step.

If the Area is none of those, skip.

### 5. Prepare documentation updates

For every file touched on the branch (`git diff --name-only
origin/main...HEAD`), locate the refactor report(s) in `wiki/` and any
relevant architecture page. Write the intended updates — timestamps, commit
hashes, items closed as `Fixed in #NNN`, coverage changes, new sections —
into the post-merge Workbench item for this ticket ("Post-merge: update docs
for #NNN"). Find or create that item; there is one per ticket, never a
duplicate.

Do not edit the wiki here. Refactor reports and architecture pages describe
`main`; the update is applied after the PR merges, by the project-startup
Workbench review.

### 6. Push

```console
python scripts/lock.py claim <AGENT> <branch> --method publish --step "6 Push"
git push --force-with-lease origin <branch>
python scripts/lock.py release
```

The branch must carry every commit, including any Vera-gate fixes, before the
PR is opened or updated.

### 7. Review queue gate

Read the Review WIP limit:

```console
python -c "import json; print(json.load(open('scripts/board_baseline.json')).get('limits', {}).get('Review', 3))"
```

Count the items under `=== Review ===` in `python scripts/board_check.py`. Do
not count from truncated output; if ambiguous, abort.

- Count at or over the limit (queue full): tell the user the queue is full and
  the PR is deferred. Claim the lock briefly, `git push fork <branch>`,
  release. Add the `pr park` label. Create a Workbench item: "PR ready:
  <branch> (#NNN) — Review queue full". Skip to step 11; do not open a PR.
- Count under the limit: proceed.

### 8. Open or update the PR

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

### 11. Return to main

```console
python scripts/lock.py claim <AGENT> <branch> --method publish --step "11 Return to main"
git checkout main
python scripts/lock.py release
```

### 12. Retrospective

Bob reviews the session for process gaps: was anything a one-off glitch or a
repeatable gap; does any finding warrant retooling a script, method, or skill.
Create a Meta Workbench item only if retooling is genuinely needed; the goal
is zero open items.

If the Vera gate ran, also calibrate: how many findings Vera produced, how
many were genuine, whether any would have shipped undetected. Adjust the
step 3 indicators if the evidence warrants. No change is a valid outcome.

## After Mark merges

`Fixes #NNN` auto-closes the ticket on merge. Branch cleanup is handled by
`branch-tidy`. The post-merge documentation update prepared in step 5 is
applied by the project-startup Workbench review once the ticket is closed.
