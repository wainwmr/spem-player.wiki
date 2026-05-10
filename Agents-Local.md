# Spem Player — Local Agent Instructions

This file contains project-specific instructions, scripts, and workflows
that are local to this clone. It is not shared with upstream.

Upstream repository: `wainwmr/spem-player` (Mark Wainwright).
Local fork: `wainwright1000/spem-player`.

## Recent Changes

- **2026-05-09:** Implemented Learning Capture System (Phases 1–4). Created
  `scripts/LEARNINGS.md`, `scripts/learnings/` directory, `scripts/learning_check.py`,
  and `tests-local/method-learning.md`. Added learning capture steps to 6 method
  files. Migrated content from `temp/LEARNINGS.md` and `tests-local/RECOVERY.md`;
  both deleted.
- **2026-05-09:** Simplified session startup chain. `AGENTS.md` and
  `AGENTS-LOCAL.md` Session Startup sections now delegate to a single canonical
  `tests-local/method-startup.md`.
- **2026-05-09:** Updated `~/.kimi/skills/user/SKILL.md` with wire.jsonl
  recovery patterns and session audit guidance.
- **2026-05-09:** Fixed wiki line ending cycle. Added `wiki/.gitattributes`
  (`*.md text eol=lf`), patched `scripts/update_wiki.py` to write LF
  explicitly, added `*.md text eol=lf` to main repo `.gitattributes`.
- **2026-05-09:** Completed encoding audit of `scripts/` and `temp/`.
  Added `scripts/_gh_runner.py` and `scripts/check_encoding.py`.
- **2026-05-09:** Completed pytest test suite for `scripts/` and `build/`.
  167 tests covering 14 Python scripts and 2 shell scripts (Phases 0–6).
  See `doc/SCRIPT_TESTING.md`.

## Reminders

### Revisit script testing learnings

- **Set:** 2026-05-09
- **Ask on or after:** 2026-05-23
- **Question:** "Have we revisited `scripts/TEST_RESULTS_9MAY.md` (backup copy in `tests-local/`)? Check whether any new scripts were added without tests, whether the patterns still hold, and whether any test is flaky or slow enough to deserve a `skip` or `slow` mark."

### Post-test-reconstruction tasks

- **Set:** 2026-05-09
- **Ask on or after:** immediate (do not wait)
- **Tasks:**
  1. Make exclude changes to `.git/info/exclude` (root `pyproject.toml`, `doc/SCRIPT_TESTING.md`).
  2. Move `doc/SCRIPT_TESTING.md` to `scripts/TEST_RESULTS_9MAY.md` and update references.
  3. Ensure only `doc/TESTING.md` remains as the tracked testing documentation.
  4. Create a ticket for the PR containing this minor revision to testing docs.
  5. Commit and publish.
  6. Run bug hunt against `music-classes.ts`.
  7. Discuss how to handle LEARNINGS from bug hunts and script testing.

### Investigate ticket creation minimal info gap

- **Set:** 2026-05-09
- **Ask on or after:** immediate
- **Question:** "Ticket #229 was created without Area being set (populate_board_fields.py had to run separately). Investigate why scripts/ticket.py did not set minimal fields (Type, Area, Difficulty) automatically. Is this a script bug, a method gap, or expected behaviour? Fix if needed."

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

### Phase 2 of the Great Board Migration

- **Set:** 2026-05-04
- **Ask on or after:** 2026-05-11
- **Question:** "Has Mark begun Phase 2 (PRs to main, auto-close prevention, further schema changes)? If so, update methods and scripts referencing `upstream/dev`. Run `python scripts/board_maintenance.py` every session during the transition."

**Context:** Phase 1 (schema restructure) is complete. Phase 2 removes the `dev` gate. Continue targeting `upstream/dev` until then.

### Test safe_shell.py and gh_project_helper.py

- **Set:** 2026-05-05
- **Ask on or after:** 2026-05-08
- **Question:** "Have we tested `~/.local/bin/safe_shell.py` and `~/.local/bin/gh_project_helper.py`? Verify that safe_shell runs a simple command and returns valid JSON, and that gh_project_helper accepts arguments after the subcommand on Windows. If either fails, fix the script and update documentation."

### Improve recover and session audit

- **Set:** 2026-05-09
- **Ask on or after:** immediate (do not wait)
- **Question:** "How can we improve the `recover` command and `session_audit.py` to make better use of the wire.jsonl gold mine? Consider: (1) extending session_audit to extract WriteFile content for file recovery, not just Shell failures; (2) adding a search mode to find specific topics across all past sessions; (3) improving the recover method to replay recent WriteFile calls automatically after compaction; (4) adding a wire.jsonl query tool to ~/.local/bin/.""

### Design session-key compaction detection

