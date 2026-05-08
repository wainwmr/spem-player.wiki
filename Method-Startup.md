```text
startup
```

Run project-specific startup checks for the Spem Player project.

## Steps

1. Run `report`.

   - See `tests-local/method-sync.md`.
   - Fetch upstream. Report Mark's commits, your open PRs, branch divergence.
   - No mutation.

2. Upstream intelligence.

   - For each new commit on `upstream/dev`: explain what it does, flag significance.
   - Significance categories: test infrastructure, build system, overlapping tickets, workflow documentation.
   - State any action required.

3. Mark activity and PR intelligence.

   - Run `mark`. See `tests-local/method-mark.md`.
   - Last commit timestamp, his recent commits/issues/PRs, review activity on your PRs.
   - Summarise when he was last active and what he was working on.

4. Delegate board intelligence to `tests-local/method-board.md`.

5. Synthesise what the user needs to know.

   - Combine findings from upstream intelligence, Mark activity, and the board method.
   - Priority order:
     1. Actions required (respond to PR feedback, avoid conflicting files).
     2. New upstream work that affects your tickets.
     3. PR status changes.
     4. New or stale tickets assigned to you.
     5. Mark's recent activity (if unusual or relevant).
   - If nothing significant changed, say so in one sentence.
   - End with a concrete question or next-step suggestion.

6. Do not auto-assess, auto-specify, or auto-work on tickets without explicit user instruction.
