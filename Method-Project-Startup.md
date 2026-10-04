```text
project-startup
```

Run project-specific startup checks for the Spem Player project. Two
phases: a script does the brainless info-gather; the agent synthesises a
briefing from the artifact.

<!-- markdownlint-disable MD007 MD029 -->

## End-of-step checkpoints (T18)

`project-startup` is a T18 method but holds **no workspace lock of its
own**; its checkpoints are lockless. Any shared-state work a step performs
(a `publish`, a wiki doc update, the `--update-status` / `--rerank`
pre-steps) is claimed by the script or sub-method that performs it. Every
numbered step ends with a lockless checkpoint:

```console
python ~/.local/bin/lock.py update <AGENT> --method project-startup --from-step "<n-1 Title>" --to-step "<n Title>"
```

The first checkpoint uses the re-init form (`--step "1 Gather"`, no
`--from-step`). Steps 3 and 6 are no-ops when step 1 used `--pytest`, but a
no-op still completes and records its checkpoint, so the chain stays
adjacent.

## Steps

### 1. Gather

```console
python scripts/op.py --agent <AGENT> boot-data [--sync] [--update-status] [--rerank] [--pytest]
```

Writes `temp/startup-data.json` with data sources:
`lock_status`, `project_startup_marker`, `workbench`, `mark_activity`,
`ticket_status`, `branch_tidy`, `bug_hunt_next`, `windows_test_tripwire`,
`consequences_check`, `number_boundary`
(`boot_data._GATHERS` is the authoritative registry). Each source has `ok` and `error`
fields; one failure does not abort the others. The gather itself runs
read-only.

`project_startup_marker` records the last successful project-startup
run and the effective comparison window (`since`), floored at seven
days ago.

Three optional pre-steps run in order before the gather when their flag is
set (`--update-status` and `--rerank` mutate; `--sync` is read-only):

- `--sync` fetches `origin` so the gather sees current remote state. It is
  read-only: the detached rest point is never committed to, so there is nothing to
  rebase or fast-forward, and no push.

- `--update-status` runs `apply_board_status.py` to refresh the inline
  board/item status annotations on ticket and item links in refactor reports.

- `--rerank` runs `rerank_bughunt.py` to recalculate bug-hunt-queue
  priorities.

- `--pytest` runs both pytest suites (`scripts/test/` and
  `~/.local/bin/`) synchronously after the gather and merges results
  into the artifact's `pytest` key. Cross-agent: every agent uses the
  same invocation. When used, steps 3 and 6 below are no-ops (each still records its checkpoint).

Any mutating pre-step that fails aborts before the gather runs. If you
omit the flags the gather is purely read-only, as before.

#### Changelog check

Run `changelog-check` (`~/.local/bin/method-changelog-check.md`): diff each source
against the shared markers, tailor each source that has news via a subagent,
consolidate into one categorised report, and deliver it in the step 5 briefing.
Markers advance only if Andrew engages (no auto-`--bump`). Runnable by any agent;
fail-soft. See the note on Workbench item #400 (the spec it replaced, `spec-changelog-check-v2.md`, was deleted on 18 September 2026).

#### Refactor-report audit (staleness-gated)