- **Set:** 2026-05-09
- **Ask on or after:** immediate (do not wait)
- **Question:** "Have we designed and implemented the session-key compaction detection system?"
- **Specification:**
  - At boot, generate an 8-character alphanumeric session key (human-friendly).
  - Write the key to `temp/session_key.txt` AND output it in a ContentPart so it is recorded in wire.jsonl.
  - Methods that perform lengthy tasks must invoke a key-check at defined checkpoints.
  - The user monitors compaction and can manually ask "check session key" at any time.
  - The agent outputs the key periodically during long tasks; absence or a wrong key is an alert.
  - Check procedure: read `temp/session_key.txt`, compare with what the agent recalls. If mismatch or no memory of the key, alert both parties and suggest running `recover`.
  - If the key file is missing, fall back to parsing the current session's wire.jsonl to find the most recent key output.
  - This is a dual-detection system: agent-initiated (via method checkpoints) plus user-initiated (manual spot checks).

### Test session_audit.py

- **Set:** 2026-05-05
- **Ask on or after:** 2026-05-08
- **Question:** "Have we tested `~/.local/bin/session_audit.py`? Run it and verify it finds sessions within the default lookback window, extracts Shell failures, and writes valid JSON to `temp/session_failures.json`. If it fails or produces no output, fix the script."

### Categorise learnings by simplicity for auto-fixing

- **Set:** 2026-05-10
- **Ask on or after:** 2026-05-17
- **Question:** "Shall we categorise learnings by simplicity to allow auto-fixing with notification? Consider a triage system: trivial learnings (typo fixes, stale reference updates) could be auto-applied with a notification; non-trivial learnings (method changes, new scripts) always require explicit user agreement."

### Trial: permission logging

- **Set:** 2026-05-10
- **Ask on or after:** 2026-05-11
- **Question:** "How is the permission logging trial going? Is `temp/PERMISSIONS.md` being maintained? Is it catching inferred intent violations? Should we keep, modify, or discard it?"

## Local Directory Layout

The following directories are excluded from git via `.git/info/exclude`.
They exist only in this clone and are never upstreamed.

- `scripts/` — Reusable local helper scripts (board maintenance, sync, ticket
  creation, audit markers, stats). See below for the script catalog.
- `probes/` — Bug-hunt working data: draft specifications, ticket templates,
  GraphQL queries, and board dumps. Transient but retained across sessions.
- `tests-local/` — Bug-hunt strategy documents, method files, and refactor reports.
  Refactor reports (`refactor-*.md`) will be relocated in a future task.
- `temp/` — Truly transient scratch files: working data dumps (`board.json`,
  `assigned.json`) and per-session handover files. Files here should be deleted
  at the end of a session unless they are actively needed.
- `.kimi/` — Agent session data and local skills.

## Scripts

Local helper scripts live in `scripts/`. The directory is excluded from git
via `.git/info/exclude` and exists only in this clone.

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
- `sync` — report, then stash, rebase onto `upstream/dev`, force-push to origin,
  and restore stash. Stops with instructions on conflict.

### `scripts/ticket.py`

Creates a new ticket on the GitHub Project board.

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
runs `markdownlint-cli2`, commits, and pushes.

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

List board items assigned to you that are not Done or Ready for Main.

- **When to run**: When you want to see your active assignments.
- **Quality note:** Missing module docstring. Otherwise clean.

### `scripts/validate_refactor_report.py`

Validate a refactor report against the nine-section template.

- **When to run**: After writing or editing a refactor report in `tests-local/`.
- **Checks**: Header block, required sections, no empty sections, list items in
  section 4, call frequency hints, ticket references, no pipe tables,
  markdownlint pass.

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

Before writing the first test for a new script, consult `tests-local/method-test-new-script.md`. It contains a checklist of 7 recurring pytest patterns that have caused false test failures in this codebase.

## Git Strategy

### Remotes

