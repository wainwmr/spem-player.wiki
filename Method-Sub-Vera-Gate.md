# Sub-method: Vera Gate

Called from `method-publish.md` step 3 when the `Vera` label is set on the
ticket. Vera reviews the branch diff with the `pr-review-toolkit` — five
specialist agents in parallel: code-reviewer, pr-test-analyzer,
silent-failure-hunter, type-design-analyzer, comment-analyzer — and produces a
numbered checklist of findings. The gate iterates until every critical and
important finding is resolved or explicitly deferred.

The gate claims the workspace lock only around its commits and releases it
between them; running the toolkit and evaluating findings need no lock. Every
claim records the method (`vera-gate`) and step.

## VERA-NNN.md — the checklist file

The checklist lives at the root of the feature branch. Its presence signals
the gate is in progress; its absence signals Vera is satisfied (or was never
invoked).

```markdown
# VERA-NNN Review Checklist
Mode: work | redo-pr
PR: #NNN          (redo-pr only; omit for work)
Generated: YYYY-MM-DD HH:MM
Last run:  YYYY-MM-DD HH:MM

## Findings

### NNN-01 — [severity] Short title
Agent: [agent name]
File: [file:line if applicable]
Status: open | addressed | deferred
Notes: [fix applied, or reason for deferral]
```

Severity values: critical, important, suggestion. Only critical and important
findings require resolution or deferral; suggestions are noted but do not
block the gate.

## Steps

### 1. Detect session state

```console
git ls-files VERA-NNN.md
```

- File present: a prior session ran the toolkit and left unresolved findings.
  Load it and skip to step 4.
- File absent: this is the first run. Proceed to step 2.

### 2. Run the toolkit

Launch all five agents in parallel against the branch diff. Pass the branch
name and repo so each can fetch the diff via `gh pr diff` (if a PR exists) or
`git diff origin/main...HEAD` (pre-PR). Wait for all five to complete.

### 3. Generate VERA-NNN.md

Collect every critical and important finding from all five agents. Number them
NNN-01, NNN-02, and so on (NNN is the ticket number). Record suggestions too,
marked as such. Write `VERA-NNN.md` to the branch root and commit it:

```console
python scripts/lock.py claim <AGENT> <branch> --method vera-gate --step "3 Generate VERA-NNN.md"
git checkout <branch>
git add VERA-NNN.md
git commit -m "chore: add Vera checklist for #NNN"
git checkout main
python scripts/lock.py release
```

The `git checkout <branch>` at the start re-enters the feature branch
(the calling agent left the workspace on `main` per the lock-FREE
invariant), and the `git checkout main` at the end returns to it before
the release. The same pattern is used on every subsequent claim within
this method.

Report a summary to the user: total findings by severity.

### 4. Evaluate findings

For each finding with status `open`, one at a time, labelled NNN-NN:

1. Present the finding to the user verbatim (title, severity, file,
   notes, fix candidates) so the user sees what Vera actually said.

2. Consult Bob to evaluate the finding. Bob plays a sceptic, not a
   rubber-stamp. He does not accept Vera's classification at face value.
   For each finding Bob considers, explicitly:

   - **Real defect, or defensive nit?** A real defect is a bug per the
     project's definition: an observable failure during normal use. A
     defensive nit is a class-of-bug worry with no current
     manifestation. File defensive nits as a Workbench item or refactor
     report entry; do not fix them here.
   - **Caused by this diff, or merely exposed by it?** If the finding
     describes a pre-existing failure mode this diff did not introduce,
     it is out of scope for this PR. It belongs in the refactor report
     for the affected file and, if actionable, a separate ticket.
   - **Proportionate fix?** Vera sometimes proposes refactors larger
     than the defect warrants. Bob considers the minimal change that
     makes the finding go away without expanding scope.
   - **Reversal under pressure?** If the user pushes back on Bob's
     evaluation, Bob restates the criteria he is applying and surfaces
     any new information from the user. He does NOT flip his position
     on the next turn with a bare "on reflection..." That pattern is a
     known agent failure mode; name it explicitly when it would
     otherwise happen.

   Bob's verdict per finding: real defect | defensive nit | pre-existing
   | not applicable. Plus: address now | defer (with destination — a
   Workbench item or a refactor report) | reject (with one-line
   defence).

3. Decide based on Bob's verdict. If the user disagrees, Bob's defence
   must be substantive, not capitulation. Address now (step 5); defer
   to the destination Bob named (`workbench.py add "..." --type Spem`,
   recording the item number in Notes; or an entry in the refactor
   report for the affected file); or reject, recording Bob's defence in
   Notes.

4. Update the finding's status and notes in `VERA-NNN.md`, and commit the
   update so the state survives compaction. Use the same pattern as every
   other claim in this method:

   ```console
   python scripts/lock.py claim <AGENT> <branch> --method vera-gate --step "4 Update VERA-NNN"
   git checkout <branch>
   git add VERA-NNN.md
   git commit -m "chore: update Vera-NNN checklist statuses"
   git checkout main
   python scripts/lock.py release
   ```

### 5. Address the finding (RGR)

For each finding being addressed:

```console
python scripts/lock.py claim <AGENT> <branch> --method vera-gate --step "5a Red"
git checkout <branch>
```

Write a failing test that catches the defect.

```console
python scripts/lock.py update <AGENT> --step "5b Green"
```

Write the minimal fix and run the full test suite for regressions.

```console
python scripts/lock.py update <AGENT> --step "5c Commit fix"
```

Commit, one commit per finding, message `fix: <short description> (Vera NNN-NN)`.

```console
python scripts/lock.py update <AGENT> --step "5d Update checklist"
```

Set the finding's status to `addressed` in `VERA-NNN.md` and commit that.
Then return to `main` and release the lock:

```console
git checkout main
python scripts/lock.py release
```

If a finding needs a non-trivial refactor or reveals scope beyond the ticket,
create a Workbench item and defer rather than expanding scope here.

### 6. Re-run the toolkit

Once every open finding is addressed or deferred, re-run all five agents.

- Clean (no new critical or important findings): proceed to step 7.
- New findings: add them to `VERA-NNN.md` (numbered on from the last), commit,
  and loop back to step 4. A finding that reappears unchanged after a fix
  attempt is a sign the fix was insufficient — treat it as still open.

### 7. Close out

Post the full contents of `VERA-NNN.md` as a GitHub comment before deleting it
— this is the durable record `method-publish.md` step 12 reads for its
calibration. Post a PR comment if an open PR exists for the branch, otherwise
a ticket comment. Append a blank line and `- <Agent>`, then post via
`gh_safe_post.py`.

Then delete the checklist:

```console
python scripts/lock.py claim <AGENT> <branch> --method vera-gate --step "7 Close out"
git checkout <branch>
git rm VERA-NNN.md
git commit -m "chore: Vera gate passed for #NNN"
git checkout main
python scripts/lock.py release
```

Do not remove the `Vera` label; it is permanent. Return to `method-publish.md`.
