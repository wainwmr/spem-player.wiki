# Spem Player — Local Agent Instructions

This file contains project-specific instructions, scripts, and workflows
that are local to this clone. It is not shared with upstream.

Upstream repository: `wainwmr/spem-player` (Mark Wainwright).
Local fork: `wainwright1000/spem-player`.

## Reminders

### Phase 2 of the Great Board Migration

- **Set:** 2026-05-04
- **Ask on or after:** 2026-05-11
- **Question:** "Has Mark begun Phase 2 (PRs to main, auto-close prevention, further schema changes)? If so, update methods and scripts referencing `upstream/dev`. Run `python scripts/board_maintenance.py` every session during the transition."

**Context:** Phase 1 (schema restructure) is complete. Phase 2 removes the `dev` gate. Continue targeting `upstream/dev` until then.

### Investigate PR feedback system and email integration

- **Set:** 2026-05-05
- **Ask on or after:** 2026-05-12
- **Question:** "Have we investigated how the PR feedback system works (review comments, CHANGES_REQUESTED, inline review threads) and whether we can script responses to Mark's feedback? Also, have we looked into email integration for board notifications or PR updates?"

**Context:** Mark leaves review feedback via GitHub PR reviews (comments, CHANGES_REQUESTED, inline threads). Currently the agent checks these manually via `gh pr view`. A scripted feedback monitor or email notification system could improve response time and reduce drift between PR state and board state.

### Delete fix/177-setbar-boundary branch

- **Set:** 2026-05-04
- **Ask on or after:** 2026-05-07
- **Question:** "Has PR #206 been merged? If so, delete the branch: `git push origin --delete fix/177-setbar-boundary`"

<!-- Agents: check the current date against the reminder date.
     If today >= reminder date, ask the user the question below. -->

### Delete docs/playwright-and-markdown-fixes branch

- **Set:** 2026-05-04
- **Completed:** 2026-05-04
- **Action:** Branch deleted after PR #201 merge confirmed.

### Delete docs/playwright-e2e-setup branch

- **Set:** 2026-05-04
- **Ask on or after:** 2026-05-07
- **Question:** "Delete the closed PR branch: `git push origin --delete docs/playwright-e2e-setup`"

### Revisit specify command refactor report integration

- **Set:** 2026-05-03
- **Ask on or after:** 2026-05-10
- **Question:** "Have we decided how to handle refactor reports (local vs shared with Mark)? If so, update the `specify` command in `AGENTS-LOCAL.md` to include reading the refactor report as part of step 2."

### Delete fix/182-184-musiccontrols-input branch

- **Set:** 2026-05-04
- **Ask on or after:** 2026-05-07
- **Question:** "Has PR #208 been merged? If so, delete the branch: `git push origin --delete fix/182-184-musiccontrols-input`"

### Delete fix/191-192-build-scripts branch

- **Set:** 2026-05-04
- **Ask on or after:** 2026-05-07
- **Question:** "Has PR #209 been merged? If so, delete the branch: `git push origin --delete fix/191-192-build-scripts`"

### Delete fix/179-musiccontrols-duplicate-loop branch

- **Set:** 2026-05-04
- **Ask on or after:** 2026-05-07
- **Question:** "Has PR #210 been merged? If so, delete the branch: `git push origin --delete fix/179-musiccontrols-duplicate-loop`"

### Delete fix/180-musiccontrols-spinner-rejection branch

- **Set:** 2026-05-04
- **Ask on or after:** 2026-05-07
- **Question:** "Has PR #211 been merged? If so, delete the branch: `git push origin --delete fix/180-musiccontrols-spinner-rejection`"

### Delete fix/195-canvaswatcher-timer-leak branch

- **Set:** 2026-05-04
- **Ask on or after:** 2026-05-07
- **Question:** "Has PR #212 been merged? If so, delete the branch: `git push origin --delete fix/195-canvaswatcher-timer-leak`"

