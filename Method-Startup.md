```text
startup
```

Run project-specific startup checks for the Spem Player project.

## Steps

0. Read project documentation.

   - `doc/CONTRIBUTING.md` — contribution guidelines, git strategy, PR conventions.
   - `doc/TESTING.md` — test conventions, running the suite, local tooling tests.
   - `doc/BUILD.md` — build instructions for scores and bundles.

1. Run `report`.

   - See `tests-local/method-sync.md`.
   - Fetch upstream. Report Mark's commits, your open PRs, branch divergence.
   - No mutation.

2. Run `mark`.

   - See `tests-local/method-mark.md`.
   - Produces a single briefing: Mark's recent activity, upstream commits, review status on your PRs.
   - This step covers upstream intelligence and Mark activity in one pass.

3. Delegate board intelligence to `tests-local/method-board.md`.

4. Learning review.

   - Run `python scripts/learning_check.py`.
   - Report the count and one-line summaries of any unprocessed learnings.
   - Ask: "Shall we process one of these learnings now?"
   - If yes, user selects one. Read the detailed file and propose a concrete action.
   - If no, proceed.

5. Synthesise what the user needs to know.

   - Combine findings from Mark activity (step 2), board state (step 3), and learning review (step 4) into a single briefing.
   - Priority order:
     1. Actions required (respond to PR feedback, avoid conflicting files).
     2. New upstream work that affects your tickets.
     3. PR status changes.
     4. New or stale tickets assigned to you.
     5. Unprocessed learnings that the user chose to address.
     6. Mark's recent activity (if unusual or relevant).
   - If nothing significant changed, say so in one sentence.
   - End with a concrete question or next-step suggestion.

6. Do not auto-assess, auto-specify, or auto-work on tickets without explicit user instruction.
