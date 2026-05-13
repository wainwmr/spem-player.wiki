# Spem Player — Local Agent Instructions

This file contains project-specific instructions, scripts, and workflows
that are local to this clone. It is not shared with upstream.

Upstream repository: `wainwmr/spem-player` (Mark Wainwright).
Local fork: `wainwright1000/spem-player`.

## Rename "adjustment" terminology

- **Set:** 2026-05-11
- **Ask on or after:** immediate
- **Status:** Complete
- **Question:** "Should we rename 'learning' to something less misleading? The current term suggests education or training, but the actual purpose is actionable process retooling. Candidates: retooling, process-fix, method-gap, tooling-note."
- **Answer:** Renamed to 'adjustment'. All files, methods, scripts, and references updated atomically.

## Reminders

### Delete branch andrew/249-help-panel-overlap after merge

- **Set:** 2026-05-12
- **Ask on or after:** 2026-05-15
- **Status:** Complete
- **Question:** "Has PR #265 been merged? If yes, delete the `andrew/249-help-panel-overlap` branch from origin and locally."
- **Answer:** Deleted 2026-05-12 via `branch_tidy`.

### Delete branch andrew/257-update-copyright-years after merge

- **Set:** 2026-05-12
- **Ask on or after:** 2026-05-15
- **Question:** "Has PR #266 been merged? If yes, delete the `andrew/257-update-copyright-years` branch from origin and locally."

### Fix stale build_score tests

- **Set:** 2026-05-12
- **Ask on or after:** immediate
- **Question:** "`scripts/test/test_build_score.py` has 4 failing tests because `build/buildScore.sh` and `build/buildAllScores.sh` were deleted in PR #250 (replaced by Node.js `buildScores.mjs`). Shall we remove the obsolete tests or update them to test `buildScores.mjs` instead?"

### Implement sync_tools improvement plan

- **Set:** 2026-05-12
- **Ask on or after:** immediate
- **Question:** "Shall we implement the sync_tools improvement plan? See `tests-local/plan-sync-tools-improvements.md`. Five steps: write tests, add orphan reporting, add deletion handling, migrate to `.sync-manifest`, add `--prune`."

### sync_tools subdirectory and ignore handling

- **Set:** 2026-05-12
- **Ask on or after:** 2026-05-19
- **Question:** "Have we checked that sync_tools.py copes with adding, deleting, or renaming subdirectories under spem-tools? Also changes to .gitignore or .git/info/exclude. What is our exposure and how do we mitigate it?"

### Consistency check across methods

- **Set:** 2026-05-11
- **Ask on or after:** immediate
- **Question:** "Have we checked method consistency across the suite? Specifically: (1) `method-specify.md` vs `method-work.md` — both touch refactor reports and architecture docs, but with different ordering and depth. Are they aligned? (2) `method-ticket.md` vs `method-publish.md` — both mutate board state; do they have consistent pre-flight checks? (3) All methods that mention `temp/HANDOVER.md` — is the handover structure consistent across methods? (4) Validator scripts — does `validate_refactor_report.py` cover all report types it claims to validate? (5) Wiki sync — `update_wiki.py` is referenced in multiple methods; is the sync procedure consistent?"

### Work on architecture knowledge base integration plan

- **Set:** 2026-05-11
- **Ask on or after:** immediate
- **Status:** Complete
- **Question:** "Has the architecture knowledge base integration plan been progressed? Check: method-restructure-architecture.md created, Architecture-Canvas.md and Architecture-Controls.md created, refactor reports rationalised as pilot, four methods updated with input/output steps."
- **Answer:** method-restructure-architecture.md created. Architecture-Canvas.md and Architecture-Controls.md created and committed. Refactor reports for MusicCanvas.ts and MusicControls.ts rationalised. method-update-architecture-doc.md created. Four methods (specify, work, bug-hunt-per-file, bug-hunt-group) updated with architecture input checks and shared output steps.

### Revisit script testing adjustments

- **Set:** 2026-05-09
- **Ask on or after:** 2026-05-23
- **Question:** "Have we revisited `scripts/TEST_RESULTS_9MAY.md` (backup copy in `tests-local/`)? Check whether any new scripts were added without tests, whether the patterns still hold, and whether any test is flaky or slow enough to deserve a `skip` or `slow` mark."

### Revisit create-copilot auto-trigger

