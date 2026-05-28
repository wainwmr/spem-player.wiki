```text
project-startup
```

Run project-specific startup checks for the Spem Player project. Two
phases: a script does the brainless info-gather; the agent synthesises a
briefing from the artifact.

<!-- markdownlint-disable MD007 MD029 -->

## Steps

### 1. Gather

```console
python scripts/op.py boot-data
```

Writes `temp/<AGENT>/startup-data.json` with six data sources:
`lock_status`, `workbench`, `mark_activity`, `ticket_status`,
`branch_tidy`, `bug_hunt_next`. Each source has `ok` and `error`
fields; one failure does not abort the others. The gather runs read-only.

**Pre-flight: if main is behind origin, run `sync` first.** `boot-data`
is read-only so it works even on a stale main, but the artifact's
`ticket_status` and `branch_tidy` are more useful against current
state. Quick check: `git rev-list --count HEAD..origin/main`; if
non-zero, run `sync` before boot-data.

Mutating gathers (sync itself, refactor-report wiki commit via
`apply_board_status.py`) are intentionally NOT in boot-data — they
remain separate methods the agent invokes when the artifact indicates
they are warranted.

### 2. Read project documentation

- `doc/CONTRIBUTING.md` — contribution guidelines, git strategy, PR
  conventions.
- `doc/TESTING.md` — test conventions, running the suite, local
  tooling tests.
- `doc/BUILD.md` — build instructions for scores and bundles.

### 3. Start pytest tasks in background

Launch two background tasks:

- `cd scripts; python -m pytest -q` — covers `scripts/test/`.
- `python -m pytest "C:/Users/Andrew/.local/bin/" -q` — covers
  cross-project scripts in `~/.local/bin/`.

Run each via `Shell` with `run_in_background=true`. Capture both task
IDs. Report: "Script tests running in background (2 suites)."

### 4. Workbench triage

Read `workbench` from the artifact and act:

- **`open_subtype_pr` items** — do-and-close. For each, examine what
  the item asks for, attempt to action it (publish, resolve conflict,
  close the related branch, etc.). Close the Workbench item when
  resolved.

- **`open_subtype_fix` items** — list, sorted oldest-first. Aim for
  zero open; the list is the visibility, the action is on this
  session's capacity.

- **`unset_subtype` items** — triage each: read title/body, assign a
  subtype (`fix`/`feat`/`check`/`doc`/`pr`).

Sub-step (a) is mandatory if any PR-subtype items exist; (b) and (c)
are list-and-decide; the user may want to act in this session or
defer.

### 5. Synthesise briefing

Read the JSON artifact and produce an unscripted briefing for the
user. **No template.** The agent's voice and judgment dominate.

Use this priority order to surface what matters first:

1. **Agent lock.** If `lock_status.free == false`, lead with it:
   "Lock held by <agent> (<method> on <branch>) since <since>".
2. **Actions required** from open PR-subtype items addressed in step 4.
3. **New upstream work** affecting your tickets (extract from
   `ticket_status`).
4. **PR status changes** (from `ticket_status`).
5. **New or stale assigned tickets** (from `ticket_status`).
6. **Branch tidy candidates** (from `branch_tidy`).
7. **Open fix-subtype items** (from step 4 listing).
8. **Mark activity** (`mark_activity.last_seen_at` plus any
   non-routine comments noted).
9. **Bug-hunt queue top three** (from `bug_hunt_next`).
10. **Unset-subtype items** (from step 4 triage).

If nothing significant changed, say so in one sentence.

### 6. Wait for pytest results

- Use `TaskOutput` with each task ID from step 3.
- If still running, wait (block) until completion.
- Report pass/fail count for each suite. If any failed, quote the
  failing test names and ask whether to investigate.
- If all passed, report: "All N script tests passed (M + K)."
