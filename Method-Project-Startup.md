```text
project-startup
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

2. Run `sync`.

   - See `tests-local/method-sync.md`.
   - Fetches origin, rebases onto `origin/main`, pushes to fork.

3. Branch tidy.

   - Run `python scripts/branch_tidy.py` (dry run). This step is mandatory; do not skip it.
   - Report any safe-to-delete branches and anomalies.
   - If there are deletion candidates, ask: "Shall we delete these now?"
   - If yes, run `python scripts/branch_tidy.py --confirm --include-origin`.
   - If no, proceed.

4. Run `ticket-status`.

   - See `tests-local/method-ticket-status.md`.

5. Workbench item review.

   - Run `python scripts/workbench.py list`.
   - Report the count and one-line summaries of all open items (both Spem and Meta).
   - Ask: "Shall we process one of these now?"
   - If yes, user selects one. Read the detailed item via `workbench.py show` and propose a concrete action.
   - If no, proceed.

6. Synthesise what the user needs to know.

   - First, collect Mark's activity data following `tests-local/method-mark.md`.
     Do not produce interim output — hold the findings for the briefing below.
   - Combine all findings (sync state, Mark activity, ticket status, branch tidy,
     Workbench items) into a single briefing.
   - Priority order:
     0. Agent activity: read `temp/agent-activity.json` if it exists. For each key
        that is not stale (live PID and recent timestamp), surface it:
        "Active: <key> — <agent> (PID <pid>, since <since>)". This warns the user
        that another agent is currently running a guarded operation.
     1. Actions required (respond to PR feedback, avoid conflicting files).
     2. New upstream work that affects your tickets.
     3. PR status changes.
     4. New or stale tickets assigned to you.
     5. Branch tidy candidates (if any).
     6. Workbench items the user chose to address.
     7. Mark's recent activity and focus (always include, even if quiet).
     8. Bug hunt queue: read `tests-local/bughunt-queue.json`.

        Re-rank check: if `min(priority)` across entries with empty `status` is ≥ 5,
        re-rank all empty-status entries. Considerations:

        - Entries with `last_run: null` rank higher than those with a date.
        - More time since `last_run` increases priority.
        - Open Workbench items mentioning a target push it up.
        - Recent relevant git changes (visible in `git log`) push it up.

        Renumber all empty-status entries from 1 upward. Entries with non-empty
        `status` keep their current priority unchanged. Write the file back.

        Show the next three targets with empty `status` (lowest priority numbers
        after any re-rank), each with its reason.
        If any entry has a non-empty `status`, note it: "Active: <target> — <status>".
   - If nothing significant changed, say so in one sentence.
   - End with a concrete question or next-step suggestion.

7. Wait for script test results.

   - Use `TaskOutput` with the task ID from step 1.
   - If still running, wait (block) until completion.
   - Report pass/fail count. If any failed, quote the failing test names and ask whether to investigate.
   - If all passed, report: "All N script tests passed."

Do not auto-assess, auto-specify, or auto-work on tickets without explicit user instruction.