- **Set:** 2026-05-10
- **Ask on or after:** 2026-05-24
- **Question:** "Shall we make `create-copilot` run automatically when the user skill is edited? Review the heuristics in `~/.local/bin/method-create-copilot.md` and decide whether they are mature enough for automatic application."

### Investigate ticket creation minimal info gap

- **Set:** 2026-05-09
- **Ask on or after:** immediate
- **Question:** "Ticket #229 was created without Area being set (populate_board_fields.py had to run separately). Investigate why the ticket creation method did not set minimal fields (Type, Area, Difficulty) automatically. Is this a script bug, a method gap, or expected behaviour? Fix if needed."

### Walkthrough another bug hunt

- **Set:** 2026-05-09
- **Ask on or after:** immediate
- **Question:** "Review the bug hunt output for music-classes.ts and do a walkthrough of the method-bug-hunt-per-file.md method. Check whether the checklist, probe types, and classification principles need updates based on what we learned."

### Review promoted scripts from temp/

- **Set:** 2026-05-09
- **Ask on or after:** 2026-05-16
- **Question:** "Have we reviewed the 7 scripts promoted from `temp/` to `scripts/`? Check quality: module docstrings, hardcoded paths, hardcoded ticket/PR numbers, encoding consistency, and error handling. Decide which to keep, improve, or delete. (Note: `handover_board.py` overlap with `board_stats.py` resolved — `handover_board.py` deleted.)"

### Revisit RECOVERY.md

- **Set:** 2026-05-09
- **Ask on or after:** 2026-05-16
- **Question:** "Have we revisited `tests-local/RECOVERY.md`? Extract any process improvements or method changes suggested by the compaction incident documented there."

### Test session_audit.py

- **Set:** 2026-05-05
- **Ask on or after:** 2026-05-08
- **Question:** "Have we tested `~/.local/bin/session_audit.py`? Run it and verify it finds sessions within the default lookback window, extracts Shell failures, and writes valid JSON to `temp/session_failures.json`. If it fails or produces no output, fix the script."

### Categorise adjustments by simplicity for auto-fixing

- **Set:** 2026-05-10
- **Ask on or after:** 2026-05-17
- **Question:** "Shall we categorise adjustments by simplicity to allow auto-fixing with notification? Consider a triage system: trivial adjustments (typo fixes, stale reference updates) could be auto-applied with a notification; non-trivial adjustments (method changes, new scripts) always require explicit user agreement."

### Authoritative wiki plan

- **Set:** 2026-05-08
- **Ask on or after:** 2026-05-10
- **Question:** "Shall we work on the authoritative wiki plan (see `tests-local/plan-authoritative-wiki.md`)? Review the list of information types, decide which source is canonical for each, and implement any agreed moves."

### Trial: permission logging

- **Set:** 2026-05-10
- **Ask on or after:** 2026-05-11
- **Question:** "How is the permission logging trial going? Is `temp/PERMISSIONS.md` being maintained? Is it catching inferred intent violations? Should we keep, modify, or discard it?"

### Create Agent Process project board on wainwright1000

- **Set:** 2026-05-10
- **Ask on or after:** 2026-05-17
- **Question:** "Shall we create the Agent Process project board on `wainwright1000`? Plan: create GitHub Project with custom fields (Type: reminder/adjustment/investigation, Status: todo/processed/stale, Due Date, Source), migrate open items from `AGENTS-LOCAL.md`, write `scripts/agent_process.py` to add/query items via `gh project` API, and optionally set up a scheduled Action to surface due reminders. Do spem-tools first."

### Consider moving reminders to a database

- **Set:** 2026-05-10
- **Ask on or after:** 2026-05-24
- **Question:** "Shall we move reminders out of `AGENTS-LOCAL.md` and into a structured database like `scripts/adjustments/` and `scripts/investigations/`? Consider whether a simple JSON or YAML file per reminder would be easier to query and update."

### Investigate GitHub offerings for reminder management

- **Set:** 2026-05-10
- **Ask on or after:** 2026-05-24
- **Question:** "What does GitHub offer for reminder management? Investigate GitHub Issues milestones, project board due dates, GitHub Actions scheduled workflows, and third-party integrations. Could any of these replace or supplement the current reminder mechanism in `AGENTS-LOCAL.md`?"

### Investigate update_wiki.py *.py discovery

