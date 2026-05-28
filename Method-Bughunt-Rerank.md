# Method: Bug Hunt — Re-rank Queue

```text
rerank queue
```

Re-rank the bug hunt queue using LLM reasoning. Assesses every target with
empty `status` and assigns new priorities based on risk, age, and topical
signals.

A fast scripted fallback exists at `scripts/rerank_bughunt.py`. Use it only
when context is tight or the user explicitly asks for the script.

## When to call

- Manually after project-startup, if the `bug_hunt_next` field in the
  boot-data artifact looks stale. (Project-startup itself reads the
  current queue but does not re-rank — rerank is mutating, and the
  read-only boot-data gather intentionally excludes it.)
- After completing a bug hunt, if priorities look wrong.
- After adding new targets.
- Whenever the user runs `rerank queue`.

## Steps

1. Read `tests-local/bughunt-queue.json` and `tests-local/bughunt-stats.json`.

2. Read the wiki refactor reports for any target whose reason looks stale or
   fabricated. Verify `last_run` dates against the report `Generated` / `Updated`
   timestamps. If a target claims to have been hunted but the report does not
   exist or has no bug hunt handover, treat it as never hunted.

3. Gather topical signals for each target:

   a. **Open PRs** touching the target (`gh pr list --state open`).
   b. **Open board tickets** for the target area (`python scripts/board_check.py`).
   c. **Open Workbench items** mentioning the target (`python scripts/workbench.py list --type Spem`).
   d. **Recent git changes** on all branches (`git log --all --since "30 days ago" -- <target>`).

4. Reason hygiene — rewrite ALL reason fields.

   For every target with empty `status`, derive a canonical reason:

   - If stats exist: `"Scanned <last_hunt>. <bugs> bugs, <refactor> refactor, <investigations> investigations."`
   - If no stats but report exists: read the `## Summary` block or count items.
   - If never hunted: `"Never hunted."`
   - If hunted but no report: `"Scanned <date>. No refactor report found."`

   Do not preserve hand-written prose from previous sessions.

5. Re-rank using LLM judgment.

   Assign priorities 1..N to all entries with empty `status`. Weigh these
   factors (no rigid formula — use judgment):

   - **Never hunted** — strong signal for top priority
   - **Time since last hunt** — older is more urgent
   - **Risk from stats** — high refactor / investigation / bug counts push up
   - **Topical activity** — open PRs, board tickets, Workbench items, git churn
   - **Cross-file patterns** — if a recent hunt found patterns that implicate this target

   Be willing to override raw age if risk or topicality demands it. A target
   scanned yesterday that has three open PRs and five Workbench items may be
   more urgent than a quiet target scanned two weeks ago.

6. Preserve active hunts.

   Entries with non-empty `status` (`running: <agent>`) keep their current
   priority. Do not reorder them.

7. Write `tests-local/bughunt-queue.json` back.

8. Report the next three targets with empty `status`, each with its reason.
   Note any active hunts.