- `upstream` → `wainwmr/spem-player` (Mark's repository).
- `origin` → `wainwright1000/spem-player` (your fork).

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

`main` is rebased onto `upstream/dev`, not merged. This keeps history linear
and avoids merge bubbles. The trade-off is that every sync requires a
force-push to `origin/main`.

`origin/main` is your fork. Force-pushing to it is safe because no one else
bases work on it. Always use `--force-with-lease`.

Never force-push to `upstream`.

### Publishing to Mark

The `publish` command (see Commands below) replaces the old `publish.py`
script. The agent reviews commits on a feature branch, confirms which to
include, pushes the branch, and opens a PR to `upstream/dev`.

For docs-only changes where atomic commits do not matter, you may still use
`python scripts/publish.py.ARCHIVED` at your own risk.

### Handling Divergence

If `main` and `origin/main` diverge:

1. Identify commits unique to each branch (`git log --oneline --left-right
   main...origin/main`).
2. Verify content parity — cherry-pick missing content or rebase `main` onto
   `upstream/dev` to rewind and replay.
3. Force-push `main` to `origin/main` once parity is confirmed.

## Issues vs Tickets

Every ticket is a GitHub issue, but **not every issue is a ticket**.

- **Ticket** — an issue that has been added to the project board. This is the
  only form of work we track. The board is the canonical register.
- **Debris** — an issue that exists in the repo but is not on the board. This
  includes hidden/archived items, mistakenly created issues, release PRs, and
  anything else that was never added to the board or was removed from it.

**We cannot delete issues or tickets.** GitHub does not allow deletion of
issues. The `scripts/ticket.py` script only creates; there is no remove or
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

Active work on bugs, features, and technical debt is managed via the
**Spem Player** GitHub Project board (`https://github.com/users/wainwmr/projects/2`).
The board is the canonical register.

### Mark's Kanban Workflow

The board uses five statuses with a label-based specification gate:

- **Todo**: New item. Items stay here after specification. The `specified`
  label indicates readiness to work. Exit when a developer claims it.
- **In Progress**: Coding started, branch created. Exit when code is complete,
  tests pass, and the PR is opened.
- **Review**: PR opened to `upstream/dev`, awaiting Mark's review. This is the
  developer's out-tray.
- **Ready for Main**: Merged to `dev`, awaiting the `dev` to `main` bulk merge.
- **Done**: On `main`, running in production.

Our PRs target `upstream/dev`. Mark merges `dev` to `main` when ready.

Status transitions are performed by the agent at the following points:

- `work` moves an item from Todo (with `specified` label) to In Progress.
- Publishing a PR moves an item from In Progress to Review.
- Mark's merge of the PR to `dev` moves an item to Ready for Main.
- Mark's merge of `dev` to `main` moves an item from Ready for Main to Done.

### Evaluating Mark's Feedback

Mark's review comments and `CHANGES_REQUESTED` decisions are hypotheses to
evaluate, not commands to obey. Before implementing feedback:

1. Evaluate it against project conventions, TDD principles, and the existing
   codebase.
2. If you think Mark is wrong, say so. Frame disagreement as a question
   designed to uncover the unshared assumption. Example form: "If that is so,
   then how do we guard against...?" or "In that case, why can we not...?"
3. Do not implement feedback you believe is incorrect just to avoid friction.

### Session Startup

1. Run the project startup method: `tests-local/method-startup.md`.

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
learning
learning show <topic-or-date>
learning add <topic> [--source <method>]
learning process <topic-or-date>
```

Manage local learnings — actionable insights about tooling, process, method gaps, and Kimi session patterns. Not for repo bugs or tech debt. See `tests-local/method-learning.md`.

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

## Markdown Linting

All `.md` files in the project must pass `markdownlint-cli2`. This includes
`AGENTS.md`, `AGENTS-LOCAL.md`, wiki files, refactor reports, and probe specs.

Workflow when lint errors are found:

1. Run `markdownlint-cli2 --fix "**/*.md"` to auto-fix spacing, blank lines,
   trailing spaces, and other mechanical issues.
2. Run `python ~/.local/bin/fix_markdown.py <file>` for rules that cli2
   cannot auto-fix. The script performs a pre-flight check for corrupted
   closing fences (e.g. ` ```text `) and aborts if any are found; fix these
   manually first. It then auto-fixes: bare code blocks (MD040, smart tagging
   as `text` or `markdown`), emphasis-as-headings (MD036), tables (MD060),
   trailing punctuation in headings (MD026), stray empty fences, and missing
   blank lines around headings and lists (MD022/MD032).
3. For MD041 (missing top-level heading) and MD024 (duplicate headings),
   the agent must decide the correct fix based on document context.
4. Re-run `markdownlint-cli2 "**/*.md"` to verify zero errors.

Do not commit markdown files with linting errors.

## Tooling Pitfalls

Based on analysis of recent session failures.

### PowerShell

- `&&` and `||` are not valid in PowerShell. Use `;` for sequential commands, or use Git Bash (`C:\Program Files\Git\bin\bash.exe -c "..."`).
- Paths with spaces must be quoted: `"src/scores/Hugh Keyte/modern"`.
- `~` is not expanded in arguments. Use `$env:USERPROFILE` or absolute paths.
- `findstr` fails on UTF-8 BOM files. Filter with Python instead.
- `subprocess.run(..., text=True)` on Windows defaults to `cp1252`. Always pass
  an explicit `encoding=` parameter. See user skill Windows Encoding section for
  the `utf-8` vs `utf-8-sig` mapping.

### GitHub CLI