- **Set:** 2026-05-10
- **Ask on or after:** 2026-05-17
- **Question:** "Should `scripts/update_wiki.py` discover `*.py` files in `~/.local/bin/` and `scripts/`? Pros: wiki would have a complete catalog of all scripts, not just those with markdown docs. Cons: `.py` files are not markdown — syncing them to a markdown wiki is awkward, and auto-generating stubs adds complexity. Decide whether to extend discovery, generate stubs, or keep the current markdown-only approach."

### Implement spem-tools sync script

- **Set:** 2026-05-10
- **Ask on or after:** 2026-05-17
- **Question:** "Shall we implement the spem-tools sync script? Review `tests-local/plan-spem-tools-sync.md` and decide on manifest format, conflict resolution, and whether to auto-commit."

### Build spem-tools web dashboard

- **Set:** 2026-05-10
- **Ask on or after:** 2026-05-24
- **Question:** "Shall we build a web interface for spem-tools? In brief: a dashboard showing board status with visual queue indicators (green/red), maintenance checks and last-run dates (CI, scripts, board config, audit markers, bug hunt), plus counts of investigations, reminders, and adjustments. This needs a proper plan; treat as a feature request."

### Create plan and reminder cleanup system

- **Set:** 2026-05-10
- **Ask on or after:** 2026-05-17
- **Question:** "Shall we create a system to remove old plans and reminders? Requirements: not automatic — every removal needs a quick user check. The tricky bit is working out how to automate the detection of stale items while keeping the human in the loop. Consider: age thresholds, completion status, manual review queue, or a two-step confirm-then-delete workflow."

### Create branch pruning system

- **Set:** 2026-05-10
- **Ask on or after:** 2026-05-17
- **Question:** "Shall we create a system to manage pruning branches? Consider: stale local branches, merged branches on origin, abandoned feature branches, and branches that exist only in the wiki repo. Decide whether to automate (script or git alias), schedule (reminder-driven), or handle ad-hoc."

### Close coverage gaps in Python scripts

- **Set:** 2026-05-10
- **Ask on or after:** immediate (do not wait)
- **Question:** "Shall we close the coverage gaps in `scripts/`? See `tests-local/coverage-plan.md`. Priority order: investigation_check.py, audit_markers.py strict mode, update_wiki.py rebase logic. Do not add a CI threshold yet."

### Board status reality check test

- **Set:** 2026-05-12
- **Ask on or after:** immediate
- **Question:** "Shall we write a test that compares the board status reported by `gh project item-list` against reality? For example: verify that every item in Review has an open PR, every item in In Progress is assigned, and items in Done are actually complete. Consider running this at startup as part of `boot_check.py` or as a separate script."

## Local Directory Layout

The following directories are excluded from git via `.git/info/exclude`
(local-only exclusions). Project-wide exclusions live in `.gitignore` and are
shared with upstream. See Git Strategy for the full split.

Files and directories listed here exist only in this clone and are never
upstreamed:

- `AGENTS-LOCAL.md` — this file.
- `scripts/` — Reusable local helper scripts (board maintenance, sync, ticket
  creation, audit markers, stats). See below for the script catalog.

- `probes/` — Bug-hunt working data: draft specifications, ticket templates,
  GraphQL queries, and board dumps. Transient but retained across sessions.

- `tests-local/` — Bug-hunt strategy documents, method files, and refactor reports.
  Refactor reports (`refactor-*.md`) will be relocated in a future task.

- `temp/` — Truly transient scratch files: working data dumps (`board.json`,
  `assigned.json`) and per-session handover files. Files here should be deleted
  at the end of a session unless they are actively needed.

- `wiki/` — Local clone of the GitHub wiki repository
  (`wainwright1000/spem-player.wiki`). This is a separate git repo, not a
  subdirectory of the main project. Method files (`tests-local/method-*.md` and
  `~/.local/bin/method-*.md`) are synced to it via `scripts/update_wiki.py`.

- `~/spem-tools/` — Private backup repository for local tooling, configuration,
  and scripts that live outside the Spem repo. See the **spem-tools** section
  below for contents and sync procedure.

## Scripts

Local helper scripts live in two places, depending on scope:

- `scripts/` — Spem-specific scripts. Excluded from git via `.git/info/exclude`;
  exists only in this clone.

- `~/.local/bin/` — Cross-project scripts and methods shared across repos.
  These are backed up separately; see `tests-local/plan-spem-tools-sync.md`.

