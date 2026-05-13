```text
startup
```

Run project-specific startup checks for the Spem Player project.

<!-- markdownlint-disable MD007 MD029 -->

## Steps

0. Read project documentation.

   - `doc/CONTRIBUTING.md` — contribution guidelines, git strategy, PR conventions.
   - `doc/TESTING.md` — test conventions, running the suite, local tooling tests.
   - `doc/BUILD.md` — build instructions for scores and bundles.

1. Start script tests in background.

   - `cd scripts; python -m pytest -q`
   - Run via `Shell` with `run_in_background=true`.
   - Capture the task ID. Report: "Script tests running in background."

2. Run `report`.

   - See `tests-local/method-sync.md`.
   - Fetch upstream. Report Mark's commits, your open PRs, branch divergence.
   - No mutation.

3. Run `mark`.

   - See `tests-local/method-mark.md`.
   - Produces a single briefing: Mark's recent activity, upstream commits, review status on your PRs.
   - This step covers upstream intelligence and Mark activity in one pass.

4. Delegate board intelligence to `tests-local/method-board.md`.

5. Adjustment review.

   - Run `python scripts/adjustment_check.py`.
   - Report the count and one-line summaries of any unprocessed adjustments.
   - Ask: "Shall we process one of these adjustments now?"
   - If yes, user selects one. Read the detailed file and propose a concrete action.
   - If no, proceed.

5b. Investigation review.

- Run `python scripts/investigation_check.py`.
- Report the count and one-line summaries of any unprocessed investigations.
- Ask: "Shall we investigate one of these now?"
- If yes, user selects one. Read the detailed file and propose a concrete action.
- If no, proceed.

5c. Branch tidy review.

- Run `python scripts/branch_tidy.py` (dry run).
- Report any safe-to-delete branches and anomalies.
- Ask: "Shall we run branch tidy now?"
- If yes, run `python scripts/branch_tidy.py --confirm --include-origin` or with `--yes` if the user approves all candidates.
- If no, proceed.

6. Synthesise what the user needs to know.

   - Combine findings from Mark activity (step 3), board state (step 4), and adjustment review (step 5) into a single briefing.
   - Priority order:
     1. Actions required (respond to PR feedback, avoid conflicting files).
     2. New upstream work that affects your tickets.
     3. PR status changes.
     4. New or stale tickets assigned to you.
     5. Unprocessed adjustments that the user chose to address.
     6. Mark's recent activity (if unusual or relevant).
   - If nothing significant changed, say so in one sentence.
   - End with a concrete question or next-step suggestion.

7. Wait for script test results.

   - Use `TaskOutput` with the task ID from step 1.
   - If still running, wait (block) until completion.
   - Report pass/fail count. If any failed, quote the failing test names and ask whether to investigate.
   - If all passed, report: "All N script tests passed."

3. Do not auto-assess, auto-specify, or auto-work on tickets without explicit user instruction.
