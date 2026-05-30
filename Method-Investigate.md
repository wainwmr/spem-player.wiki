# Method: Investigate

Run a single investigation from the Workbench and record the outcome.

## When to Use

This method is part of the bug-hunt ecosystem. It resolves Workbench Spem items
that were created during bug-hunt **Classify** when a finding was too
suspicious to discard but not confirmed enough to ticket. The item's `Source`
field gives the originating file (for example, `bug hunt: MusicScore.ts`).

These items have an **Evidence needed** prompt in the refactor report's
"Investigation items" section that tells you exactly what to check.

Good times to run an investigation:

- Between bug hunts when the queue target is locked by another agent.
- When a small amount of idle time exists and a quick read-only trace is feasible.

## Workspace

**Investigations are workspace-free.** All evidence-gathering is read-only:
grep, trace, read source files, run existing tests. You do not need the workspace
lock unless you need to write a temporary probe file (use `probes/` — excluded
from git). Never acquire the workspace lock for evidence-gathering alone.

If the investigation confirms a bug and you want to write a fix, that is a
separate `work <N>` task. Release the investigation as concluded and queue the
fix normally. Do not apply the "fix small things now" rule to
investigation findings — a refactor belongs in the refactor report, not
in a code commit.

## Steps

1. **Pick an item.** Run `python scripts/workbench.py list --type Spem` and
   choose an open item with a question-form title. Note its number.

2. **Read the evidence prompt.** Run `python scripts/workbench.py show <N>`.
   Find the **Evidence needed** line in the body. That is the exact question
   to answer.

3. **Locate the source.** The item's `Source` field gives the target file
   (e.g. `bug hunt: MusicScore.ts`). Open the refactor report
   (`wiki/refactor-<filename>.md`) and find the matching investigation item.
   Read the **Location** and **Observation** fields.

4. **Read the architecture page.** Look up the source file in
   `wiki/Architecture.md` (Related files column). Read the matching
   architecture sub-page if one exists. Note known bugs, fragility notes,
   DOM lifecycle constraints, and cross-cutting implications that may affect
   how you design the probe or interpret the evidence.

   If the source is a build script (`build/*`) or test file (`src/test/*`)
   and no architecture page is listed, skip this step.

5. **Gather evidence.** Run the trace the prompt asks for:
   - Grep or read the source file at the stated location.
   - Run existing tests if they exercise the relevant path
     (`npx vitest run src/test/<file>` — no workspace lock needed).

   - Check git log if history context is needed.

   If the evidence requires a temporary instrumented file, write it to
   `probes/` (excluded from git). Delete it when done.

6. **Write a conclusion.**

   Use the same 5-bucket taxonomy as `wiki/Bug-Hunt-Outcomes.md`. The
   investigation resolves a Workbench item that bug hunt classified as
   **Investigation**; the conclusion maps it to its true category.

   Follow the decision guide from `wiki/Bug-Hunt-Outcomes.md`:

   ```text
   Is it currently breaking something the user can observe?
     Yes → Bug
   Is it currently breaking the build, tests, or CI?
     Yes → Tooling bug
   Is it wrong but works for now, and you are confident?
     Yes → Refactor
   Is it a linter or formatter complaint, or actually fine on reflection?
     Yes → False positive
   None of the above and evidence is still insufficient?
     → Inconclusive
   ```

   Conclusion formats:

   - `Bug: <one-line description of the user-visible failure and when it occurs.>`
   - `Tooling bug: <one-line description of the build, test, or CI breakage.>`
   - `Refactor: <one-line description of the structural improvement.>`
   - `False positive: <one-line explanation of why the concern is unfounded.>`
   - `Inconclusive: <what additional evidence is needed and why it is hard to obtain.>`

   Before writing `Bug`, re-read the definition in `AGENTS-LOCAL.md`
   (Issues, Tickets, and Items > Bug definition). If the finding does not meet
   it, downgrade to `Tooling bug`, `Refactor`, or `False positive`.

7. **Record the outcome.**

   a. Close the Workbench item with the conclusion in the body:

      ```console
      python scripts/workbench.py close <N>
      ```

      Then add the conclusion via the GitHub issue API or by editing the
      issue body manually at `https://github.com/wainwright1000/spem-tools/issues/<N>`.

   b. Update the refactor report in-place:

      - Under the matching **Investigation item**, append a **Resolution**
        line: `**Resolved YYYY-MM-DD:** <conclusion>.`

      - If the conclusion is `Refactor`, add the item to the
        **Refactor items** section. Keep the same concise style as existing
        items (imperative sentence, reference the location if non-obvious).

      - The Workbench back-link in "Already tracked" stays as-is. If for any
        reason it is in plain-text form (`Workbench #NNN`), convert it to the
        linked format: `Item [#NNN](https://github.com/wainwright1000/spem-tools/issues/NNN)`.
        If the back-link is missing entirely, add it to "Already tracked" in
        linked form.

   c. If the conclusion is `Bug` or `Tooling bug`, file a board ticket:

      ```console
      python scripts/ticket.py "<title>" --type bug --body "<body>"
      ```

      For `Tooling bug`, set `Area=Tooling`.

      Link the ticket number in the resolution line:
      `**Resolved YYYY-MM-DD:** Bug — filed as board ticket #NNN.`
      or
      `**Resolved YYYY-MM-DD:** Tooling bug — filed as board ticket #NNN.`

   d. If the conclusion is `Refactor` or `False positive`, no board ticket is
      filed. The outcome is recorded in the refactor report and the closed
      Workbench item only.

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
   python scripts/lock.py status
   ```

   Then claim:

   ```console
   python scripts/lock.py claim <AGENT> wiki --method investigate --step "9 Commit report"
   ```

   Replace `<AGENT>` with your agent name (CLAUDE, KIMI, or COPILOT).
   If the claim fails (exit 1): stop and do not commit until the lock is free.

   ```console
   cd wiki && git add refactor-<filename>.md && git commit -m "investigate: resolve <item-title-slug>" && git push
   ```

   ```console
   python scripts/lock.py release
   ```

10. **Update HANDOVER.** Note the investigation item number, the conclusion
    (Bug / Tooling bug / Refactor / False positive / Inconclusive), and whether
    a board ticket or refactor report update was produced.

## Output Format

When reporting completion, say:

```text
Investigation <N> resolved: <Bug | Tooling bug | Refactor | False positive | Inconclusive>
<One sentence summary.>
<If bug or tooling bug: Board ticket #NNN filed.>
<If refactor: Added to refactor-<filename>.md.>
<Fred: N actions taken / M filed / K open questions.>
```