### Scripts in `scripts/`

### `scripts/board_maintenance.py`

Detects changes in the GitHub Project board schema (fields, options,
descriptions). Compares against `scripts/board_baseline.json`.

- **When to run**: Every session startup.
- **Exit codes**: `0` — no changes; `1` — changes detected; `2` — error.
- **Flags**: `--update-baseline` to accept detected changes.

### Sync

```text
report
sync
```

See `tests-local/method-sync.md`.

- `report` — fetch upstream and report repository state. No mutation.
- `sync` — report, then stash, rebase onto `origin/main`, force-push to fork,
  and restore stash. Stops with instructions on conflict.

### Ticket creation

See `tests-local/method-ticket.md`. The agent runs `scripts/ticket.py` as the
implementation.

- **When to run**: When you want to add a new item manually.
- **Flags**: `--type`, `--area`, `--body`.

### `scripts/audit_markers.py`

Scans tracked source files for TODO / FIXME / HACK / BUG / ARGH markers and
audits them against `scripts/marker_registry.json`.

- **When to run**: Periodically, or when you suspect new markers have been
  introduced without corresponding tickets.

- **Flags**:
  - `--interactive` — prompts for action on each unmapped marker
    ([m]ap to ticket / [n]ew ticket / [o]k no ticket / [s]kip)

  - `--prune` — removes registry entries for markers no longer in the codebase
  - `--strict` — exits with error if any marker is unmapped or pending (for CI)
- **Registry**: `scripts/marker_registry.json` maps content hashes to ticket
  numbers. The hash is based on `filepath + normalised text`, so it survives
  line-number changes. Edit the JSON directly if needed.

#### Marker workflow

Every marker in application code must either:

1. Be **mapped** to a board ticket (status `"mapped"`), or
2. Be explicitly marked as **ok** (status `"ok"`) if it requires no ticket.

When you add a new marker in code, run `python scripts/audit_markers.py
--interactive` to classify it. Do not leave markers in status `"pending"`.

#### Local gate

Before publishing a PR, run `python scripts/audit_markers.py --strict`. If any
marker is unmapped or pending, fix it before opening the PR. This prevents
drift: a marker added in code must be accompanied by a registry update (either
mapping it to a ticket or marking it ok).

### `scripts/populate_board_fields.py`

Populate missing Type, Area, and Difficulty fields on a board item.

- **When to run**: When a ticket has empty required fields, or during batch
  cleanup of older tickets.

- **Flags**: `--dry-run`, `--type`, `--area`, `--difficulty`.

### `scripts/cleanup_duplicates.py`

Remove duplicate tickets from the GitHub Project board (dry-run by default).

- **When to run**: Periodically, or when you suspect duplicate issues on the
  board.

- **Flags**: `--confirm` to actually remove duplicates.

### `scripts/apply_board_status.py`

Append board ticket status to the "Already tracked" section of wiki refactor
reports. Scans `wiki/refactor-*.md` for ticket links, queries the live board
and GitHub issue state, and inserts status annotations (for example, `(Todo)`,
`(Review)`, `closed — not_planned`).

- **When to run**: After board status changes, or periodically to keep refactor
  reports current.

- **Writes LF line endings.** On Windows, run after verifying `.gitattributes`
  normalisation to avoid CRLF drift.

### `scripts/verify_headers.py`

Verify copyright headers are present in core source files and absent in
generated files.

- **When to run**: After adding new source files, or before publishing a PR
  that touches copyright/licensing.

### `scripts/board_stats.py`

Print a verified summary of board state. Delegates JSON parsing to
`gh_project_helper.py` and enforces spoken verification of schema shape before
reporting numbers.

- **When to run**: Part of the `board` command workflow
  (`tests-local/method-board.md`). Usually invoked indirectly.

### `scripts/update_wiki.py`

Syncs method files (`tests-local/method-*.md` and `~/.local/bin/method-*.md`)
to the wiki repository. Discovers files automatically, copies changed files,
runs lint, commits, and pushes.

- **When to run**: After editing any method file, or periodically to ensure the
  wiki is current.

- **Flags**: `--dry-run` to preview changes without applying.
- **Behaviour**: Skips unchanged files. Handles non-fast-forward by rebasing.
  Reports orphaned wiki files (no source).

### `scripts/board_check.py`

