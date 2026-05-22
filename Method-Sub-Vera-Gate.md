# Sub-method: Vera Gate

Called from `method-publish.md` when the `Vera` label is set on the ticket.

Vera reviews the branch diff using the `pr-review-toolkit` (five specialist
agents: code-reviewer, pr-test-analyzer, silent-failure-hunter,
type-design-analyzer, comment-analyzer) and produces a numbered checklist of
findings. The gate iterates until all findings are resolved or explicitly
deferred.

The loop structure mirrors `method-redo-pr.md` steps 3–7: evaluate feedback,
consult Bob, implement. Vera is the reviewer; the process is the same.

## VERA-NNN.md — the checklist file

The checklist lives at the root of the feature branch. Its presence signals
that the gate is in progress; its absence signals that Vera is satisfied (or
was never invoked).

Format:

```markdown
# VERA-NNN Review Checklist
Mode: work | redo-pr
PR: #NNN          ← redo-pr only; omit for work
Generated: YYYY-MM-DD HH:MM
Last run:  YYYY-MM-DD HH:MM

## Findings

### NNN-01 — [severity] Short title
Agent: [agent name]
File: [file:line if applicable]
Status: open | addressed | deferred
Notes: [fix applied, or reason for deferral]

### NNN-02 
```

Severity values: critical, important, suggestion. Only critical and important
findings require resolution or deferral. Suggestions may be noted but do not
block the gate.

## Steps

### On entry: detect session state

Check whether `VERA-NNN.md` already exists on the branch:

```console
git ls-files VERA-NNN.md
```

- File present: a prior session ran the toolkit and left unresolved
  findings. Load the file. Skip to step 3 (evaluate open findings).
- File absent: this is the first run. Proceed to step 1.

### Step 1 — Run the toolkit

Run all five agents in parallel against the branch diff. Pass the branch name
and repo so each agent can fetch the diff via `gh pr diff` (if a PR exists) or
`git diff origin/main...HEAD` (if pre-PR).

Agents to launch (all in parallel):

- `pr-review-toolkit:code-reviewer`
- `pr-review-toolkit:pr-test-analyzer`
- `pr-review-toolkit:silent-failure-hunter`
- `pr-review-toolkit:type-design-analyzer`
- `pr-review-toolkit:comment-analyzer`

Wait for all agents to complete before proceeding.

### Step 2 — Generate VERA-NNN.md

Collect all critical and important findings from all agents. Number them
sequentially: NNN-01, NNN-02, …, where NNN is the ticket number.

Suggestions are recorded but marked as such and do not block the gate.

Write `VERA-NNN.md` to the branch root and commit it:

```console
git add VERA-NNN.md
git commit -m "chore: add Vera checklist for #NNN"
```

Report a summary to the user: total findings by severity.

### Step 3 — Evaluate findings (with Bob)

For each finding with status `open`:

1. Present the finding to the user (one at a time, labelled NNN-NN).

2. Evaluate (agent plays both roles, as in `method-redo-pr.md` step 3):
   - Valid: the finding identifies a real defect or gap.
   - Debatable: the finding is plausible but the agent disagrees; frame
     the disagreement as a question (same convention as Mark's feedback).
   - Not applicable: the finding does not apply to this codebase or context;
     record the reason.

3. Consult Bob on the approach for valid findings (agent plays both roles).
   Bob gives recommendations on testing strategy and implementation scope,
   exactly as in `method-redo-pr.md` step 5.

4. Decide:
   - Address now: proceed to step 4 (RGR).
   - Defer to Workbench: create a Spem Workbench item
     (`python scripts/workbench.py add "..." --type Spem`) and mark the finding
     as `deferred` with the item number in Notes.
   - Reject: mark as `deferred` with the reasoning. The agent must be
     prepared to defend this if asked.

5. Update VERA-NNN.md with the status and notes. Commit the update after
   each finding to preserve state across compaction.

### Step 4 — Address the finding (RGR)

For each finding being addressed:

1. Write a failing test that would catch the defect (red).
2. Write the minimal fix to pass (green).
3. Run the full test suite to confirm no regressions.
4. Commit: one commit per finding. Message format: `fix: <short description>
   (Vera NNN-NN)`.

5. Update the finding's status in VERA-NNN.md to `addressed`. Commit the update.

If a finding requires a non-trivial refactor or reveals scope beyond the
original ticket, create a Workbench item and defer rather than expanding scope
here.

### Step 5 — Re-run the toolkit

Once all open findings are either addressed or deferred, re-run all five agents.

- Clean (no new critical or important findings): proceed to step 6.
- New findings: add them to VERA-NNN.md (numbered continuing from the last),
  commit, and loop back to step 3.

A finding that reappears unchanged after a fix attempt is a signal that the fix
was insufficient. Treat it as still open.

### Step 6 — Close out

#### Post findings to GitHub

Before deleting the checklist, post the full contents of `VERA-NNN.md` as a
GitHub comment. This is the durable record; it is what step 8b of
`method-publish.md` retrieves for its retrospective.

1. Detect where to post:

   ```console
   gh pr list --repo wainwmr/spem-player --head <branch> --state open \
     --json number,title
   ```

   - PR found: post as a PR comment. Record the PR number.
   - No PR: post as a ticket comment. Use ticket number NNN from the
     `VERA-NNN.md` header.

2. Append a blank line and `- <Agent>` to the end of `VERA-NNN.md`.

3. Post via `gh_safe_post.py`:

   ```console
   # PR mode:
   python ~/.local/bin/gh_safe_post.py pr comment <num> \
     --repo wainwmr/spem-player --body-file VERA-NNN.md

   # Ticket mode:
   python ~/.local/bin/gh_safe_post.py issue comment <NNN> \
     --repo wainwmr/spem-player --body-file VERA-NNN.md
   ```

#### Delete and commit

```console
git rm VERA-NNN.md
git commit -m "chore: Vera gate passed for #NNN"
```

Do not remove the `Vera` label from the ticket. The label is permanent: it
signals that this ticket requires Vera sign-off on every future rework cycle.

Fall through to the next step in `method-publish.md`.
