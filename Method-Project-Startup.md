```text
project-startup

Run project-specific startup checks for the Spem Player project.

<!-- markdownlint-disable MD007 MD029 -->

## Steps

0. Read project documentation.

   - `doc/CONTRIBUTING.md` — contribution guidelines, git strategy, PR conventions.
   - `doc/TESTING.md` — test conventions, running the suite, local tooling tests.
   - `doc/BUILD.md` — build instructions for scores and bundles.

1. Start Pytest script tests in background.

   Launch two background tasks:

   - `cd scripts; python -m pytest -q` — covers `scripts/test/` (475 tests).
   - `python -m pytest "C:/Users/Andrew/.local/bin/" -q` — covers cross-project
     scripts in `~/.local/bin/` (e.g. `recover_extract.py`, `session_parse.py`).

   Run each via `Shell` with `run_in_background=true`. Capture both task IDs.
   Report: "Script tests running in background (2 suites)."

2. Run `sync`.

   - See `tests-local/method-sync.md`.
   - Fetches origin, rebases onto `origin/main`, pushes to fork.

3. Branch tidy.

   - Run `python scripts/branch_tidy.py --include-origin --include-fork`.
     This step is mandatory; do not skip it. The script's default is
     proper-mode (delete safe-to-delete branches on local, origin, and
     fork). Pass `--dry-run` only if you specifically want a preview
     instead of action.
   - Report what was deleted, what remains as anomalies, and any errors.

4. Run `ticket-status`.

   - See `tests-local/method-ticket-status.md`.

5. Workbench item review.

   - Run `python scripts/workbench.py list`.
   - Report one-line summaries of all recent open items (both Spem and Meta).

6. Refresh refactor report status annotations.

   - Run `python scripts/apply_board_status.py`.
   - If any reports were updated, commit the wiki:
     `cd wiki && git add -A && git commit -m "chore: refresh board status annotations" && git push`.
   - Report: "N reports updated." or "No changes."

7. Synthesise what the user needs to know.

   - First, collect Mark's activity data following `tests-local/method-mark.md`. Do not produce interim output — hold the findings for the briefing below.
   - Combine all findings (sync state, Mark activity, ticket status, branch tidy,
     Workbench items) into a single briefing.
   - Priority order:
     0. Agent lock: run `python scripts/lock.py status`. If `HELD`, surface it:
        "Lock held by <agent> (<operation> on <branch>) since <since>". This warns
        the user that another agent currently holds the workspace lock.
     1. Actions required (respond to PR feedback, avoid conflicting files).
     2. New upstream work that affects your tickets.
     3. PR status changes.
     4. New or stale tickets assigned to you.
     5. Branch tidy candidates (if any).
     6. Workbench items the user chose to address.
     7. When Mark was last seen and what he was doing (always include, even if quiet).
     8. Bug hunt queue: run `method-bughunt-rerank.md`.

        This handles reason hygiene, re-ranking if needed, and reporting the
        next three bughunt targets. See that method for full detail.
   - If nothing significant changed, say so in one sentence.

8. Wait for script test results.

   - Use `TaskOutput` with each task ID from step 1.
   - If still running, wait (block) until completion.
   - Report pass/fail count for each suite. If any failed, quote the failing
     test names and ask whether to investigate.
   - If all passed, report: "All N script tests passed (M + K)."