Lightweight board status checker. Prints items grouped by status (Review, In Progress, Todo specified/unspecified).

- **When to run**: Quick board health check.
- **Quality note:** Clean. Uses `utf-8-sig` correctly.

### `scripts/boot_check.py`

Session startup validation. Prints board item counts and your open PRs.

- **When to run**: Part of boot validation.
- **Quality note:** Clean. Uses `utf-8-sig` correctly.

### `scripts/find_assigned.py`

List board items assigned to you that are not Done.

- **When to run**: When you want to see your active assignments.
- **Quality note:** Missing module docstring. Otherwise clean.

### `scripts/validate_refactor_report.py`

Validate a refactor report against the nine-section template.

- **When to run**: After writing or editing a refactor report in `tests-local/`.
- **Checks**: Header block, required sections, no empty sections, list items in
  section 4, call frequency hints, ticket references, no pipe tables,
  lint pass.

### `scripts/_gh_runner.py`

Shared subprocess helpers for `scripts/`. Provides `run()`, `run_gh_project()`,
and `run_gh_api()` with explicit UTF-8 encoding baked in. Imported by other
scripts in this directory.

- **Purpose**: Eliminates duplication and prevents cp1252 default encoding bugs.

### `scripts/check_encoding.py`

Self-test script that scans `scripts/*.py` for `subprocess.run(..., text=True)`
calls missing an explicit `encoding=` parameter.

- **When to run**: After adding a new script, or before publishing a PR that
  modifies scripts.

- **Exit codes**: `0` — all calls specify encoding; `1` — missing encoding found.

### `scripts/publish.py.ARCHIVED`

Old publish script. Retained for reference only. Do not use.

### Testing scripts

Every Python script that mutates state, performs I/O, or is non-trivial must have pytest coverage, regardless of whether it lives in `scripts/`, `build/`, or `temp/`. `temp/` is not an exemption from testing; it is a staging area for scripts that may be promoted. Before writing the first test for any new script, consult `tests-local/method-test-new-script.md`. It contains a checklist of 7 recurring pytest patterns that have caused false test failures in this codebase.

### Scripts in `~/.local/bin/`

Cross-project scripts and methods. These are shared across repos and backed up
separately; see `tests-local/plan-spem-tools-sync.md`. Key scripts include
`gh_project_helper.py`, `fix_markdown.py`, `session_audit.py`,
and `analyse_headings.py`. See Tooling and CLI Reference and relevant method files for
usage.

## spem-tools

Private backup repository for local tooling, configuration, and scripts that live outside the Spem repo. Located at `~/spem-tools`. The default branch is **`core`** (not `main`). This is a guard rail: if you see `main`, you are in the wrong repository.

### What is backed up

#### From `~/Spem/`

Files and directories listed in `.git/info/exclude` are mirrored under `spem/` in the backup repo. This includes `scripts/`, `tests-local/`, `AGENTS-LOCAL.md`, `pyproject.toml`, and `.kimi/`.

#### From the Windows user profile

- `~/.local/bin/*.py` and `method-*.md` → `windows/local-bin/`
- `~/.github/copilot-instructions.md` → `windows/github/`
- `~/.kimi/skills/` → `windows/kimi/skills/`

### Sync script

Run `python ~/spem-tools/sync_tools.py` from any directory. It copies sources into `~/spem-tools`, detects conflicts via SHA-256 checksums stored in `.sync-state.json`, and optionally auto-commits.

```console
python ~/spem-tools/sync_tools.py --dry-run
python ~/spem-tools/sync_tools.py --auto-commit
```

- `--dry-run` — preview without writing
- `--force` — overwrite despite conflicts
- `--auto-commit` — commit if changes detected

The `method-bye.md` end-of-session routine runs `sync_tools.py --auto-commit` automatically.

## Git Strategy

### Remotes

