# Method: Investigate

```text
investigate [<item>]
```

Run a single investigation from the Workbench and record the outcome.

## When to Use

This method resolves Workbench Spem items with subtype `investigate` — findings
too suspicious to discard but not confirmed enough to ticket. Most are filed by
the bug-hunt flow (`isitabug` defer at Classify, backstopped by the
`method-bug-hunt-6-report.md` step-1 gate), but any `isitabug` caller
(vera-gate, work, redo-pr, specify) can defer a finding here.

The question to answer lives in the item itself: a question-form title, and a
body carrying **Question** / **Evidence gathered** / **Decision needed** fields
(an isitabug-defer item) or prose plus a matching entry in the refactor
report's "Investigations" section (a bug-hunt item).

Good times to run an investigation:

- Between bug hunts when the queue target is locked by another agent.
- When a small amount of idle time exists and a quick read-only trace is feasible.

## Workspace

**Investigate never edits tracked source — not even to prototype a fix.** This
method only reads. A fix it reveals is a separate `work` task on its own branch
(`AGENTS-LOCAL.md` § State Mutation Rules).

**Investigations are workspace-free.** All evidence-gathering is read-only:
grep, trace, read source files, run existing tests. You do not need the workspace
lock unless you need to write a temporary probe file (use your per-agent `probes/<AGENT>/` subdir — excluded
from git). Never acquire the workspace lock for evidence-gathering alone.

If the investigation confirms a bug and you want to write a fix, that is a
separate `work <N>` task. Release the investigation as concluded and queue the
fix normally. Do not apply the "fix small things now" rule to
investigation findings — a refactor belongs in the refactor report, not
in a code commit.

## Steps

1. **Pick an item.** Run `python scripts/workbench.py list --type Spem` and
   choose an open item with a question-form title. Note its number.

2. **Read the question.** Run `python scripts/workbench.py show <N>`. The
   question to answer is in the item's title and body — an isitabug-defer body
   carries it as **Question** (with **Evidence gathered** and **Decision
   needed**); other bodies carry it as prose. Restate it in one line before
   gathering evidence.

3. **Locate the source.** The item's `Source` field gives the target file
   (e.g. `bug hunt: MusicScore.ts`); when `Source` is unset (producers do not
   reliably set it), take the file from the title or body. Open the refactor
   report (`wiki/refactor-<filename>.md`) and find the matching entry in its
   "Investigations" section; read its **Location** and **Observation** fields.
   An isitabug-defer finding may have no rr entry yet — the item body is then
   the whole brief.

4. **Read the architecture page.** Look up the source file in
   `wiki/Architecture.md` § Pages (the (Area, file) → page mapping, resolved
   through its file globs). Read the matching architecture sub-page if one
   exists. Note known bugs, fragility notes, DOM lifecycle constraints, and
   cross-cutting implications that may affect how you design the probe or
   interpret the evidence.

   If no architecture page is listed for the file, skip this step.

5. **Gather evidence.** Run the trace the prompt asks for:
   - Grep or read the source file at the stated location.
   - Run existing tests if they exercise the relevant path
     (`pnpm --filter @spem/pwa exec vitest run src/test/<file>` — no workspace lock needed).

   - Check git log if history context is needed.

   If the evidence requires a temporary instrumented file, write it to your
   per-agent `probes/<AGENT>/` subdir (excluded from git). Delete it when done.

