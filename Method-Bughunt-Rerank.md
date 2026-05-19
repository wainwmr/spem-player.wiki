# Method: Bug Hunt — Re-rank Queue

```text
rerank queue

Re-rank the bug hunt queue on demand. Can be called at any time — mid-session,
after a hunt completes, or whenever priorities feel stale.

## When to call

- At project startup (called automatically from `method-project-startup.md` Step 8).
- After completing a bug hunt, if the relative priorities look wrong.
- After adding new targets to the queue.
- Whenever the user runs `rerank queue`.

## Steps

1. Read `tests-local/bughunt-queue.json`.

2. Reason hygiene pass.

   For every entry where `last_run` is set and `reason` is still `"Never scanned."`:
   derive a replacement reason using this lookup order:

   a. Check `tests-local/bughunt-stats.json` for an entry matching the target
      filename. If found, use `refactor_items` and `investigation_items` from there.

   b. If not in the stats file, read `wiki/refactor-<name>.md` and look for a
      `## Summary` block. If present, read counts from the `Refactor items:` and
      `Investigation items:` lines.

   c. If neither exists, count directly from the report: count numbered items or
      `###` subheadings in the `## Refactor items` and `## Investigation items`
      sections.

   Write: `"Scanned <last_run>. <N> refactor items, <N> investigations. See refactor-<name>.md."`

   If no refactor report exists at all, write:
   `"Scanned <last_run>. No refactor report found."`

   This pass is idempotent — entries with non-stale reasons are not touched.

3. Re-rank check.

   If `min(priority)` across entries with empty `status` is ≥ 5, re-rank is needed.
   If `min(priority)` is already 1, no re-rank is needed — skip to step 4.

4. Re-rank (if needed).

   Assign new priority numbers to all entries with empty `status`, numbered from 1
   upward, using these signals (higher priority = lower number):

   - Entries with `last_run: null` rank higher than those with a date.
   - More time since `last_run` increases priority.
   - Open Workbench items that mention the target push it up.
   - Recent relevant git changes (visible in `git log`) push it up.

   Entries with non-empty `status` keep their current priority unchanged.

5. Write `tests-local/bughunt-queue.json` back.

6. Report.

   Show the next three targets with empty `status` (lowest priority numbers),
   each with its reason.
   If any entry has a non-empty `status`, note it: "Active: `<target>` — `<status>`".
