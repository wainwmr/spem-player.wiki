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
python scripts/op.py boot-data [--sync] [--update-status] [--rerank] [--pytest]
```

Writes `temp/startup-data.json` with six data sources:
`lock_status`, `workbench`, `mark_activity`, `ticket_status`,
`branch_tidy`, `bug_hunt_next`. Each source has `ok` and `error`
fields; one failure does not abort the others. The gather itself runs
read-only.

Three optional pre-steps run in order before the gather when their flag is
set (`--update-status` and `--rerank` mutate; `--sync` is read-only):

- `--sync` fetches `origin` so the gather sees current remote state. It is
  read-only: the detached rest point is never committed to, so there is nothing to
  rebase or fast-forward, and no push.

- `--update-status` runs `apply_board_status.py` to refresh refactor
  reports' "Already tracked" annotations.

- `--rerank` runs `rerank_bughunt.py` to recalculate bug-hunt-queue
  priorities.

- `--pytest` runs both pytest suites (`scripts/test/` and
  `~/.local/bin/`) synchronously after the gather and merges results
  into the artifact's `pytest` key. Cross-agent: every agent uses the
  same invocation. When used, steps 3 and 6 below are no-ops.

Any mutating pre-step that fails aborts before the gather runs. If you
omit the flags the gather is purely read-only, as before.

### 1a. Changelog check

```console
python ~/.local/bin/changelog_check.py check --bump
```

Include any new entries in the step 5 briefing.

### 2. Read project documentation

- `doc/CONTRIBUTING.md` — contribution guidelines, git strategy, PR
  conventions.

- `doc/TESTING.md` — test conventions, running the suite, local
  tooling tests.

- `doc/BUILD.md` — build instructions for scores and bundles.

Document stewards (project-specific personas; `boot` loads the cross-project
coaches, these two steward this repo's docs):

- `~/.kimi/skills/arch-coach/SKILL.md` — Archie, steward of `tests-local/ARCH.md`.
- `~/.kimi/skills/agents-coach/SKILL.md` — Aggie, steward of `AGENTS-LOCAL.md`.

### 3. Start pytest tasks in background

**Skip this step if step 1 was invoked with `--pytest`** — the results
are already in the artifact under the `pytest` key.

Otherwise, launch two background tasks:

- `cd scripts; python -m pytest -q` — covers `scripts/test/`.
- `python -m pytest "C:/Users/Andrew/.local/bin/" -q` — covers
  cross-project scripts in `~/.local/bin/`.

Run each in the background via your harness's background-run mechanism
(Claude `Bash run_in_background`, Kimi `Shell run_in_background`,
Copilot `run_in_terminal isBackground`). Capture both task IDs.
Report: "Script tests running in background (2 suites)."

Prefer `--pytest` on step 1 where available: it runs both suites
synchronously, is identical across agents, and makes this step and
step 6 no-ops.

### 4. Workbench triage

Read `workbench` from the artifact and act:

- **`open_subtype_pr` items** — do-and-close. For each, examine what
  the item asks for, attempt to action it (publish, resolve conflict,
  close the related branch, etc.). Close the Workbench item when
  resolved.

- **`open_subtype_doc` items** — do-and-close. These are post-merge
  documentation updates (created by `publish` step 5). Apply the update
  and close the item.

- **`open_subtype_fix` items** — list, sorted oldest-first. Aim for
  zero open; the list is the visibility, the action is on this
  session's capacity.

- **`deferred_decisions` items** — list, sorted oldest-first. These are
  open `check`-subtype items (Spem or Meta) that `isitabug` deferred.
  Pick one and run `investigate <N>` if time and context allow.

- **`unset_subtype` items** — triage each: read title/body, assign a
  subtype (`fix`/`feat`/`check`/`doc`/`pr`).

Sub-step (a) is mandatory if any PR-subtype items exist; (b)–(e)
are list-and-decide; the user may want to act in this session or
defer.

### 5. Synthesise briefing

Read the JSON artifact and produce an unscripted briefing for the
user. **No template.** The agent's voice and judgment dominate.

Use this priority order to surface what matters first:

1. **Agent lock.** If `lock_status.free == false`, lead with it:
   "Lock held by <agent> (<method> on <branch>) since <since>".

2. **Actions required** from open PR-subtype and doc-subtype items
   addressed in step 4.

3. **New upstream work** affecting your tickets (extract from
   `ticket_status`).

4. **PR status changes** (from `ticket_status`).
5. **New or stale assigned tickets** (from `ticket_status`).
6. **Branch tidy candidates** (from `branch_tidy`).
7. **Deferred decisions** (`deferred_decisions` from step 4 — open
   `check` items oldest-first).

8. **Open fix-subtype items** (from step 4 listing).
9. **Mark activity** (`mark_activity.last_seen_at` plus any
   non-routine comments noted).

10. **Bug-hunt queue top three** (from `bug_hunt_next`).
11. **Unset-subtype items** (from step 4 triage).
12. **Consequences.** If `origin/main` is ahead of the `seen` tag
    (`git log --oneline seen..origin/main` is non-empty), run `consequences`
    to review and react to the new commits.

If nothing significant changed, say so in one sentence.

### 6. Wait for pytest results

**Skip this step if step 1 was invoked with `--pytest`** — the
artifact's `pytest` key already holds `{returncode, passed, failed,
skipped, ...}` per suite. Surface the same summary directly.

Otherwise (background tasks from step 3):

- Use `TaskOutput` with each task ID from step 3.
- If still running, wait until completion.
- Report pass/fail count for each suite. If any failed, quote the
  failing test names and ask whether to investigate.

- If all passed, report: "All N script tests passed (M + K)."