6. **Call `isitabug`.**

   Assemble the finding context from the evidence gathered in step 5:

   - **Target file** — from the item's `Source` field
     (e.g. `packages/pwa/src/ts/MusicScore.ts:136`).

   - **Finding summary** — one-paragraph description of the suspected problem
     and the fix shape if known.

   - **Evidence pointer** — the probe output, test result, grep hit, or trace
     that supports the finding.

   Call `isitabug` with this context (`tests-local/method-isitabug.md`).
   `isitabug` dedups against the rr, open board tickets, and open Workbench
   items, then classifies and returns one of these outcomes:

   - `(1) modify-rr` — add a Refactor item, add a False positive note, or
     refine an existing rr entry.

   - `(2) new-ticket` — file a Bug (Type `bug`) or Tooling bug (Type `tooling bug`,
     Area `Tooling`) board ticket.
   - `(3) comment-existing` — add new evidence to an existing open board ticket.
   - `(4) nothing-matched` — the finding is already captured; no modification.
   - `(6) yeahweknow` — a real, broken defect the worth-it gate judged not
     worth fixing: recorded as a known defect we ship (executes as step 7e).

   (The numbers match the executors in `method-isitabug.md` § 8.x.)

   Outcome `(5) defer` should be rare on a second pass (the investigation has
   already gathered the evidence `isitabug`'s one-pass budget could not). If
   it occurs, default back to step 5 and gather the specific missing evidence
   `isitabug` flagged, then retry.

7. **Execute the outcome and record the resolution.**

   a. **modify-rr** — update the refactor report per `method-isitabug.md` § 8.1.
      Add the new Refactor item or False positive note, or refine the existing
      entry. The rr update is committed in step 9.

   b. **new-ticket** — file the board ticket via `python scripts/ticket_helper.py`
      per `method-isitabug.md` § 8.2. Add the ticket number inline on the finding's entry in the rr, in linked form, per the v2 model (a ticketed finding carries its ref inline, which `apply_board_status` annotates; there is no separate "Already tracked" section). The rr update is committed in step 9.

   c. **comment-existing** — add a comment to the existing ticket via
      `gh issue comment` per `method-isitabug.md` § 8.3. No rr update needed.

   d. **nothing-matched** — record the `isitabug` outcome line as the
      resolution. Optionally close a stale Workbench item that should have
      been resolved already.

   e. **yeahweknow** — record the finding in the refactor report as a
      YeahWeKnow (a known defect we ship) with its cost/benefit reason, per
      `method-isitabug.md` § 8.6. The rr update is committed in step 9.

   In all cases, close the Workbench item with the `isitabug` outcome line
   in the closing comment:

   ```text
   isitabug(<target>): <outcome> — <pointer>
   ```

   Update the matching **Investigation item** in the rr with a **Resolution**
   line phrased in `what-is-a-bug` terms. Classification (which of the six
   buckets) and disposition (the action taken) are separate layers, so record
   both: the decisive question and the terminal bucket it lands in, then the
   action. A resolved investigation lands in one of the six buckets; an
   **Inconclusive** one names the missing evidence instead and stays
   classification-pending.

   ```text
   **Resolved YYYY-MM-DD:** <bucket>. Question <n> (<question>): <Yes or No>. <one-line why>. <action>.
   ```

   The "why" clause must cite the `main`-evidence checked (a grep, a
   `file:line`, a merged PR). If you cannot cite evidence the change is live,
   record the true state instead of writing "applied/fixed/resolved".

   For example: `**Resolved 2026-06-16:** False Positive. Question 1 (is the
   finding real?): No. The 0/0 coverage is a real observation but the implied
   gap is not. Disposition: modify the refactor report, no ticket.` Tying each
   resolution to the canonical classifier keeps investigation outcomes
   consistent with `bug-hunt-4-classify`.

   - The Workbench back-link on the Investigation entry stays as-is. If for any
     reason it is in plain-text form (`Workbench #NNN`), convert it to the
     linked format: `Item [#NNN](https://github.com/wainwright1000/spem-tools/issues/NNN)`.
     If the back-link is missing entirely, add it to the Investigation entry in
     linked form.

8. **Fred takes charge — recommendations.**

   As Fred, review every finding from the investigation and present
   recommendations. Each finding gets a forward move: a corrective action (plus
   a preventive one where the cause is systemic), an item to file, an explicit
   question for the user, or a reasoned decline. An investigation never closes
   as a bare listing of problems. If the conclusion is `Inconclusive`, state
   what evidence or decision would resolve it. Present to the user, take the
   reversible actions, and act on confirmation for the rest.

9. **Commit the report update.**

   Claim the workspace lock to prevent conflict with a concurrent `update_wiki.py` run.

   First, check and report current state:

   ```console
   python ~/.local/bin/lock.py status
   ```

   Then claim:

   ```console
   python ~/.local/bin/lock.py claim <AGENT> wiki --method investigate --step "9 Commit report"
   ```

   Replace `<AGENT>` with your agent identifier (`AGENTS-LOCAL.md` § Agent
   placeholder). Claim/wait/retry semantics are canonical in `AGENTS-LOCAL.md`
   § Workspace coordination: claim and wait; never commit until your claim is
   granted.

   ```console
   cd wiki && git add refactor-<filename>.md && git commit -m "investigate: resolve <item-title-slug>" && git push
   ```

   ```console
   python ~/.local/bin/lock.py release
   ```

10. **Update HANDOVER.** Note the investigation item number, the `isitabug`
    outcome line, and whether a board ticket or refactor report update was
    produced. **Report PCDs:** add a *Potentially controversial decisions* block
    for the reclassification call where it was a genuine judgement (see
    AGENTS-LOCAL § Potentially controversial decisions).

## Output Format

When reporting completion, say:

```text
Investigation <N> resolved: <bucket> (Question <n>, <question>: <Yes or No>). <isitabug outcome line>
<One sentence summary.>
<If new-ticket: Board ticket #NNN filed.>
<If modify-rr: Added to / updated refactor-<filename>.md.>
<Fred: N actions taken / M filed / K open questions.>
```