Run the staleness-gated incremental validation (Layer 2 of the ad-hoc-edit
validation defence, Item #518):

```console
python scripts/refactor_audit_staleness.py --agent <AGENT>
```

It hashes each `wiki/refactor-*.md`, compares against the hash stored under
that report's filename in `tests-local/refactor-report-hashes.json`, and
**re-validates only the reports whose content changed** since their last
validation (a missing hash counts as changed, so the first run validates all
reports and sets the baseline). This is the cheap backstop that catches any
ad-hoc rr edit (an `isitabug` Modify-rr write, an `apply-shared` note, a hand
annotation) within one boot, with no fragile wiki git-hook. Report the line it
prints ("N stale, M re-validated, K failed"); a failure means a report needs
fixing.

This pass validates reports and updates the shared hash baseline. The script takes a short workspace lock for the baseline update, re-reads the live baseline under that lock, and records a report hash only if its bytes still match those validated. It releases the lock after the write; project-startup itself remains lockless. The full, LLM-driven `audit-refactor-reports`
(Summary reconcile, Known-index regeneration, roll-to-history, count refresh) is
the heavier pass; run it periodically or when the staleness scan flags changes
that need a full re-audit, not every boot. Note any validation failure or
meaningful count change in the step 5 briefing.

#### Archidoc freshness audit

Run the archidoc freshness contract checks (Phase 4 of the doc-system overhaul,
Item #565):

```console
python scripts/archidoc_freshness.py validate
python scripts/archidoc_freshness.py drift
```

`validate` confirms every page's contract block is well-formed, its `Verified
against` SHA is a real commit, and every `Related files` glob resolves to a
tracked path (a glob that resolves to nothing is a removed or renamed citation
— the monorepo-move class). `drift` reports any page whose cited paths changed
on `origin/main` since its `Verified against` SHA. This pass is read-only;
surface a non-empty result in the step 5 briefing as an archidoc-reconcile
action.

#### Wait-state spine audit

Bring the board's wait-state spine in line with ground truth:

```console
python scripts/ws.py audit --fix-computed
```

`--fix-computed` repaints the computed `.WS2`-`.WS9` spine labels to match the
column / branch / open-PR / close-reason; in particular it paints `.WS4`
(completed) or `.WS9` (not_planned / duplicate) on newly-closed tickets from the
native close-reason. It never invents trust and never moves columns, so any
trust or flag anomalies it reports are for the briefing, not auto-fixed. This
step is **mutating** (it repaints labels), so treat it like the
`--update-status` / `--rerank` pre-steps: run it when the startup is allowed to
mutate the board, not on a strictly read-only boot. Surface any anomalies in the
step 5 briefing.

#### Windows test tripwire

Read `windows_test_tripwire` from the artifact. If `fire` is true:

1. Print the self-describing message from `artifact["windows_test_tripwire"]["message"]`.
2. Run the full Vitest suite on Windows:

   ```console
   pnpm test
   ```

   Confirm the repo's actual command if `pnpm test` has changed.

3. Surface each red file as an **ACTION REQUIRED** line in the step 5 briefing,
   e.g. `ACTION REQUIRED: Windows test tripwire — <file> failed (Item #411).`

4. Update the marker to the tested `origin/main` HEAD only if the full Windows test suite passed. On failure, report each red file and leave the marker unchanged so the next project-startup retests that revision:

   ```console
   python scripts/windows_test_tripwire.py --update <current_sha>
   ```

If `fire` is false, record nothing; the tripwire is silent. It fires only when
`origin/main` has advanced since the marker in `scripts/.last_windows_test`; a
quiet week produces no output, a Mark merge fires it once.

#### Playwright browser install

Heal the machine-global Playwright browser cache. A `@playwright/test` bump
leaves the cached `firefox`/`webkit` binaries mismatched, and they then fail to
launch silently (only `chromium` runs), so the e2e suite passes a false partial.
Kick off the install unconditionally: it is idempotent, a fast no-op when the
browsers already match, and a download only after a bump.

```console
pnpm --filter @spem/pwa exec playwright install
```

Run it in the background (your harness's background-run mechanism) and report one
line; do **not** block startup on the download. The cache is machine-global, so
one install heals it for every agent and worktree. See Item #1081.

```console
python ~/.local/bin/lock.py update <AGENT> --method project-startup --step "1 Gather"
```

### 2. Read project documentation

- `doc/CONTRIBUTING.md` — contribution guidelines, git strategy, PR
  conventions.

- `doc/TESTING.md` — test conventions, running the suite, local
  tooling tests.

- `doc/BUILD.md` — build instructions for scores and bundles.

Document stewards (project-specific personas; `boot` loads the cross-project
coaches, these two steward this repo's docs):

- `~/.kimi/skills/arch-coach/SKILL.md` — Archie, steward of `tests-local/ARCH.md`.
- `~/.kimi/skills/agents-coach/SKILL.md` — Aggie, responsible for the rules
  (`AGENTS-LOCAL.md` and Eric).

```console
python ~/.local/bin/lock.py update <AGENT> --method project-startup --from-step "1 Gather" --to-step "2 Read docs"
```

### 3. Start pytest tasks in background

**If step 1 was invoked with `--pytest`, this step is a no-op** -- the
results are already in the artifact under the `pytest` key; record its
checkpoint and proceed. Otherwise, launch two background tasks:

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

```console
python ~/.local/bin/lock.py update <AGENT> --method project-startup --from-step "2 Read docs" --to-step "3 Start pytest"
```

### 4. Workbench triage

Read `workbench` from the artifact and act:

- **`open_subtype_pr` items** — split on the summary's `blocked` flag.
  Unblocked ones: do-and-close — examine what the item asks for, attempt
  to action it (publish, resolve conflict, close the related branch),
  and close the Workbench item when resolved. Blocked ones are
  sweep-owned parks waiting on the Review queue: list them as waiting;
  never action or close them here (the autonomous park-sweep unparks
  them — `tests-local/method-sweep-parked.md`).

- **`open_subtype_doc` items** — split the same way. These are
  post-merge documentation updates (created by `publish` step 5). A
  `blocked` one waits on its ticket merging: list it as waiting. An
  unblocked one is due: apply the update and close the item.

- **`open_subtype_investigate` items** — list, sorted oldest-first.
  Pick one and run `investigate <N>` if time and context allow.

- **`undecided_items`** — list, sorted oldest-first. These are items
  (any Type) whose labels include `undecided`. Route each to Andrew
  for a decision.

- **`local_items`** — the open Local items. **Do not give them a subtype.**
  Subtypes (`investigate`/`doc`/`pr`) are a **Spem**-item concept: they name what
  a Spem item is waiting on (an investigation, a post-merge doc update, a parked
  PR). A Local item has no such lifecycle, so a subtype on one means nothing, and
  an agent that invents one pollutes the field Spem items key on (Andrew's ruling,
  2026-07-14). List them, and check each carries exactly one readiness label
  (`buildable` / `blocked` / `undecided`); an item with none is the only thing here
  that needs an action.

Sub-step (a) is mandatory if any unblocked PR-subtype items exist; (b)–(e)
are list-and-decide; the user may want to act in this session or
defer.

```console
python ~/.local/bin/lock.py update <AGENT> --method project-startup --from-step "3 Start pytest" --to-step "4 Workbench triage"
```

### 5. Synthesise briefing

Read `temp/work-stack.json` if present and print `N deep: <bottom> < … < <top>`, naming the top frame as the resume point. Then read the JSON artifact and produce an unscripted briefing for the user. Use this template to surface what matters first, then add judgment and context:

1. **Last project startup** was `<last_run>` (X days ago).
2. **Lock state.**
3. **Actions required:** Workbench `pr` and `doc` items;
   `consequences` if `seen` is behind; Windows test tripwire failures if any.

4. **Mark activity:** last seen `<time>` and `<activity>`;
   significant comments since startup; context counts;
   significant reviews.

5. **Board / PR status changes since startup.**
6. **Branch tidy summary.**
7. **Workbench fix / deferred / unset items.**
8. **Bug-hunt queue top three.**
9. **Changelog updates.**

After producing the summary, bump the project-startup marker so the
next run compares from now:

```console
python ~/.local/bin/project_startup_marker.py bump SPEM
```

If nothing significant changed, say so in one sentence.

```console
python ~/.local/bin/lock.py update <AGENT> --method project-startup --from-step "4 Workbench triage" --to-step "5 Synthesise briefing"
```

### 6. Wait for pytest results

**If step 1 was invoked with `--pytest`**, the artifact's `pytest` key
already holds `{returncode, passed, failed, skipped, ...}` per suite;
surface that summary directly, then record this step's checkpoint.
Otherwise (background tasks from step 3):

- Use `TaskOutput` with each task ID from step 3.
- If still running, wait until completion.
- Report pass/fail count for each suite. If any failed, quote the
  failing test names and ask whether to investigate.

- If all passed, report: "All N script tests passed (M + K)."

```console
python ~/.local/bin/lock.py update <AGENT> --method project-startup --from-step "5 Synthesise briefing" --to-step "6 Wait pytest"
```