- `gh api` does not accept `--json`. Use `--jq` for filtering.
- `gh pr view --json` field names change between CLI versions. Always check available fields with `gh pr view <num> --json` (no fields) before assuming a field exists.
- `gh project item-edit` requires `--project-id` (the GraphQL node ID, not the number) and `--single-select-option-id` (not `--single-select-option`).

### Helper Scripts

Scripts in `~/.local/bin/` are shared across projects.

- `~/.local/bin/safe_shell.py` — run commands via Python subprocess and get
  structured JSON output. Use for anything involving pipes, quotes, or
  conditional execution. Defaults to `encoding="utf-8"`.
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

## Common Workflows

When arriving fresh into this folder, the likely activities are:

1. **Report from Mark**: Run `report` to see Mark's latest commits and your PR status.
2. **Sync if needed**: Run `sync` to rebase onto `upstream/dev` and push.
3. **Check the board**: Look at Todo items and assigned items.
4. **Specify tickets**: Run `specify all` or `specify <ticket>`.
5. **Work on a ticket**: `work <ticket>`, code, test, then `publish <branch>`.

## Mark's Notifications

**Reminder:** Tell Mark to enable GitHub notifications for the project board.

- Settings → Notifications → Projects → Auto-watch projects.
- Ensure he is watching the repository for PRs.
- Alternatively, every PR description should include `Fixes #NNN` so GitHub
  sends standard issue notifications.

## Investigation Reminders

Investigation items for specific files are stored in the file's refactor report
(`wiki/refactor-<File>.md`). This section is reserved for cross-session process
reminders only.

- **Revisit refactor report staleness mechanism.** After using the commit-hash header for a few files, review whether it is sufficient or whether an automated staleness check is needed.
- **Update header blocks when editing.** Any file in `tests-local/` with a header
  block (`Generated`, `Commit`, `Target file hash`) must have its header refreshed
  if the report content changes or the underlying source file is modified.
  Regenerate `Generated` date, `Commit` hash, and `Target file hash` using the
  current git state.

## GitHub CLI JSON Schema

When parsing `gh project item-list --format json` output, the `assignees` field is not always a list of objects. It may be a single string (the login name), a list of strings, a list of objects, or absent entirely. Write defensive parsing code that handles `str`, `list[dict]`, `list[str]`, and `None` rather than assuming a uniform shape.

`gh project field-list` option objects contain only `id` and `name`. They do NOT contain `description` or other metadata. Do not assume field presence without first inspecting the actual JSON keys. The GitHub web UI may show fields that the CLI JSON omits.

Before writing logic that assumes a schema shape, always print a sample record's keys. For example:

```python
for opt in field.get("options", []):
    print(f"{opt['name']}: keys = {list(opt.keys())}")
```

See also the helper script at `~/.local/bin/gh_project_helper.py` for a safe parsing pattern.

### Moving board items via GraphQL

Board status changes can be scripted via `gh project item-edit` once you have the GraphQL node IDs:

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

This removes the manual step for status transitions. PR linking to a board item's **Development** field still requires the GitHub web UI; `gh` CLI cannot set that link on an existing item.

## Handover

When the `handover` command is used, the agent writes a handover document to `temp/HANDOVER.md`. In addition to the standard content, the agent must also perform the following project-specific tasks:

- Report the current board state: count of open bugs, items in Todo, items in In Progress, and items assigned to you. List any items that changed status during the session.

### Authoritative wiki plan

- **Set:** 2026-05-08
- **Ask on or after:** 2026-05-10
- **Question:** "Shall we work on the authoritative wiki plan (see `tests-local/plan-authoritative-wiki.md`)? Review the list of information types, decide which source is canonical for each, and implement any agreed moves."

## Active Exercises

### Bug Hunting (2026-05)

A systematic logic-error hunt across the TypeScript source files is complete.
The per-file method lives at `tests-local/method-bug-hunt-per-file.md`. The group
method lives at `tests-local/method-bug-hunt-group.md`.
Coverage and priority assessment were planned but the file `tests-local/coverage-bug-hunt.md`
was never created. Working data files
(findings, probe results) and temporary probe tests live in `tests-local/` and
`probes/` respectively. Both directories are excluded from git via
`.git/info/exclude`.

#### Ticket numbering hygiene

Local bug-hunt notes must never use `#NNN` syntax for findings that are not
confirmed board tickets. GitHub issue numbers are global and non-reusable;
inventing a local `#175` collides with the real issue #175.

Use these prefixes instead:

- `REFACTOR-<name>` for code-quality items with no user impact
- `INVESTIGATION-<name>` for anomalies needing future research
- `BUG-<name>` for confirmed bugs before they are ticketed

Only assign a `#NNN` number after `scripts/ticket.py` (or manual `gh issue create`) has created the issue and returned a live URL.

Update working notes in `tests-local/` immediately when a local reference is
promoted to a real ticket or is reclassified as a refactor item.