### Delete cleanup/194-dead-assets branch

- **Set:** 2026-05-04
- **Ask on or after:** 2026-05-07
- **Question:** "Has PR #213 been merged? If so, delete the branch: `git push origin --delete cleanup/194-dead-assets`"

### Delete fix/207-nunquam-typo branch

- **Set:** 2026-05-04
- **Ask on or after:** 2026-05-07
- **Question:** "Has PR #214 been merged? If so, delete the branch: `git push origin --delete fix/207-nunquam-typo`"

### Test the recover command

- **Set:** 2026-05-05
- **Ask on or after:** 2026-05-08
- **Question:** "Have we tested the `recover` command? Run it against the current or a recent session to verify it detects compaction points, scans post-compaction activity, and reports issues correctly. If it fails or produces nonsense, fix `tests-local/method-recover.md` and the logic before relying on it."

### Test safe_shell.py and gh_project_helper.py

- **Set:** 2026-05-05
- **Ask on or after:** 2026-05-08
- **Question:** "Have we tested `~/.local/bin/safe_shell.py` and `~/.local/bin/gh_project_helper.py`? Verify that safe_shell runs a simple command and returns valid JSON, and that gh_project_helper accepts arguments after the subcommand on Windows. If either fails, fix the script and update documentation."

### Test parse_sessions.py

- **Set:** 2026-05-05
- **Ask on or after:** 2026-05-08
- **Question:** "Have we tested `~/.local/bin/parse_sessions.py`? Run it and verify it finds the most recent sessions, extracts Shell failures, and writes valid JSON to `temp/session_failures.json`. If it fails or produces no output, fix the script."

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

### `scripts/sync_upstream.py`

Fetches Mark's `upstream/dev`, reports his recent commits and your open PRs,
rebases the current branch onto `upstream/dev`, and pushes to origin.

- **When to run**: Whenever you want to pull Mark's latest changes.
- **Flags**: `--base` (default `upstream/dev`), `--push`.
- **Behaviour**: Stashes uncommitted changes before rebase and restores them
  after. If rebase hits conflicts, reports them and leaves the stash in place
  for manual resolution.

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

### `scripts/update_wiki.py`

Syncs method files (`tests-local/method-*.md` and `~/.local/bin/method-*.md`)
to the wiki repository. Discovers files automatically, copies changed files,
runs `markdownlint-cli2`, commits, and pushes.

- **When to run**: After editing any method file, or periodically to ensure the
  wiki is current.
- **Flags**: `--dry-run` to preview changes without applying.
- **Behaviour**: Skips unchanged files. Handles non-fast-forward by rebasing.
  Reports orphaned wiki files (no source).

### `scripts/publish.py.ARCHIVED`

Old publish script. Retained for reference only. Do not use.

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
```text

To re-apply skip-worktree (for example, after cloning on a new machine):

```console
git update-index --skip-worktree src/ohmjs/ly-grammar.ohm-bundle.js
git update-index --skip-worktree src/ohmjs/ly-grammar.ohm-bundle.d.ts
```text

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
```text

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
- **Ready for Dev**: PR opened to `upstream/dev`, awaiting Mark's review and
  merge. This is the developer's out-tray.
- **Ready for Main**: Merged to `dev`, awaiting the `dev` to `main` bulk merge.
- **Done**: On `main`, running in production.

Our PRs target `upstream/dev`. Mark merges `dev` to `main` when ready.

Status transitions are performed by the agent at the following points:

- `work` moves an item from Todo (with `specified` label) to In Progress.
- Publishing a PR moves an item from In Progress to Ready for Dev.
- Mark's merge of the PR to `dev` moves an item to Ready for Main.
- Mark's merge of `dev` to `main` moves an item from Ready for Main to Done.

### Session Startup