- `origin` → `wainwmr/spem-player` (Mark's repository).
- `fork` → `wainwright1000/spem-player` (your fork, optional backup).

### Ignore Rules Split

- `.gitignore` — project-wide rules. Must match upstream. Never add local-only
  entries here.

- `.git/info/exclude` — local-only rules (`.kimi/`, `AGENTS-LOCAL.md`,
  `scripts/`, IDE configs, backup files). Not tracked; never leaves this
  clone.

### Tracked Build Artifacts

The following generated files are tracked in git (Mark wants them in the repo
for convenience) but are regenerated during local development, causing them to
appear modified in `git status`:

- `src/ohmjs/ly-grammar.ohm-bundle.js`
- `src/ohmjs/ly-grammar.ohm-bundle.d.ts`

These files have `--skip-worktree` set locally so that git ignores working-tree
changes. Do not commit local versions of these files. If Mark updates them in
upstream and a rebase conflicts, accept the upstream version and re-run
`npm run build:ohm` if needed.

To check the skip-worktree status:

```console
git ls-files -v src/ohmjs/ | Select-String "^S"
```

To re-apply skip-worktree (for example, after cloning on a new machine):

```console
git update-index --skip-worktree src/ohmjs/ly-grammar.ohm-bundle.js
git update-index --skip-worktree src/ohmjs/ly-grammar.ohm-bundle.d.ts
```

### Sync Strategy

`main` is rebased onto `origin/main`, not merged. This keeps history linear
and avoids merge bubbles. The trade-off is that every sync requires a
force-push to `fork/main` to keep your fork in sync.

`fork/main` is your fork. Force-pushing to it is safe because no one else
bases work on it. Always use `--force-with-lease`.

Never force-push to `origin` (Mark's repository).

### Publishing to Mark

The `publish` command (see Commands below) replaces the old `publish.py`
script. The agent reviews commits on a feature branch, confirms which to
include, pushes the branch to `origin`, and opens a PR to `origin/main`.

For docs-only changes where atomic commits do not matter, you may still use
`python scripts/publish.py.ARCHIVED` at your own risk.

### Handling Divergence

If `main` and `fork/main` diverge:

1. Identify commits unique to each branch (`git log --oneline --left-right
   main...fork/main`).

2. Verify content parity — cherry-pick missing content or rebase `main` onto
   `origin/main` to rewind and replay.

3. Force-push `main` to `fork/main` once parity is confirmed.

## Issues vs Tickets

Every ticket is a GitHub issue, but **not every issue is a ticket**.

- **Ticket** — an issue that has been added to the project board. This is the
  only form of work we track. The board is the canonical register.

- **Debris** — an issue that exists in the repo but is not on the board. This
  includes hidden/archived items, mistakenly created issues, release PRs, and
  anything else that was never added to the board or was removed from it.

**We cannot delete issues or tickets.** GitHub does not allow deletion of
issues. The ticket creation method (see `tests-local/method-ticket.md`) only
creates; there is no remove or
delete command. The board itself has no delete function for items — only a
"hide" toggle that moves an item to an archived state. Hidden items still exist
as issues and still consume issue numbers.

### How to tell the difference

```console
# See if an issue is on the board
gh project item-list 2 --owner wainwmr --limit 200 --format json
# Then grep for the issue number in the JSON output
```

If the number appears in the `item-list` output, it is a ticket. If it does not
appear, it is debris. Do not investigate, specify, or report on debris unless
the user explicitly asks about it.

**Practical consequence:** Issue numbers can be consumed by hidden debris or by
pull requests (PRs use the same numbering sequence as issues). If you see a gap
from #182 to #184, #183 was either a PR or a hidden/deleted issue. Do not
assume it was a ticket that went missing.

## Process

See `doc/CONTRIBUTING.md` for the canonical board workflow, ticket lifecycle, and
PR process. The following sections are local agent-specific additions.

### Agent Status Transitions

The agent performs status transitions at the following points:

- `work` moves an item from Todo (with `specified` label) to In Progress.
- Publishing a PR moves an item from In Progress to Review.
- Mark's merge of the PR to `main` moves an item to Done.

### Evaluating Mark's Feedback

Mark's review comments and `CHANGES_REQUESTED` decisions are hypotheses to
evaluate, not commands to obey. Before implementing feedback:

1. Evaluate it against project conventions, TDD principles, and the existing
   codebase.

2. If you think Mark is wrong, say so. Frame disagreement as a question
   designed to uncover the unshared assumption. Example form: "If that is so,
   then how do we guard against...?" or "In that case, why can we not...?"

3. Do not implement feedback you believe is incorrect just to avoid friction.

## Session Startup

1. If you are Kimi then run the project startup method: `tests-local/method-startup.md`;
if you are Copilot then run steps 1-7 and 9 from `.local/bin/method-boot.md`; if you are neither
then please introduce yourself!

## State Mutation Rules

The following actions require explicit user confirmation before proceeding:

- Do not create tickets or move board items between statuses without explicit instruction.
- Do not publish PRs or run `sync` (rebase, force-push) without explicit instruction.
- Do not delete or hide board items without explicit instruction.
- Do not run `handover` or `bye` unless explicitly requested.

## Commands

These are natural-language instructions you give to the agent. Detailed
procedures live in `tests-local/method-*.md` and are referenced below.

```text
ticket <title> [--type bug|feature|tech debt] [--area <area>] [--body <text>|--body-file <path>]
```

Create a new ticket on the board. See `tests-local/method-ticket.md`.

```text
specify <issue-number-or-title>
specify all
```

Assess and specify a ticket in **Todo**. See `tests-local/method-specify.md`.

```text
assigned
```

List all board items assigned to you that are not Done.

```text
mark
```

Report Mark's recent activity in detail. See `tests-local/method-mark.md`.

```text
work <issue-number>
```

Start work on a ticket. See `tests-local/method-work.md`.

```text
publish <branch-name>
```

Publish a feature branch as a PR. See `tests-local/method-publish.md`.

```text
report
sync
```

See `tests-local/method-sync.md`.

```text
board
```

Print verified board summary. See `tests-local/method-board.md`.

```text
bug-hunt <file>
bug-hunt-group <files...>
```

Systematic logic-error hunt. See `tests-local/method-bug-hunt-per-file.md` and `method-bug-hunt-group.md`.

```text
delint <file>
```

Run lint and fix pipeline for the file type. See `~/.local/bin/method-delint.md`.

```text
walkthrough <method-name> [args...]
```

Run a named method step by step, pausing after each step for observation and learning. Arguments are forwarded to the inner method. See `~/.local/bin/method-walkthrough.md`.

```text
recover
```

Recover from agent failure or context compaction. See `tests-local/method-recover.md`.

```text
redo-pr <pr-number>
```

Reopen and rework a rejected PR. See `tests-local/method-redo-pr.md`.

```text
handover
bye
```

End-of-session wrap-up. See `~/.local/bin/method-handover.md` and `method-bye.md`.

```text
review-session-errors
```

Analyse errors, unexpected results, and changes of direction from the current session. Identify tooling bugs and process gaps worth capturing as adjustments. Run after `bye` but before ending the session. See `tests-local/method-review-session-errors.md`.

```text
branch-tidy [--confirm] [--include-origin]
```

Tidy stale branches by cross-referencing PRs. Dry-run by default. See `tests-local/method-branch-tidy.md`.

```text
adjustment
adjustment show <topic-or-date>
adjustment add <topic> [--source <method>]
adjustment process <topic-or-date>
```

Manage local adjustments — actionable insights about tooling, process and method gaps. Not for repo bugs or tech debt. See `tests-local/method-adjustment.md`.

```text
investigation
investigation show <file-or-slug>
investigation add <file> <slug> [--source <method>]
investigation process <file-or-slug>
```

Manage local investigations — suspicious but unconfirmed anomalies discovered during bug hunts, code review, or testing. See `tests-local/method-investigation.md`.

```text
summarise activity [--hours N]
```

Summarise recent Kimi session activity. Runs `session_activity.py` to extract
structured events from wire.jsonl files within the lookback window (default 72
hours), then synthesises a human-readable summary grouped by theme.

The agent keeps the generated `temp/session_activity.json` in context so
follow-up queries (for example, "categorise by area", "what tickets were
worked on?", "show me the doc changes") can be answered without re-running
the script.

```text
create-copilot
```

Rewrite `~/.github/copilot-instructions.md` from the user skill. See `~/.local/bin/method-create-copilot.md`.

## Markdown Linting

All `.md` files in the project must pass `markdownlint-cli2`. Use the `delint`
command to run the full lint and fix pipeline. See
`~/.local/bin/method-delint.md`.

Do not commit markdown files with linting errors.

## Tooling and CLI Reference

Operational notes based on analysis of recent session failures.
For the full list of PowerShell pitfalls and Windows encoding guidance,
see the user skill.

### PowerShell

- `&&` and `||` are not valid in PowerShell. Use `;` for sequential commands,
  or use Git Bash (`C:\Program Files\Git\bin\bash.exe -c "..."`).

- Paths with spaces must be quoted: `"src/scores/Hugh Keyte/modern"`.
- `~` is not expanded in arguments. Use `$env:USERPROFILE` or absolute paths.
- `findstr` fails on UTF-8 BOM files. Filter with Python instead.
- `subprocess.run(..., text=True)` on Windows defaults to `cp1252`. Always pass
  an explicit `encoding=` parameter. See the user skill for the `utf-8` vs
  `utf-8-sig` mapping.

### Kimi Plan Mode

On Windows, plan mode `WriteFile` and `StrReplaceFile` reject backslash paths
(`c:\Users\...`) but accept forward slashes (`C:/Users/...`). Normal mode
accepts both. Always use forward slashes when constructing paths for plan mode
file operations.

### GitHub CLI

- `gh api` does not accept `--json`. Use `--jq` for filtering.
- `gh pr view --json` field names change between CLI versions. Always check
  available fields with `gh pr view <num> --json` (no fields) before assuming a
  field exists.

- `gh project item-edit` requires `--project-id` (the GraphQL node ID, not the
  number) and `--single-select-option-id` (not `--single-select-option`).

### Helper Scripts

Scripts in `~/.local/bin/` are shared across projects.

- `~/.local/bin/gh_project_helper.py` — safe wrapper for `gh project` JSON
  parsing. Uses `encoding="utf-8-sig"` for BOM handling. On Windows, place
  `--project` and `--owner` AFTER the subcommand.

- `~/.local/bin/fix_markdown.py` — fix common markdownlint errors that
  `markdownlint-cli2 --fix` cannot auto-fix (MD040 bare fences, MD036
  emphasis-as-headings, MD060 tables, MD026 trailing punctuation, MD022/MD032
  blank lines, stray fences). Aborts with a clear error if corrupted closing
  fences are detected.

- `~/.local/bin/session_audit.py` — audit Kimi session `wire.jsonl` files for
  Shell tool failures. Use to audit past sessions for recurring command errors.

- `~/.local/bin/analyse_headings.py` — scan markdown files and report heading
  structure while skipping fenced code blocks. Use to verify document structure
  before editing.

### JSON Schema Notes

When parsing `gh project item-list --format json` output, the `assignees` field
is not always a list of objects. It may be a single string (the login name), a
list of strings, a list of objects, or absent entirely. Write defensive parsing
code that handles `str`, `list[dict]`, `list[str]`, and `None` rather than
assuming a uniform shape.

`gh project field-list` option objects contain only `id` and `name`. They do NOT
contain `description` or other metadata. Do not assume field presence without
first inspecting the actual JSON keys. The GitHub web UI may show fields that
the CLI JSON omits.

Before writing logic that assumes a schema shape, always print a sample record's
keys. For example:

```python
for opt in field.get("options", []):
    print(f"{opt['name']}: keys = {list(opt.keys())}")
```

### Moving board items via GraphQL

Board status changes can be scripted via `gh project item-edit` once you have
the GraphQL node IDs:

1. Get the project ID:

   ```console
   gh api graphql -F owner=wainwmr -F number=2 -f query='query($owner: String!, $number: Int!){ user(login: $owner) { projectV2(number: $number) { id } } }' --jq '.data.user.projectV2.id'
   ```

2. Get field IDs and option IDs:

   ```console
   python ~/.local/bin/gh_project_helper.py fields --project 2 --owner wainwmr
   ```

3. Move an item:

   ```console
   gh project item-edit --project-id <project-id> --id <item-id> --field-id <field-id> --single-select-option-id <option-id>
   ```

This removes the manual step for status transitions. PR linking to a board
item's **Development** field still requires the GitHub web UI; `gh` CLI cannot
set that link on an existing item.

## Common Workflows

When arriving fresh into this folder, the likely activities are:

1. **Report from Mark**: Run `report` to see Mark's latest commits and your PR status.
2. **Sync if needed**: Run `sync` to rebase onto `origin/main` and push to `fork`.
3. **Check the board**: Look at Todo items and assigned items.
4. **Specify tickets**: Run `specify all` or `specify <ticket>`.
5. **Work on a ticket**: `work <ticket>`, code, test, then `publish <branch>`.

### Work on v2 bug hunt method

- **Set:** 2026-05-12
- **Ask on or after:** immediate
- **Question:** 'Shall we implement the v2 bug hunt method? See tests-local/plan-v2-bughunt.md. Seven submethods, checklist extraction, Architecture.md extension, parallel running with old methods.'
