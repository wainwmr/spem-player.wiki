# Method: Investigate

Run a single investigation from the Workbench and record the outcome.

## When to Use

Pick up a Workbench Spem item whose source is `bug hunt: <filename>` (or similar)
and whose title is phrased as a question or uncertainty. These items have an
**Evidence needed** prompt in the report's investigation section that tells you
what to check.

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
fix normally.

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

4. **Gather evidence.** Run the trace the prompt asks for:
   - Grep or read the source file at the stated location.
   - Run existing tests if they exercise the relevant path
     (`npx vitest run src/test/<file>` — no workspace lock needed).

   - Check git log if history context is needed.

   If the evidence requires a temporary instrumented file, write it to
   `probes/` (excluded from git). Delete it when done.

5. **Write a conclusion.** One of:
   - `Confirmed bug: <one-line description of what goes wrong and when.>`
   - `Not a bug: <one-line explanation of why the concern is unfounded.>`
   - `Inconclusive: <what additional evidence is needed and why it is hard to obtain.>`

   Before writing `Confirmed bug`, verify the finding meets the definition of
   `bug` in `AGENTS-LOCAL.md`. If it does not, use `Not a bug` or `Inconclusive`
   instead.

6. **Record the outcome.**

   a. Close the Workbench item with the conclusion in the body:

      ```console
      python scripts/workbench.py close <N>
      ```

      Then add the conclusion via the GitHub issue API or by editing the
      issue body manually at `https://github.com/wainwright1000/spem-tools/issues/<N>`.

   b. Update the refactor report's investigation item in-place:

      - Append a **Resolution** line directly under the item:
        `**Resolved YYYY-MM-DD:** <conclusion>.`

      - The Workbench back-link in "Already tracked" stays as-is. If for any
        reason it is in plain-text form (`Workbench #NNN`), convert it to the
        linked format: `Item [#NNN](https://github.com/wainwright1000/spem-tools/issues/NNN)`.

   c. If the conclusion is `Confirmed bug`, re-verify against the definition in
      `AGENTS-LOCAL.md` one final time, then file a board ticket:

      ```console
      python scripts/ticket.py "<title>" --type bug --body "<body>"
      ```

      Link the ticket number in the resolution line:
      `**Resolved YYYY-MM-DD:** Confirmed bug — filed as board ticket #NNN.`

7. **Commit the report update.**

   Claim the workspace lock to prevent conflict with a concurrent `update_wiki.py` run.

   First, check and report current state:

   ```console
   python scripts/lock.py status
   ```

   Then claim:

   ```console
   python scripts/lock.py claim <AGENT> wiki --method investigate --step "7 Commit report"
   ```

   Replace `<AGENT>` with your agent name (CLAUDE, KIMI, or COPILOT).
   If the claim fails (exit 1): stop and do not commit until the lock is free.

   ```console
   cd wiki && git add refactor-<filename>.md && git commit -m "investigate: resolve <item-title-slug>" && git push
   ```

   ```console
   python scripts/lock.py release
   ```

8. **Update HANDOVER.** Note the investigation item number, the conclusion,
   and whether a board ticket was filed.

## Output Format

When reporting completion, say:

```text
Investigation <N> resolved: <Confirmed bug | Not a bug | Inconclusive>
<One sentence summary.>
<If confirmed: Board ticket #NNN filed.>