1. Run the project startup method: `tests-local/method-startup.md`.
2. Run the board intelligence method: `tests-local/method-board.md`.
3. Do not auto-assess, auto-specify, or auto-work on tickets without
   explicit user instruction.

## Commands

These are natural-language instructions you give to the agent. Detailed
procedures live in `tests-local/method-*.md` and are referenced below.

```text
ticket <title> [--type bug|feature|tech debt] [--area <area>] [--body <text>|--body-file <path>]
```text

Create a new ticket on the board. See `tests-local/method-ticket.md`.

```text
specify <issue-number-or-title>
specify all
```text

Assess and specify a ticket in **Todo**. See `tests-local/method-specify.md`.

```text
assigned
```text

List all board items assigned to you that are not Done.

```text
mark
```text

Reports Mark's recent activity. For full intelligence, use `tests-local/method-board.md`. Quick check:

1. `git fetch upstream`
2. `git log upstream/dev --since="24 hours ago" --oneline`
3. Report time elapsed since the latest `upstream/dev` commit
4. Check Mark's recent issues and PRs (`gh issue list --author wainwmr --repo wainwmr/spem-player --state all --limit 5`)

```text
work <issue-number>
```text

Start work on a ticket. See `tests-local/method-work.md`.

```text
publish <branch-name>
```text

Publish a feature branch as a PR. See `tests-local/method-publish.md`.

## Markdown Linting

All `.md` files in the project must pass `markdownlint-cli2`. This includes
`AGENTS.md`, `AGENTS-LOCAL.md`, wiki files, refactor reports, and probe specs.

Workflow when lint errors are found:

1. Run `markdownlint-cli2 --fix "**/*.md"` to auto-fix spacing, blank lines,
   trailing spaces, and other mechanical issues.
2. Run `python ~/.local/bin/fix_markdown.py <file>` for rules that cli2
   cannot auto-fix (bare code blocks, emphasis-as-headings, tables, trailing
   punctuation in headings).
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

### GitHub CLI

- `gh api` does not accept `--json`. Use `--jq` for filtering.
- `gh pr view --json` field names change between CLI versions. Always check available fields with `gh pr view <num> --json` (no fields) before assuming a field exists.
- `gh project item-edit` requires `--project-id` (the GraphQL node ID, not the number) and `--single-select-option-id` (not `--single-select-option`).

### Helper Scripts

- `~/.local/bin/safe_shell.py` — run commands via Python subprocess and get JSON output. Use for anything involving pipes, quotes, or conditional execution.
- `~/.local/bin/gh_project_helper.py` — safe wrapper for `gh project` JSON parsing. On Windows, place `--project` and `--owner` AFTER the subcommand.

## Common Workflows

When arriving fresh into this folder, the likely activities are:

1. **Sync from Mark**: Run `python scripts/sync_upstream.py`.
2. **Check the board**: Look at Todo items and assigned items.
3. **Specify tickets**: Run `specify all` or `specify <ticket>`.
4. **Work on a ticket**: `work <ticket>`, code, test, then `publish <branch>`.
5. **Backup to origin**: Run `python scripts/sync_upstream.py --push` to rebase
   onto `upstream/dev` and force-push to `origin/main`.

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
```text

See also the helper script at `~/.local/bin/gh_project_helper.py` for a safe parsing pattern.

## Handover

When the `handover` command is used, the agent writes a handover document to `temp/HANDOVER.md`. In addition to the standard content, the agent must also perform the following project-specific tasks:

- Report the current board state: count of open bugs, items in Todo, items in In Progress, and items assigned to you. List any items that changed status during the session.

## Active Exercises

### Bug Hunting (2026-05)

A systematic logic-error hunt across the TypeScript source files is complete.
The per-file method lives at `tests-local/method-bug-hunt-per-file.md`. The group
method lives at `tests-local/method-bug-hunt-group.md`. Coverage and priority
assessment live at `tests-local/coverage-bug-hunt.md`. Working data files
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
