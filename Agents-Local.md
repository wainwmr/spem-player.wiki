# Spem Player — Local Agent Instructions

This file contains project-specific instructions, scripts, and workflows
that are local to this clone. It is not shared with upstream.

Upstream repository: `wainwmr/spem-player` (Mark Wainwright).
Local fork: `wainwright1000/spem-player`.

## Project Documentation

- See `doc/BUILD.md` for build commands, development setup, and prerequisites.
- See `doc/TESTING.md` for test framework configuration and commands.
- See `doc/CONTRIBUTING.md` for board workflow, ticket lifecycle, PR process, and code style.
- See `doc/CI.md` for CI pipeline, workflows, and branch protection rules.
- See `tests-local/ARCH.md` for the local tooling architecture: workflow methods
  (Ticket, Specify, Work, Publish, Redo PR, Vera gate), bug hunt system, GitHub
  CLI subsystem, locking mechanism, compaction control, and session log tooling.
  This is the canonical cross-cutting reference for how the local tooling works.

## Workbench

Local work (Spem and Local items) is tracked on the
**Workbench** GitHub Project:
`https://github.com/users/wainwright1000/projects/3`.

Use `python scripts/workbench.py` to query and manage items.

Each item carries a **Type** (`Spem` for repo/code artifacts — parked PRs,
post-merge docs, code investigations; `Local` for tooling, process, ideas) and
exactly one **readiness label**: `buildable` (has a plan, dispatchable),
`blocked` (waiting on a dependency: a native `blockedBy` issue (set or clear it with `op.py block`/`unblock`, #1217), or a non-issue
block such as a throttle or an external real-world dependency, recorded in a body
note), or `undecided` (needs a decision first). A `doc`/`pr` subtype filed with no
readiness flag defaults to `blocked`: both wait on their dependency (ticket
merge / queue drain) by nature (#1046).

To **deprioritise** an item, give it the `not-yet` flag (Andrew, 2026-07-14). It is a
**flag, not a readiness value**, so it sits beside `listed` rather than inside the
three-way enum, and the readiness underneath survives: an item stays `buildable` (or
`undecided`) while it is set, so lifting the flag restores it with nothing to re-derive.
Do not reach for `blocked` or `undecided` instead. `blocked` means a **dependency**, so
an agent reading it goes hunting for a blocker that does not exist; `undecided` means
**awaiting Andrew's decision**, which is backwards, because he has *made* one and it is
"not now". Unlike `listed`, which only orders SAURON's picks, `not-yet` **gates** them,
and it gates both computed sets: out of Dispatchable (so nothing is built) and out of
`undecided` (so nothing is raised with him). Because it hides an item from both, the
`list` render carries a single **count row** for it, which is what stops the pile
becoming a graveyard.

The computed **Dispatchable** set (`op.py perseus dispatchable`) is open +
`buildable` + not `blocked`/`undecided`/`not-yet` + no live job. Full model:
`tests-local/spec-workbench-readiness.md`.

```text
workbench list [--type Spem|Local] [--state OPEN|CLOSED] [--all]
workbench add <title> --type Spem|Local [--subtype investigate|doc|pr] [--buildable | --undecided | --blocked | --blocked-by REF] [--body BODY] [--ticket TICKET]
workbench close <issue-number>
workbench reopen <issue-number>
workbench show <issue-number>
```

## Local Directory Layout

The following directories are excluded from git via `.git/info/exclude`
(local-only exclusions). Project-wide exclusions live in `.gitignore` and are
shared with upstream. See Git Strategy for the full split.

Files and directories listed here exist only in this clone and are never
upstreamed. They are automatically backed up to `~/Spem/spem-tools` — a separate
git repository on branch `core` — by `sync_tools.py`, which reads
`.git/info/exclude` to determine what to mirror. Because `spem-tools` is
version-controlled, accidental edits or deletions to local files can be
recovered from the backup.

**The exclude file is double-duty — edit it with care.** Its entries are both
git-ignore patterns AND the sync_tools backup manifest, and the **trailing
slash is load-bearing** for the manifest half (it marks directory recursion;
`sync_tools.py` keys on `pattern.endswith("/")`). Removing a trailing slash to
tweak git behaviour silently turns that directory's backup off — one such edit
pruned 162 files from spem-tools before being caught (2026-06-10). Change
formatting only with a `sync_tools.py --dry-run` check after.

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
  Most wiki pages have sources in `tests-local/` (or `~/.local/bin/`) and are
  overwritten on the next sync — edit the source, not `wiki/`. Exceptions
  (refactor reports, `Home.md`, `_Sidebar.md`, `_Footer.md`) are wiki-native
  and edited directly.

- `~/Spem/spem-tools/` — Private backup repository for local tooling, configuration,
  and scripts that live outside the Spem repo. See the **spem-tools** section
  below for contents and sync procedure.

## Scripts

Local helper scripts live in two places, depending on scope:

- `scripts/` — Spem-specific scripts. Excluded from git via `.git/info/exclude`;
  exists only in this clone.

- `~/.local/bin/` — Cross-project scripts and methods shared across repos.
  These are backed up separately; see `tests-local/plan-spem-tools-sync.md`.

### Naming: a script must not collide with its method's command

A script that backs a method is named for its function and must never equal
the method's command name (modulo `_` versus `-`). When a name would otherwise
collide, append `_helper` — for example `sweep_parked_helper.py` backs the
`sweep-parked` method and `ticket_helper.py` backs `ticket`. Helpers already
named for their function need no suffix (`board_stats.py` backs `ticket-status`,
`park_planner.py` backs `publish-queue`); the rule fixes collisions, it does
not rename compliant scripts.

### Scripts in `scripts/`

### `scripts/workbench.py`

CLI for the Workbench GitHub Project. Creates, lists, shows, closes and
audits local items. See `tests-local/method-item.md` and § Workbench above.

- **When to run**: When filing, querying or closing a Workbench item.
- **Quality note:** Clean. Uses explicit `utf-8` encoding and Perseus for
  cached project reads.

### `scripts/board_maintenance.py`

Detects changes in the GitHub Project board schema (fields, options,
descriptions) and the Review WIP limit from Mark's live column pill. Compares
against `scripts/board_baseline.json`.

- **When to run**: Run manually or via `ticket-status`; not auto-run at boot or
  project-startup.

- **Exit codes**: `0` — no changes, baseline created, or skipped in suppression
  window; `1` — changes detected; `2` — error.

- **Flags**: `--update-baseline` to accept detected changes.

### `scripts/set_categories.py`

Set the `Category` field on every board ticket according to the `a:*`
classification rules. Classifies `Done`, `Review`, `parked`, assigned-to-me,
and Todo specified/unspecified states; idempotent over repeated runs.

- **When to run**: When the Category column needs backfilling or refreshing
  after board changes. Default mutates; pass `--dry-run` to preview.

- **Exit codes**: `0` — all items classified; `1` — an item mapped to an unknown
  category option.

### `scripts/absolutes_scan.py`

Detects candidate absolute language in agent-instruction markdown.
`apply-shared` runs it as an advisory lens over each edit's new text and
prints any candidates; the write still proceeds, so the judgement stays with
the agent. Standalone: `audit` scans the rule base, `file` scans one file.

- **When to run**: during a scrutinise pass, or before editing rule-base docs.

### `scripts/op.py` and `scripts/boot_data.py`

The project-startup gather. `op.py boot-data` is the entry point;
`boot_data.py` implements the read-only gather sources
(`boot_data._GATHERS` is the authoritative registry; see `tests-local/ARCH.md`
§ Startup for the current set) and writes
`temp/startup-data.json` (per-worktree; the worktree already isolates each
agent, so there is no per-agent subdirectory).

- **When to run**: project startup
  (`tests-local/method-project-startup.md` step 1), or manually to
  refresh the artifact.

- **Flags**: `--sync`, `--update-status`, `--rerank` run mutating
  pre-steps before the gather; `--pytest` runs both pytest suites and
  merges results into the artifact. Default is read-only.

- **`op.py board-move <NNN> --to <Status>`**: set a board ticket's Status
  column (Todo / In Progress / Review). Resolves the GraphQL IDs in one call,
  validates `<Status>` against the live options (fails loud on an unknown one),
  and self-clears the Perseus board cache (#436). The canonical Status move for
  `work` step 7 and `publish-merge` step 10 (Item #624); supersedes the raw
  `gh project item-edit` recipe in the Tooling reference.

- **`op.py apply-shared`**: applies a set of anchored `old -> new` edits to
  shared files (methods, wiki, ARCH, `AGENTS-LOCAL`) under one short,
  self-releasing lock hold — claim, re-read each live file, validate every
  anchor, write all-or-nothing, release. The agent drafts the edits lock-free
  into a JSON file (`--edits-file`: a list of `{file, old, new}`); the hold is
  just apply+write (sub-second), so the lock cannot be held across files. A
  moved or ambiguous anchor aborts with nothing written (re-read and retry); a
  multi-file set is atomic. Short-hold lock discipline by construction (Item
  #401), not by memory. See `scripts/apply_shared.py`.

### `scripts/publish_hold_actions.py`

Hold-action verbs for the publish-entry likelihood gate (`Item #1354`):
`hold`, `unblock-scan`, and `recompute`. Driven by `method-publish.md` step 2a
and the autonomous park-sweep (`method-sweep-parked.md`). Default is dry-run;
use `--execute` to mutate.

- **`op.py sub-issue-link <parent> <child...> [--repo OWNER/NAME]`**: link one or
  more **existing** issues as native GitHub sub-issues of a parent epic, in batch
  and idempotently. Exposes `ticket_helper.link_sub_issue` (the db-id lookup plus
  `sub_issues` POST) so a consolidation sweep stops hand-rolling the `gh api`
  dance and tripping the "may only have one parent" 422. It lists the parent's
  current children first, so an already-linked child is skipped; a child the API
  rejects is reported and skipped without aborting the batch (exit non-zero if any
  fail). Defaults to the board (`wainwmr/spem-player`); pass
  `--repo wainwright1000/spem-tools` for Workbench items. The POST is a REST
  mutation, so hold the workspace lock. Counterpart to `ticket_helper.py --parent`
  (which creates and links a *new* child). See `scripts/ticket_helper.py`.

- **`op.py scrutinise sync|done <target>|next|stale|precheck`**: the scrutinise-list gadget
  (Item #1158): track method files and scripts and the date each was last scrutinised in
  `tests-local/scrutinise-list.json`. No ranking, dates alone. `done` is run by
  `scrutinise`'s tidy step; `stale` (never-scrutinised first, then oldest) is
  the dashboard's code-needing-scrutiny read surface; `precheck` runs mechanical pre-checks. See
  `scripts/scrutinise_list.py`.

- **`next` now returns a target whose cluster is disjoint from every live
  claim** (Item #1393), which is the hand-check a coordinator was doing before
  each dispatch. It already skipped a candidate named in a live claim's cluster;
  it now also computes the candidate's own cluster and skips it when the two
  intersect. That closes the case a coordinator could only
  catch by reading both clusters. `tests-local/ARCH.md` and `AGENTS-LOCAL.md`
  never count as a collision, because every cluster contains them and
  `apply-shared` already makes concurrent edits safe. **A `None` from `next` now
  has two meanings:** nothing is available, or every probed candidate collided
  and the probe cap was reached. The second is a stall to wait out, not an empty
  queue, so check the live claims before concluding the sweep is done.

- **`op.py spawn-recipe --need <n> [--persona <p>] [--tier cheap|inherit]`**:
  resolve a capability-correct subagent spawn recipe (Item #1379): the
  family-correct builtin or registered type, tier from
  `~/.local/share/agents/model-tiers.json`, the fixed pointer template, and
  a named route's `on_spawn_failure` pointer fallback. Methods name the
  need (verify / review / review-with-probes / search / code) and spawn
  exactly what it prints; family branching lives in
  `scripts/spawn_helper.py`, tested. Argv passes verbatim; both `--agent`
  positions work.

- **Tests**: `scripts/test/test_op.py`, `scripts/test/test_boot_data.py`,
  `scripts/test/test_apply_shared.py`.

### `scripts/rebase_all_parked.py`

Mechanical freshening half of the autonomous park-sweep. Rebases every parked,
non-stopped branch's local copy onto ``origin/main``, adds the machine-set
``conflict`` label on rebase failure, and auto-clears it when a previously
conflict-flagged branch now rebases clean. Lock-free and local-only; the full
judgment work (squashing, inline conflict resolution, fork push) stays in
`method-rebase-parked.md`.

- **When to run**: Invoked by the autonomous sweep (`method-sweep-parked.md` §
  Enabling autonomous mode) and by `method-boot.md` step 14 (TELE boot-arm
  catch-up). Not normally run by hand.

- **Tests**: `scripts/test/test_rebase_all_parked.py`.

### `scripts/rebase_review_prs.py`

Auto-rebase helper for **our own** open PRs targeting ``main``. After a merge, it
checks out each behind branch, rebases it onto ``origin/main``, runs the check
gate, bumps ``packages/pwa/package.json`` when the version floor has risen, and
force-pushes the result. PRs with recent reviewer activity are skipped;
conflicts or red gates bail to the agent.

Because every candidate is force-pushed and version-bumped, the pass takes only
PRs authored by ``wainwright1000``. Widening it takes the ``--author`` flag:
applied to a PR we did not open, the pass rewrites another author's
branch and lands an app version bump on, for instance, a dependency update.
Dependabot had six PRs open and behind ``main`` on 2026-07-21, every one of
which the unfiltered pass would have taken (Item #1409).

It reads review activity through ``gh pr view --json reviews,comments``, the
route ``tests-local/ARCH.md`` § perseus coverage boundary names for single-PR
review detail: one call rather than two paginated REST reads, and served over
GraphQL, which stayed up through the 19-20 July 2026 REST outage that left the
old REST read unable to judge a PR and silently skipping its rebase.

- **When to run**: Invoked by the autonomous sweep (`method-sweep-parked.md` §
  Enabling autonomous mode) when the sweep wakes, before the park-sweep, and by TELE's
  boot-arm catch-up. Defaults to dry-run; pass ``--execute`` to mutate.

- **Flags**: ``--execute`` to rebase, check, bump and push; ``--dry-run`` to
  report only; ``--repo``, ``--author``, ``--reviewer``, ``--window-hours``
  configurable. ``--author ""`` removes the author restriction.

- **Tests**: `scripts/test/test_rebase_review_prs.py`.

### `scripts/roster_sweep.py`

Find stale agent-roster references across docs, method files, skills, scripts
and ``~/.github/copilot-instructions.md``. Flags retired names still present,
count phrases (``N agents``) that no longer match the live roster, and retired
names left in the capability matrix.

- **When to run**: After adding or retiring an agent, or flipping a capability.
  Also run manually when reviewing agent-estate documentation.
- **Flags**: ``--checklist`` prints the manual-review checklist; pass paths to
  scan a custom file set.
- **Exit codes**: ``0`` clean, ``1`` findings.
- **Tests**: `scripts/test/test_roster_sweep.py`.

### `scripts/scrutinise_cluster.py`

Runtime cluster discovery for `scrutinise`, with a built-in context estimate
(Item #1357). Prints one JSON object: the bounded cluster (roles and a why
per member), matched `ARCH.md` headings, the members the cap dropped, the
grep scope it searched, and `estimated_tokens` (bytes/4 over the actual
cluster bytes). The output is a floor, not a ceiling: the agent may extend
it with a one-line justification.

- **When to run**: `scrutinise` step 2 (automatic); standalone to size a
  target before dispatching it.

- **Flags**: `--top N` (cluster cap, default 8), `--repo-root`, `--home`.
- **Tests**: `scripts/test/test_scrutinise_cluster.py` (golden files over
  the committed fixture estate; property tests over the live tree).

### `scripts/scrutinise_precheck.py`

Mechanical pre-checks for `scrutinise`, surfaced as
`op.py scrutinise precheck <target>` (Item #1357). Kind-dispatched: method
targets get step-heading (via `lock.py`'s T18 parser), claim/release
(advisory), agent-hardcode, dead-link, and absolutes checks; script targets
get a help-vs-docstring flag diff, encoding (via `check_encoding`, extended
to file opens), argparse-consistency, and exit-code-docs checks; a
capability section (literal matrix-key mentions with no gate) always runs.
One JSON report of advisory/warning findings; the judgement stays with the
agent.

- **When to run**: `scrutinise` step 4a (automatic), before the deep read.
- **Flags**: `--repo-root`, `--home`, `--capabilities` (test overrides).
- **Tests**: `scripts/test/test_scrutinise_precheck.py` (fixture estate,
  the spec's negative controls 1 and 2, criterion 4, and wrapper-vs-direct
  fidelity).

### `scripts/bughunt_list.py`

The bug-hunt list gadget behind `op.py bughunt`. Provides the single interface
to `tests-local/bughunt-list.json`: pick next target, claim/done/prune,
rename a moved target (carrying its `bughunt-stats.json` key with it),
clear stale `running:` markers, normalise priorities, apply a re-order,
refresh a reason, and validate. All mutations are atomic and most are guarded
by a fine-grained file lock on a sibling `.filelock`.

- **When to run**: `op.py bughunt <subcommand>` is the normal surface; call the
  script directly only when testing or extending the gadget.

- **Quality note**: Clean. Pure operations are separate from locked I/O; tests
  cover the concurrency contract.

### `scripts/bughunt_preflight.py`

Mechanical bug-hunt preflight with a cost estimate (Item #1382-B), the
`scrutinise_cluster.py` sibling. One JSON gathering the mechanical halves of
`method-bug-hunt-1-start.md` steps 4-7 and `method-bug-hunt-2-survey.md` step 1:
treatment (from the list), report + freshness, markers with line numbers, git
churn, size/encoding, open board tickets and Workbench items mentioning the
target (perseus, fail-soft), test files importing the target, the risk cascade
(markers + churn; coverage is a separate run), and an `estimated_cost` block
splitting `spawn_tokens` from `parent_tokens` (so in-session chaining compares
parent runway) at the frontier review tier, coefficients provisional. Read-only;
called directly like `scrutinise_cluster.py`, no `op.py` wrapper.

- **When to run**: `bug-hunt` start step 4 (automatic); standalone to size a
  target before dispatching a hunt.
- **Exit codes**: `0` JSON printed; `2` target file not found.
- **Tests**: `scripts/test/test_bughunt_preflight.py`.

### `scripts/bughunt_coverage.py`

One-JSON coverage summariser for a bug-hunt target (Item #1382-C), the
`bughunt_preflight.py` sibling. Runs the target package's vitest suite with
coverage and returns the target's line-coverage percentage and uncovered line
ranges as one JSON object, so the analyse step reads a summary rather than the
wall-of-tables vitest text report. Reads the **lcov** reporter
(`coverage/lcov.info`) as the single source, so `pct` and `uncovered_lines` stay
mutually consistent (the istanbul `statementMap` undercounts uncovered lines).
Preserves the two analyse-step-6 nuances: the test-file include/exclude override
and the integration-spec skip, each reported as a `skipped` reason rather than a
false 0%. Read-only.

- **When to run**: `bug-hunt` analyse step 6 (automatic); standalone to read one
  target's coverage as JSON.
- **Exit codes**: `0` summary JSON printed (a success or a recorded skip); `2`
  target file not found.
- **Tests**: `scripts/test/test_bughunt_coverage.py`.

### `scripts/rerank_bughunt.py`

Deterministic bug-hunt priority re-rank. Scores every available target on
age, stats risk, Workbench mentions, recent git changes, and open PRs/board
items, then assigns contiguous priorities
and rebuilds reason strings. Reachable as `op.py bughunt rerank` and run
at project startup via `boot-data --rerank`.

- **When to run**: At project startup (`--rerank`) or whenever the queue
  looks stale.
- **Flags**: `--dry-run` previews changes without writing.

### `scripts/bughunt_check.py`

On-demand coordinator triage of completed Kimi/Zimi bug hunts. Reads
`tests-local/bughunt-list.json`, `tests-local/bughunt-stats.json`, and the
matching `wiki/refactor-*.md` Summary block; diffs against the coordinator's
last-checked state in `~/.local/share/agents/bughunt-check-state.json`; and
prints only un-triaged completed hunts, newest first. Default run is read-only.

Enhancement #497 adds open-vs-historical discrimination and a `>>> LOOK HERE <<<`
signal. The report parser separates open tickets/items (actionable) from
closed/historical ones, and emits `>>> LOOK HERE <<<` when a hunt needs
coordinator attention: `bugs_filed > 0`, investigations with no open Workbench
item, or drift between `bughunt-stats.json`, the list reason, and the report
Summary block.

- **When to run**: When the coordinator wants to see what hunts have completed
  since the last check, without waiting for an agent hand-back.

- **Flags**: `--mark <target>` and `--mark-all` record hunts as triaged so they
  drop off the next run.

- **Not a daemon**: this tool is intentionally on-demand. See #463 for the
  background-task lifecycle hazard. See #492 for the original digest and #497
  for the enhancement.

### `scripts/backfill_bughunt_stats.py`

Reconstructs missing or stale `tests-local/bughunt-stats.json` entries from
existing `wiki/refactor-*.md` reports. Run manually when the stats file lags
behind completed hunts, or when a target has `last_run` but no stats entry.

- **When to run**: After bulk report edits, or when `validate_bughunt_list.py`
  flags a target with `last_run` but no stats.

- **Flags**: `--dry-run` previews entries that would be written.
- **Quality note**: Delegates report-path resolution to `bughunt_check.py` and
  report-type detection to `validate_refactor_report.py` so it stays consistent
  with `update_bughunt_stats.py`.

### `scripts/update_bughunt_stats.py`

Updates a single `tests-local/bughunt-stats.json` entry, typically called by
`method-bug-hunt-7-tidy.md` at hunt end. Derives `refactor_items` from the
report Summary (TOTAL convention, Item #1192) and verifies the write by
reading it back. Stamps each entry with the BH `schema` version read from
`tests-local/bughunt-schema.json` (Item #1416); `backfill_bughunt_stats.py`
deliberately does **not** stamp, because it reconstructs hunts whose version is
unknown.

- **When to run**: During bug-hunt tidy, or manually to correct one entry.
- **Flags**: `--refactor`, `--investigation`, `--bugs`,
  `--ticketable-tech-debt`, `--hunt-date`, `--report-type`, `--reviewers`.

### Report

```text
report
```

See `tests-local/method-report.md`.

- `report` — fetch upstream and report repository state. No mutation.

### Ticket creation

See `tests-local/method-ticket.md`. The agent runs `scripts/ticket_helper.py` as the
implementation.

- **When to run**: When you want to add a new item manually.
- **Flags**: `--type`, `--area`, `--body`, `--body-file`, `--target`, `--agent`, `--parent`, `--concerns`.

### `scripts/populate_board_fields.py`

Populate or, with `--overwrite`, change Type, Area, and Difficulty fields on a
board item. Default fills only missing fields; `--overwrite` changes a field that
is already set (for example a reclassification). Both route through `gh project
item-edit` at the runner boundary, so the board cache self-clears (#436) -- use
this rather than a hand-rolled `item-edit`, which bypasses that invalidation.

- **When to run**: When a ticket has empty required fields, during batch cleanup
  of older tickets, or to correct an already-set field with `--overwrite`.

- **Flags**: `--dry-run`, `--verify`, `--type`, `--area`, `--difficulty`,
  `--overwrite`.

### `scripts/cleanup_duplicates.py`

Remove duplicate tickets from the GitHub Project board. Dry-run by default;
use `--confirm` to actually remove duplicate board items. Underlying issues
are never modified. Reads through `perseus.board_items()` and removes via
`gh project item-delete`.

- **When to run**: Periodically, or when you suspect duplicate issues on the
  board.

- **Safety note**: A duplicate is removed only when it is in `Todo`, the
  original is in `In Progress`, `Review`, or `Done`, and the duplicate has no
  assignees and no linked PRs. Duplicates with board-level updates are flagged
  for manual review.

- **Flags**: `--confirm` to actually remove duplicates.

### `scripts/epic_autoclose.py`

Auto-close epic parents whose sub-issues are all complete. Scans the board
(`wainwmr/spem-player`) and Workbench (`wainwright1000/spem-tools`) repos,
lists completable epics by default, and posts a signed closing comment when
passed `--close`.

- **When to run**: Called by `plan-session` (`tests-local/method-plan-session.md`
  step 3) to drop completed families before list curation. Also runnable via
  `op.py epic-autoclose`.

- **Flags**: `--close` to actually close; `--repo OWNER/NAME` to restrict
  (repeatable).

### `scripts/apply_board_status.py`

Append board ticket status to the "Already tracked" section of wiki refactor
reports. Scans `wiki/refactor-*.md` for ticket links, queries the live board
and GitHub issue state, and inserts status annotations (for example, `(Todo)`,
`(Review)`, `closed — not_planned`).

- **When to run**: Manually when refactor reports need a refresh
  (e.g. after a tranche of PRs has merged). Not run automatically by
  `project-startup`'s read-only boot-data gather; the wiki commit is
  a mutating step and lives outside the gather.

- **Writes LF line endings.** On Windows, run after verifying `.gitattributes`
  normalisation to avoid CRLF drift.

### `scripts/board_stats.py`

Print a verified summary of board state. Reads the board through
`perseus.board_items()`, excludes epic parents via `perseus.is_epic_parent`
so families are not inflated, and enforces spoken verification of schema shape
before reporting numbers.

- **When to run**: Part of the `ticket-status` command workflow
  (`tests-local/method-ticket-status.md`). Usually invoked indirectly.

- **Coverage note**: The summary covers open bugs, Todo (with/without the
  `.WS1` specified label), In Progress, the Review queue (count and titles),
  and items assigned to you.

### `scripts/update_wiki.py`

Syncs method files (`tests-local/method-*.md` and `~/.local/bin/method-*.md`)
to the wiki repository. Discovers files automatically, copies changed files,
runs lint, commits, and pushes.

Most wiki pages are generated from sources in `tests-local/`, `~/.local/bin/`,
or `EXTRA_SOURCES` inside this script. Edit the source, then run
`update_wiki.py` — direct edits to `wiki/` for these pages get overwritten on
the next sync. The exceptions are pages with no source (e.g. `Home.md`,
`_Sidebar.md`, refactor reports); those are edited directly in `wiki/` and
committed there.

- **When to run**: After editing any method file, or periodically to ensure the
  wiki is current.

- **Flags**: `--dry-run` to preview changes without applying.
- **Behaviour**: Skips unchanged files. Recovers sync-managed files left
  uncommitted by an aborted (lint-failed) run instead of reporting the tree
  up to date over them (the #520 stranding hazard). Handles non-fast-forward
  by rebasing. Reports orphaned wiki files (no source).

### `scripts/board_check.py`

Lightweight board status checker. Prints items grouped by status (Review, In Progress, Todo specified/unspecified).

- **When to run**: Quick board health check.
- **Quality note:** Clean. Uses `utf-8-sig` correctly.

### `scripts/boot_check.py`

Manual board/PR status check. Prints board item counts and your open PRs.
Not invoked automatically by `boot` or `project-startup`; run by hand when
you want a quick snapshot.

- **When to run**: Manually.
- **Quality note:** Uses Perseus for both board and PR reads.

### `scripts/dashboard_data.py`

Coordinator dashboard aggregator (Item #8): assembles the agents strip, the
board pipeline, the PULL REQUESTS section, the Workbench categories, the
coordination strip, and the ACTION-REQUIRED alerts into one JSON blob the
`spem-agent-dashboard` webview renders. Read-only and fail-open per source;
zero-network on refresh except one re-warming live read on a cold scope cache.

- **When to run**: The webview polls it; by hand with `--text` for debugging.
- **Tests**: `scripts/test/test_dashboard_data.py`.

### `scripts/dashboard_dom_check.py`

Real-browser render check for the dashboard webview (Item #1386): loads the
real `main.js`/`main.css` in headless Chromium with a real aggregator blob
and measures painted geometry and hover behaviour — the render bugs
string-level assertions missed.

- **When to run**: After editing the webview's `media/` or the aggregator;
  not wired into any method.
- **Tests**: `scripts/test/test_dashboard_dom_check.py` (the verdict logic).

### `scripts/dashboard_summaries.py`

Background summariser for the dashboard hover cards (Item #1380): generates a
short summary of each open board ticket, Workbench item, and PR (Kimi K2.7
Coding, non-thinking) into the dashboard-local `summaries.json` cache,
skipping unchanged issues by their `updatedAt`. Spawned detached by the
extension at launch; `dashboard_data.py` reads the cache.

- **When to run**: Automatically at extension launch; by hand with
  `--limit N` / `--force` to refresh or backfill.
- **Tests**: `scripts/test/test_dashboard_summaries.py`.

### `scripts/find_assigned.py`

List board items assigned to you that are not Done.

- **When to run**: When you want to see your active assignments.
- **Quality note:** Clean.

### `scripts/validate_refactor_report.py`

Validate a refactor report against the section template.

- **When to run**: After writing or editing a refactor report in `tests-local/`.
- **Checks**: Header block, required sections, no empty sections, list items in
  section 4, call frequency hints, ticket references, no pipe tables,
  lint pass, per-file Reviewers header field (missing or malformed value fails).

### `scripts/validate_findings.py`

The analyse-to-classify seam gate (Item #1041): validates each `### F<N>`
finding record in a bug-hunt findings file — required fields, the Kind /
Qualifier / Concerns enums, the Kind ties, and a mis-headed-heading warning.
A file with no records passes (a legitimate clean hunt).

- **When to run**: `method-bug-hunt-4-classify.md` step 1 (automatic), after
  the `Concerns: ?` placeholders are populated; by hand to check a findings
  file.
- **Tests**: `scripts/test/test_validate_findings.py`.

### `scripts/refactor_audit_staleness.py`

Boot-time staleness backstop for `wiki/refactor-*.md` reports (Item #518). Hashes each report and re-validates only those whose content changed since the baseline in `tests-local/refactor-report-hashes.json`, refreshing the baseline only on a pass. Run by `method-project-startup.md` step 1b.

- **When to run**: Automatically at project startup; manually after bulk edits to reports.
- **Quality note**: Delegates validation to `validate_refactor_report.py`; failures are reported, not fatal, so boot is not blocked.

### `scripts/_gh_runner.py`

Shared subprocess helpers for `scripts/`. Provides `run()`, `run_gh_project()`,
and `run_gh_api()` with explicit UTF-8 encoding baked in. Imported by other
scripts in this directory.

- **Purpose**: Eliminates duplication and prevents cp1252 default encoding bugs.

- **MSYS guard (#1091)**: `run()` strips the leading slash from a `gh api`
  endpoint before spawn, so Git Bash path conversion cannot silently rewrite
  it into a filesystem path; an already-mangled (drive-letter) endpoint is
  refused loudly. A hand-run `gh api` in bash gets no such guard: drop the
  leading slash yourself (or set `MSYS_NO_PATHCONV=1`).

### `scripts/perseus.py`

The single gateway for GitHub reads: board and Workbench items via GraphQL
scopes, issues and PRs via REST — paginated internally (no `--limit` caps),
camelCase-normalised, cached per scope in `tests-local/perseus-cache-*.json`
(board 15 min, Workbench 4 h, REST 10 min).

- **When to use**: never call `run_gh_project(["item-list", ...])` or
  `gh pr list --limit` directly. Call `perseus.board_items()` /
  `workbench_items()` / `prs(repo, state=...)` / `pr_file_paths(number, repo, head_sha=...)`, or the CLI:
  `op.py --agent <AGENT> perseus board-items|workbench-items|issues|prs|issue|pr-files`.
  The repo-scoped subcommands (`issues`, `issue`, `prs`, `pr-files`) take `--repo owner/repo`
  (and `issue`/`pr-files` a positional number); `board-items`/`workbench-items` are pinned to
  their projects. Run `op.py perseus <sub> --help` for each subcommand's flags.

- **A single-issue read survives a REST 5xx.** `perseus.issue()` falls back to
  GraphQL when the REST endpoint 5xxes, so **do not hand-roll a retry or your
  own GraphQL query** when a single-item read fails. A 404 still raises: an
  absent issue is an answer, not an outage. The attached comments are REST-only
  and have no fallback. Rationale and the boundary it crosses: `ARCH.md`
  § perseus coverage boundary.

- **Invalidation is automatic**: every `gh project` mutation
  (item-edit/-add/-archive) self-clears the affected scope's cache at the
  runner boundary (`_gh_runner.run`), so no caller — script or hand-run —
  invalidates by hand (#436). Exception: a REST issue write outside `gh
  project` (e.g. `workbench.py close` → `gh issue close`) does not pass the
  net and invalidates explicitly. `perseus.invalidate(scope)` stays available
  for that case.

- **Board labels are on the ITEM, not the CONTENT.** This trap cost an evening on
  2026-07-13 (Item [#1316](https://github.com/wainwright1000/spem-tools/issues/1316)):

  ```python
  item["labels"]              # ['parked', '.WS2', 'conflict', ...]   correct
  item["content"]["labels"]   # None                                  the trap
  ```

  The split is principled once you see it: `content` carries the **issue's** fields
  (`number`, `title`, `body`, `state`), and the **item** carries the **board's** view
  (`labels`, `status`, `area`, `difficulty`, `assignees`). But `content` is where
  `number` and `title` live, so it is the obvious place to look, and `.get("labels")`
  returns `None` there rather than raising. A caller reads that as "no labels" and
  gets a confident, silent, wrong answer.

- **A working consumer disproves a broken-tool claim.** Before you conclude a shared
  tool is defective, find another caller of the same tool that works, and explain why
  it works. If you cannot, the tool is probably fine and you are holding it wrong.
  On 2026-07-13 TELE concluded perseus did not fetch labels; the sweep
  (`sweep_parked_helper.py:196`) had been reading those same labels correctly all
  evening, and TELE cited the sweep's correct behaviour as evidence in the same breath
  as the false diagnosis. The disproof was in the argument.

- **Tests**: `scripts/test/test_perseus.py`.

### `scripts/check_rr_freshness.py`

Check whether a per-file refactor report is still fresh against its target
file. Recomputes the target's SHA-256 over EOL-normalised bytes and compares it
with the report's recorded `Target file hash:`. **Content is the whole verdict**
(Item #1385): a matching hash is FRESH however far HEAD has moved, and when the
report's recorded `Commit:` has fallen behind, the verdict carries a
`commit-stamp lag` note rather than reading stale. Only a hash mismatch is
stale. The commit comparison does its real work inside `--rebaseline`, where it
separates an EOL artifact from genuine drift. Used by the bug-hunt survey and
report methods; `--hash` is the writer used when creating the
`Target file hash:` header.

- **When to run**: During `bug-hunt` survey (per-file targets) or when writing
  a per-file report header.

- **Flags**: `--hash <path>` prints the normalised digest; `--rebaseline`
  repairs an EOL-artifact hash mismatch when no genuine commits have touched
  the target.

- **Exit codes**: `0` — fresh / hash printed / rebaseline applied; `1` — stale
  (or rebaseline refused); `2` — report or header missing; `3` — other error.

### `scripts/check_encoding.py`

Self-test script that scans `scripts/*.py` for `subprocess.run(..., text=True)`
calls missing an explicit `encoding=` parameter. `check_file_opens` extends
the scan to text-mode file opens; pass `--opens` to include it in the gate
(opt-in), and `scrutinise_precheck.py` calls both checks directly (Item
#1357).

- **When to run**: After adding a new script, or before publishing a PR that
  modifies scripts.

- **Exit codes**: `0` — all calls specify encoding; `1` — missing encoding found.

### `scripts/check_monorepo_paths.py`

Scans method files and Python scripts for pre-monorepo path assumptions:
`pnpm exec vitest`/`vite` without `--filter @spem/<pkg>`, and bare `src/ts/`,
`src/test/`, `src/scores/` not preceded by `packages/`.

- **When to run**: manually, after editing method files or scripts. Not wired
  into any method; its standing role is undecided (Item #1351).
- **Exit codes**: `0` — clean; `1` — findings.
- **Tests**: `scripts/test/test_check_monorepo_paths.py`.

### `scripts/expensive_check.py`

Pure path-classifier for the `expensive` board label. Reads changed paths from
argv or stdin and prints one of `cheap`, `incremental-scores`, or `expensive`.

- **When to run**: `work` step 13a and `publish` step 7 derive the diff's SVG-cache-bust cost; `sweep_publish.py` reuses it when unparking.
- **Tests**: `scripts/test/test_expensive_check.py`.

### `scripts/conflict_check.py`

Shared merge-tree gate for the publish conflict check. Compares two refs via
their own merge-base (three-dot diff) so the verdict is immune to either side
being stale; special-cases the top-level ``"version"`` line of
``packages/pwa/package.json`` as ``version-line-only``.

- **When to run**: `publish` step 7 and `sweep_publish.py` trial-merge each open
  Review PR; `park_planner.py` and `publish_hold_gate.py` reuse its footprint
  primitive.
- **CLI**: `python scripts/conflict_check.py <head> <ref>` prints `clean`,
  `conflict` or `version-line-only`; exit 0 clean, 1 conflict, 2 error,
  3 version-line-only.
- **Tests**: `scripts/test/test_conflict_check.py`.

### `scripts/channel_log.py`, `scripts/channel_read.py`, `scripts/channel_search.py`

The Telegram channel-read and search tooling (Item #1002). `channel_log.py`
is the core library (sender-from-`dir`, edit de-duplication, ID/identifier
tokenising, fuzzy match, the in-memory index); the two CLIs sit on top.

- `channel_read.py` (Component A) -- boot channel-read. Prints the recent
  in-window slice of the channel log so a restarting agent resumes warm. Run
  by `method-boot.md` step 10, TELE-gated. **When to run**: boot (automatic).

- `channel_search.py "<query>" [--sender X] [--since T]` (Component B) --
  search the full channel log. `#NNN` is first-class (with or without `#`),
  identifiers stay whole, fuzzy matching is inbound-only. **When to run**: to
  recall what was said about a topic or ticket without re-reading the log.

- **Tests**: `scripts/test/test_channel_log.py`, `scripts/test/test_channel_cli.py`.

### `scripts/temp_tidy.py`

Mechanical temp-dir tidy for one worktree. Deletes bulky artifacts (`.dmp`/`.pml`/`.exe`/`.zip`/`.vsix`) and files older than `--stale-days` (default 7), keeping the worktree's own `HANDOVER-<AGENT>.md`, `work-stack.json`, and `compaction-state.json`. Operates only on the temp directory it is given, never a peer's. Dry-run by default; `--apply` to delete.

- **When to run**: `bye` step 4 (on your own worktree `temp/`), or standalone to preview or clear stale scratch.
- **Tests**: `scripts/test/test_temp_tidy.py`.

### `scripts/ws.py`

Wait-state spine tool (`spec-wait-states.md` is the label model): `compute`
prints a ticket's computed `.WSx` from ground truth (column / branch / open
PR / close-reason), `set <number>` repaints the ticket's spine label
idempotently, and `audit` scans the board for label anomalies
(`--fix-computed` repaints computed `.WS2`-`.WS9`, never trust labels;
`--dry-run` previews).

- **When to run**: `work` step 6 and `publish-merge` step 10 call `set`;
  `audit` periodically or when board labels look wrong.

- **Tests**: `scripts/test/test_ws.py`.

### `scripts/sweep_switch.py`

Turns the autonomous-sweep switch (`~/.tele-sweep-on`) off when no parked
tickets remain, so the sweep self-disarms once the park drains. `--dry-run`
reports the parked count without removing the switch; `--switch-file`
overrides the default path.

- **When to run**: invoked from `publish-merge` step 10 and by the autonomous
  sweep itself; run by hand to check or clear the switch state.

- **Tests**: `scripts/test/test_sweep_switch.py`.

### `scripts/work_preflight.py`

Pre-flight guards for `work` step 1. The open-PR guard detects an existing open PR
for the ticket before a branch is created: it searches open PR bodies (via
perseus) for a reference to the ticket number (`Fixes` / `Closes` / `See` /
`Refs` / `References` / `Addresses` / `Towards` / `For`, or a bare `#NNN`);
prints the hit and exits 1 when found, exits 0 silently otherwise. The
filing-side guard (`--paths`) covers what an open-PR check cannot see:
in-flight work with no PR. It diffs every In Progress ticket's resolvable
branch (fork or origin) against `origin/main` and exits 1 when one touches a
given path (the #887 class: the under-filed sweep filed findings a parked
branch had already fixed). A `WARNING` line names a `parked` ticket with no
resolvable branch, the one case the guard cannot check.

The **specify-completeness guard** (`--require-spec`) refuses branch creation on a
ticket `specify` has not run against: it reads the ticket's labels (via perseus) and
exits 1 unless a Vera trust label (`vera...` / `vera skip` / `vera done`) is present. It
keys on the trust label, not the spine, because the spine is computed from ground truth,
so a ticket can read `.WS2` with no trust label at all (a ticket worked without a spec).
Like the feature-approval refusal, this is the timely enforcement point for the
create -> specify -> work invariant; the specify audit is the backstop.

- **When to run**: `work` step 1 (automatic: the open-PR check and
  `--require-spec`); `ticket` step 5 and `isitabug` 8.2 dedup (`--paths`);
  standalone before hand-creating a branch or filing.
- **Exit codes**: `0` no overlap found and (for `--require-spec`) the ticket is
  specified; `1` an open PR references the ticket, an in-flight branch touches a path,
  or the ticket carries no Vera trust label.
- **Tests**: `scripts/test/test_work_preflight.py`,
  `scripts/test/test_work_preflight_overlap.py`.

### `scripts/windows_test_tripwire.py`

Post-merge Windows test tripwire: compares the current `origin/main` HEAD
against the marker in `scripts/.last_windows_test` and fires when it has
advanced and the advance touches source paths (a data-only advance, the daily
`monitor-series.json` append, does not), prompting the startup agent to run
the full Vitest suite on Windows (CI is macOS/Linux only). Rationale: `tests-local/ARCH.md` § Post-merge
Windows test tripwire.

- **When to run**: read via the `boot-data` gather at project startup
  (automatic); `--update <SHA>` after the suite run sets the marker.
- **Exit codes**: `0` on every path; state (including a git failure) is
  reported in the JSON, not by exit code.
- **Tests**: `scripts/test/test_windows_test_tripwire.py`.

### Windows anti-pattern scanner

Three cooperating pieces that detect POSIX-tolerant, Windows-wrong patterns in code and config files.

- `scripts/grep_windows_antipatterns.py` - the maintained list of greppable signatures (W01-W06, W08-W11; W07 is retired). Run directly during `bug-hunt` analysis (`tests-local/method-bug-hunt-3-analyse.md` step 2) or consumed by the change-time screen.
- `scripts/windows_screen.py` - change-time advisory screen wired into `work` step 13b and `redo-pr` step 6f. Runs the whole-file detector over changed files and drops known false positives via the suppression store.
- `scripts/windows_suppressions.py` - suppression store loader and matcher used by `windows_screen.py`. Store lives in `tests-local/windows-antipattern-suppressions.json`.

- **When to run**: `bug-hunt` runs `grep_windows_antipatterns.py` on the target; `work`/`redo-pr` run `windows_screen.py` on the changed-file list. Add a suppression only after classifying a hit as a confirmed known false positive.
- **Tests**: `scripts/test/test_grep_windows_antipatterns.py`, `scripts/test/test_windows_screen.py`, `scripts/test/test_windows_suppressions.py`.

### Testing scripts

Every Python script that mutates state, performs I/O, or is non-trivial must have pytest coverage, regardless of whether it lives in `scripts/`, `build/`, or `temp/`. `temp/` is not an exemption from testing; it is a staging area for scripts that may be promoted. Before writing the first test for any new script, consult `tests-local/method-test-new-script.md`. It contains a checklist of 8 recurring pytest patterns that have caused false test failures in this codebase.

### Scripts in `~/.local/bin/`

Cross-project scripts and methods. These are shared across repos and backed up
separately; see `tests-local/plan-spem-tools-sync.md`. Key scripts include
`gh_project_helper.py`, `fix_markdown.py`, `session_audit.py`,
and `analyse_headings.py`. See Tooling and CLI Reference and relevant method files for
usage.

#### `~/.local/bin/gh_safe_post.py`

The mandatory wrapper for free-text GitHub posts (`issue-comment` and
`pr-create` subcommands): validates the body file for common PowerShell
escape mangling, then delegates to `gh` with `--body-file`. Use it for every
issue comment or PR creation that carries free text; it does not cover
comment edits (use `gh api PATCH --input` for those).

- **Usage**: `python ~/.local/bin/gh_safe_post.py issue-comment <NNN> --repo OWNER/NAME --body-file <path>` (or positional body-file for the board repo; run `--help` per subcommand).
- **Tests**: `~/.local/bin/test_gh_safe_post.py`.

#### `~/.local/bin/context.py`

Report the running agent's current conversation context usage in tokens and
as a percentage of the session's REAL auto-compact window, resolved per
session: env `CLAUDE_CODE_AUTO_COMPACT_WINDOW`, then the session cwd's
settings env block, then the model default with family floors (Claude);
`~/.kimi/config.toml` for Kimi. The denominator and its source are printed
on the face (#1155). Reads the agent's
session log directly — supports Claude Code and **Kimi CLI** (not Kimi Code; see
above); new agents are added by extending the probe list in the script. Lives in `~/.local/bin/`
because it reads cross-project state (`~/.claude/projects/...`), not anything
in this repo.

- **When to run**: Boot (already wired into `method-boot.md` step 5),
  handover (already wired into `~/.local/bin/method-handover.md`), and any
  time context usage comes up in conversation.

- **Capability-probed**: prints nothing and exits zero when no discoverable
  session log exists for the running agent. Cross-agent methods can call it
  unconditionally.

- **Flags**: `--window N` override the assumed window; `--json` for
  machine-readable output; `--agent <name>` to prefer a specific agent's
  session — choices are data-driven from the capability matrix (`auto`, the
  probe formats `claude`/`kimi`, plus identity names `tele`/`vera`/`copilot`
  resolved via `actual-agent`). Default `auto` prefers the running agent's own
  cwd session, falling back to most-recent mtime. `--session <path>` reads one
  named session file, bypassing identity resolution (the handback.py sibling
  flag).

- **Tests**: `~/.local/bin/test_context.py` (59 pytest cases; counted 2026-07-08, after three separate documents had asserted 26, 57 and 60 without anyone counting).

#### `~/.local/bin/handback.py`

Print an agent's complete last hand-back: only its final spoken response(s),
in full, bounded by one hand-back rather than the whole session. It exists
because the coordinator keeps truncating hand-backs to save context and so
loses the operative tail (a verdict, a closing question); this reads one
response, uncapped, but stays cheap. Sibling of `context.py` and
`recover_extract.py`: same session stores, one focused job.

- **When to run**: collecting a peer's hand-back during coordination, where
  the capped session-tailing tools would drop the load-bearing tail.

- **Flags**: `--agent <name>` (resolves the newest session for that identity,
  Kimi-family to `~/.kimi` wire logs, others to the `spem-<agent>` Claude log)
  or `--session <path>`; `--last N` prints the last N responses (default 1).
  The log format (claude or kimi) is inferred from the agent or the path.

- **Tests**: `~/.local/bin/test_handback.py` (14 pytest cases).

#### `~/.local/bin/compaction_check.py`

Compaction detection helper for Copilot sessions. Stores a session secret and
turn counter in `<cwd>/temp/compaction-state.json` (state lives per-project;
invoke from a project root). The agent remembers the secret in working memory
and passes it to `--check` at the start of each turn. A mismatch means
context compaction occurred. Boot's step 8 calls `--init` for Copilot only;
Kimi and Claude skip.

- **Usage**:
  - `python ~/.local/bin/compaction_check.py --init` — generate secret and reset counter
  - `python ~/.local/bin/compaction_check.py --check <secret>` — verify and increment
- **When to use**: If you want to detect whether Copilot has compacted context
  mid-session. The agent must be instructed to call `--check` at the start of
  every turn and report the output before doing anything else; the per-turn
  protocol lives in `~/.github/copilot-instructions.md`.

- **Tests**: `~/.local/bin/test_compaction_check.py` (12 pytest cases).

#### `~/.local/bin/capability.py`

Look up an agent capability from `~/.local/share/agents/capabilities.json`
(honours `$XDG_DATA_HOME` if set). Path resolution and parsing live in
`agent_capabilities.py` (the shared reader: `load` / `agents` / `get`);
capability.py is the CLI over it. Used by method files to branch on
capability rather than agent identity — for example, `method-publish.md`
step 3 checks `has-vera` before running the Vera gate. The matrix lists
each agent and the features it currently supports; flip a value when a
new capability becomes available. Lives in `~/.local/bin/` because both
the script and matrix are cross-project (agent capabilities are agent-
level, not per-repo).

- **Usage**: `python ~/.local/bin/capability.py <AGENT> <key> [--quiet]`.
- **Exit codes**: `0` capability is true; `1` false (unknown agents and
  unknown keys also exit 1 — the matrix fails closed); `2` matrix file
  missing or unparseable.

- **Tests**: `~/.local/bin/test_capability.py` (11 pytest cases); `~/.local/bin/test_capability_matrix.py` (the key-vocabulary guard, Item #1399).

#### `~/.local/bin/ff_cookies.py` and `~/.local/bin/auth_browse.cjs`

Authenticated browser automation. `ff_cookies.py <host>` extracts a site's
cookies from the live Firefox profile (Firefox stores them unencrypted, so they
can be read while it is running) in Playwright format; `auth_browse.cjs <url>
<cookies.json>` injects them into a fresh headless Chromium so automation acts
as the logged-in user. Use when a task must read the user's logged-in state
(e.g. his GitHub account settings) and an anonymous browser would hit a login
wall. Firefox must be logged in to the site; the transplant reflects the live
session. Delete the extracted cookies file when the run is done (plaintext
credentials). See `~/.local/bin/method-auth-browse.md`.

- **Tests**: `~/.local/bin/test_ff_cookies.py` (11 pytest cases — the cookie
  mapping).

#### `~/.local/bin/transcribe.py`

Local speech-to-text for TELE voice notes (#382 Phase B): faster-whisper
(CTranslate2 + PyAV, so no system ffmpeg), English `base.en` by default, model
cached under `~/.cache/huggingface`. `transcribe.py <audio>` prints the
transcript. The telegram-comms skill tells TELE to call `download_attachment`
then run this on an inbound voice note.

- **Tests**: `~/.local/bin/test_transcribe.py` (4 mocked cases).

#### `~/.local/bin/telegram_sidecar.py`

Best-effort sidecar joining the Telegram plugin's message log to TELE's session
(#382 A2): stamps each logged message `(chat_id, message_id)` with the session
uuid, turn index, and context-% into
`~/.claude/channels/telegram/logs/session-sidecar.jsonl`. Idempotent, and
outbound `message_ids` arrays are expanded. Run by a per-worktree Stop hook in
`spem-tele/.claude/settings.json`.

- **Tests**: `~/.local/bin/test_telegram_sidecar.py` (3 cases).

#### "Kimi Code" is not what we run

We run **Kimi CLI** (Python). **Kimi Code** is its TypeScript successor, and we have
**not** adopted it: moving is a planned project (Item #350), not a command.

Three things say otherwise, and all three are branding:

- the VS Code extension is `moonshot-ai.kimi-code`;
- the panel header reads "Kimi Code";
- `~/.kimi/config.toml` sets `default_model = "kimi-code/kimi-for-coding"` (a
  model, not a runtime).

**The check, because a warning with no test is a slogan.** Every Kimi process,
panels included, runs `uv/tools/kimi-cli/Scripts/python.exe` beside `kimi.exe`.
Read the process, not the label.

Kimi CLI offers `/upgrade`, which switches to Kimi Code. Do not run it.

(SAURON read the extension name on 2026-07-13, concluded we had already migrated,
and nearly filed the four migration items as stale. He was not being careless: he
checked, and what he checked was the label.)

#### `~/.local/bin/killfix.py`

Force-respawn ("killfix") a jammed Kimi or Zimi CLI agent: kills its Windows
process tree (the `kimi.exe` launcher plus its `python.exe` workers, matched on
the `--work-dir spem-<name>` leaf, never the process name) so a jammed VS Code
stop button can take effect on the respawned process. The VS Code extension
respawns the CLI on the **same** session, so this is an unstick, not a clean
stop; issue the in-band stop and a fresh boot afterwards. Spem-friendly Python
port of the retired `killfix-kimi.ps1`.

**Before you reach for this, read the agent's log, not its panel.** A
hung-looking Kimi is usually not hung, for either of two reasons, and neither is
visible on screen:

- It may be **mid-think**. Think bubbles flush to `wire.jsonl` as each completes,
  so read its live thinking: `recover_extract.py --thinking 2 --agent <name>`
  (#1095).

- It may have **finished**, with the display still catching up. A panel's webview
  redraws work proportional to the whole transcript on screen, so it trails the
  agent feeding it: measured at ~2s in a fresh chat and **163s in a 19-hour
  session** (Item #1304, `render_lag.py`, below). Display stillness is not evidence
  of agent stillness.

(This entry told agents to "check the UI" until 2026-07-13, when the render-lag
measurement disproved it. The panel is the one place not to look when judging
whether an agent is alive.)

- **Usage**: `python ~/.local/bin/killfix.py <kimi|zimi> [--force] [--json]`.
  Previews the target PIDs by default; `--force` actually kills.

- **Exit codes**: `0` preview shown or kill+respawn done; `1` no matching agent;
  `2` bad arguments.

- **Tests**: `~/.local/bin/test_killfix.py` (20 cases; process enumeration,
  killing, and sleeping all injected).

#### `~/.local/bin/render_lag.py`, `genrate.py` and `agent_rate_widget.py`

The render-lag and generation-rate instruments (Item #1304, out of #500). They
answer the question the `killfix.py` entry above raises: a panel that looks hung
usually is not.

`render_lag.py` measures how far a panel's **display** trails the agent feeding
it. A panel's webview redraws work proportional to the whole transcript on
screen, so a long session falls behind: about 2 seconds in a fresh chat, 163
seconds in a 19-hour one. So a "hung" panel is typically a finished agent and a
slow renderer, and the agent's own log is the truth. It reads the panels over the
Chrome DevTools protocol (`spem-launch.ps1` opens VS Code with
`--remote-debugging-port=9222`) and publishes
`~/.local/share/agents/render-lag.json`. The generation-rate colour bands live
in `~/.local/share/agents/agent-rate-bands.json` (hand-maintained config;
nothing publishes it), and `agent_rate_widget.py` presents both for the
`spem-rate-widget` VS Code extension to paint in the status bar.

- **When to run**: normally never; a poller runs it (`--loop 60`). To see the
  per-panel lag now: `python ~/.local/bin/render_lag.py --text`.

- **A dash is not a zero.** A shut DevTools port, or no matching webview target,
  means *cannot measure*, never *caught up*. The snapshot's `why` field says
  which. Reading a failed measurement as a healthy one is the failure this entry
  exists to prevent.

- **It does not survive a reboot.** It is a bgtask, not a scheduled task like
  Matt. See `ARCH.md` § Background components.

- **Tests**: `~/.local/bin/test_render_lag.py` (24 cases).

#### `~/.local/bin/kimi_watch.py`

Coordinator watch over the Kimi-family agents (`KIMI`, `ZIMI`, `JACKIE`,
`YASMIN`) that hold a running job. Silence means healthy; it emits only on
trouble, at most one line per agent per tick in the precedence `DEAD` (a
running job but no readable snapshot sample), `RUNWAY` (context at or past 70%
of the configured window), `STALL` (no fresh sample for 15 min), plus `WATCH BLIND`
(the jobs table itself could not be read). A `RUNWAY` is second-sourced by a
live `context.py` re-read, so a post-restart snapshot flip-flop (a dead session
read as the newest file) cannot false-warn a healthy agent. Reads Matt's
snapshot (`context-telemetry.json`) and `op.py job list`.

- **When to run**: the coordinator arms it via the `Monitor` tool as a
  persistent watch; it is not a boot step. It resolves `scripts/op.py` from its
  cwd, so run it from a Spem worktree root or set `KIMI_WATCH_JOBS_CWD`; a wrong
  cwd makes it emit `WATCH BLIND` rather than watch nothing in silence.
  `KIMI_WATCH_SNAPSHOT` overrides the snapshot path.
- **Lifecycle**: a Monitor-driven loop, not OS-scheduled; see `tests-local/ARCH.md`
  § Background components.
- **Tests**: `~/.local/bin/test_kimi_watch.py` (23 cases).

#### `~/.local/bin/eric_store.py` (and `op.py eric`)

Eric, the instruction-estate store (spec `tests-local/spec-eric.md`;
Epic #1245): nuggets in SQLite at `~/.local/share/agents/eric.db`, tagged
`boot` / `method:<command>` / `symptom`, every mutation atomic with its
`eric_history` row. `op.py eric` is the surface: `add` / `edit` / `retire` /
`tag` (each prints its history row id -- a dispatched mutation cites those
ids in its hand-back), `show` / `load --boot|--method <cmd>` / `grep` /
`log` / `print` (stdout only, never a maintained artifact) / `dump`
(plain-text backup, default `tests-local/eric.dump`) / `audit` (orphan
tags, unloaded rows, boot-tier size + signature-set size, duplicates,
migration drift, destructive checks, soak). Aggie stewards content; the
tooling owns the bytes. Content intake and loaders arrive with the
later #1245 phases; until the Phase 4 cutover this file's role is unchanged.

- **Tests**: `~/.local/bin/test_eric_store.py` (27 cases), `scripts/test/test_op.py` (`TestEric`).

#### `~/.local/bin/eric_annunciate.py`

Eric's Claude-family annunciator (Item #1248; spec-eric.md §5): a hook on
BOTH `PostToolUse` (success outputs) and `PostToolUseFailure` (all tool
failures; the error text rides the payload's `error` field — probed on
claude 2.1.202) that greps the output against Eric's live symptom
signatures and, on a hit, appends a fire-log row
(`~/.local/share/agents/eric-fires.jsonl`), stamps the liveness heartbeat
(`eric-annunciator.heartbeat`, every invocation), and exits 2 with the
nugget text on stderr so the model is steered at the moment of failure.
Fail-open by construction (any internal error exits 0); signature set
mtime-cached so the hot path never opens SQLite; ~150ms per call,
spawn-dominated. Suppression lives in `eric_rules.py` and BOTH annunciators import it
(#1249). Four rules, success path only: `non-exec-tool` (the payload carries no
`tool_input.command`, so its output is a content echo, never an execution
result); `signature-in-command` (echo/grep/heredoc, self-induced);
`eric-artifact` (the command touches one of Eric's own files, `eric.db`
included); and `no-plausible-producer` (the command could not have emitted this
signature, per the nugget's `producer` hint). Failure-event scans are
unconditional: a failing command's error text is its own. The exec test is
**structural, never the tool's name** -- Claude says `Bash`, Kimi says `Shell`,
and a name-based gate fails CLOSED on a rename, silently killing the success
path. Wired in
`~/.claude/settings.json` hooks (PostToolUse matcher `Bash`,
PostToolUseFailure matcher `*`; merge-additive; the judge/wake/busy hooks
untouched). Warnings citing Eric are ours; follow them.

- **Tests**: `~/.local/bin/test_eric_annunciate.py` (8 cases).

#### `~/.local/bin/eric_rules.py`

Eric's suppression rule, the single copy BOTH annunciators import (Item #1249;
spec-eric.md §5). Before 2026-07-08 each carried its own copy, and
`eric_annunciate`'s docstring asserted a sharing that never existed: the Kimi
relay had no suppression at all, and ZIMI lost a `Shell` call to a false fire
because of it. A docstring asserting a dependency that does not exist is worse
than silence, because it is what a reviewer checks instead of the code. Exports
`ERIC_ARTIFACTS`, `is_exec_payload` (structural: `tool_input.command`, never the
tool name) and `suppression_reason(payload, signature, producer)`. An
unannotated nugget (no `producer`) SCANS: forgetting must be noisy, never a
silent loss of the success path.

- **Tests**: `~/.local/bin/test_eric_rules.py` (13 cases).

#### `~/.local/bin/eric_relay.py`

Eric's Kimi-family relay annunciator (Item #1249; spec-eric.md §5): a
two-hook relay for kimi_cli (1.48 and 1.49 alike), where `PostToolUse`
is fire-and-forget.
`--post` handles both `PostToolUse` and `PostToolUseFailure` (both wired in
`config.toml`), greps the tool output/error against Eric's symptom
signatures, and on a hit appends a marker record to a per-session queue
(`eric-relay-queue.db`) and the shared fire log (`eric-fires.jsonl`) with
`delivered=false`. `--pre` drains the oldest queued record for the current
session/agent, logs it again with `delivered=true`, prints the steer text
(with the original error snippet embedded) to stderr, and exits 2 so the
Kimi hook runner suppresses the intended tool call and the model receives
the steer as that call's error result. The two events catch different
classes (verified against kimi_cli 1.48 source, Item #1269): a non-zero
command exit is a `PostToolUse`, not a `PostToolUseFailure`, because the
Shell tool returns a `ToolError` value carrying the error in `tool_output`
and never raises; so failing commands are covered by the `PostToolUse`
success path (`SUCCESS_PATH_ENABLED`), while `PostToolUseFailure` fires only
when a tool raises an uncaught exception, adding tool-crash coverage rather
than failing-command coverage. Per-agent gating inside the script: enabled
for the headless pair `KIMI`/`ZIMI` and the panel canary `JACKIE`; `YASMIN`
stays off as the control. Fail-open everywhere; signature set mtime-cached
so the hot path never opens `eric.db`. Wired in `~/.kimi/config.toml`
(additive; the judge's Stop hook and the busy-flag hooks untouched).
Warnings citing Eric are ours; follow them.

- **Tests**: `~/.local/bin/test_eric_relay.py`.

#### `~/.local/bin/jobs_store.py` (and `scripts/dispatch_jobs.py`)

The dispatch jobs table (#1086 View B): a lock-free SQLite queue at
`~/.local/share/agents/jobs.db`. `jobs_store.py` is the store; `dispatch_jobs.py`
is the `op.py job` surface (record / check / claim / running / returned / reject /
cancel / processed / handbacks / stop / reset). Jobs are a **transient** dispatch medium (ids
recycle via `op.py job reset`); a durable `job_stats` row is written per processed
job for runway-cost calibration and survives the reset. The executor drill is
§ Working a dispatched job; the coordinator loop is `method-coordinate.md`
§ Jobs table; the architecture is `ARCH.md` § Jobs table (View B).

- **Tests**: `~/.local/bin/test_jobs_store.py`, `scripts/test/test_dispatch_jobs.py`.

#### `~/.local/bin/steer_harness.py`

Annunciator test harness (Item #1247): inject a symptom signature into a
sandboxed headless agent run and report whether the annunciator fired and
whether the steer was followed. Supports both agent families (`--family
claude|kimi`) with family-specific stub hooks. Used to verify Eric symptom
rows and hook liveness before any migration batch is removed from
`AGENTS-LOCAL.md`.

```text
steer_harness.py run --family claude --signature "Array buffer allocation failed"
  --steer "KNOWN FLAKE (QRH E1): ..." --inject-cmd "python flaky.py"
```

- **When to run**: When adding or reviewing an Eric symptom signature; as a
  cadenced liveness probe (`method-boot` step 6 could report signature-set
  size but does not run the harness).

- **Environment overrides**: `STEER_HARNESS_CLAUDE_BIN` /
  `STEER_HARNESS_KIMI_BIN` substitute the agent binary for sandboxed tests.

- **Tests**: `~/.local/bin/test_steer_harness.py`.

#### `~/.local/bin/wake_marker.py` and the kimi-worker control verbs

The shared wake-marker convention (#1102): the `kimi acp` adapter publishes its
live ACP session uuid to `~/.local/share/agents/wake/<AGENT>.session`;
`session_parse` reads it so context resolution tracks the headless worker, not
the VS Code panel (they share one session hash dir). A marker whose paired
`.pid` is dead is stale and ignored. Refresh or restart a worker:

- `op.py job refresh <AGENT>` (or `kimi_wake_launcher.py refresh --agents X`):
  **soft** -- queue a `/compact` the live adapter injects on its next wake; the
  call also rings the agent's doorbell, so an idle worker wakes and compacts
  promptly rather than at the next dispatch. Recovers runway in place (same
  session), bounded (drifts back toward the boot floor, near 10% for a Kimi on
  k3; the authority is `~/.local/share/agents/agent-context-bands.json`, whose
  red-to-green line per family is the floor. The ~40% once quoted here was a
  pre-K3 leftover: a roughly flat ~120k boot was ~47% of the smaller window and
  is ~11% of 1M).

- `op.py job stop <AGENT>`: **mid-turn stop** (#1237) -- cancel the worker's
  in-flight turn via an ACP `session/cancel` the adapter sends from inside the
  running turn (~1s); the session stays warm and the next wake works. No
  doorbell ring; a stop raised while the worker is idle is discarded at the
  next turn start, so it cannot cancel a turn it did not target. Distinct from
  `kimi_wake_launcher.py stop`, which stops the adapter process itself.

- `kimi_wake_launcher.py restart --agents X`: **hard** -- stop and respawn a
  fresh session (new uuid; auto-boots). The real full-runway reset.

- Wake delivery is turn-synchronous (a wake never lands mid-turn), with an
  inactivity backstop that self-heals a silent-but-alive worker via reconnect;
  the model is in `ARCH.md` Background components -> Wake channel.

- **Tests**: `~/.local/bin/test_wake_marker.py`.

## Local Testing

### Probe templates

Bug-hunt probes are transient scripts written to verify attack vectors. Templates
live in `tests-local/` (persistent) and are copied into `probes/` (transient) for
each session.

- `tests-local/probe-template-logic.cjs` — pure Node.js probe, no DOM required.
- `tests-local/probe-template-jsdom.cjs` — jsdom probe for DOM simulation.

#### Conventions

- Node/jsdom probes use the `.cjs` extension: `package.json` is
  `"type": "module"`, so `.js` files are ESM and `require()` is unavailable.
  (The old ban on Vitest test extensions in `probes/` guarded a pre-monorepo
  hazard — the repo-wide default collected them and broke `test:unit`
  (#603/#491); post-#604 the vitest roots are the packages, so `probes/` is
  outside collection.)
- Real-browser (Playwright) probes use `.spec.ts`: canonical copy in `probes/`,
  copy-run-delete through `packages/pwa/e2e/`. The full convention is
  `tests-local/method-bug-hunt-3-analyse.md` step 7.

- One probe per attack vector. Do not bundle multiple checks.
- Use jsdom where DOM is needed (already in `node_modules` from Vitest).
- Clean up DOM state between runs.
- Exit `0` for pass, `1` for fail.

For the full procedure, see `tests-local/method-bug-hunt-3-analyse.md` step 6.

## spem-tools

Private backup repository for local tooling, configuration, and scripts that live outside the Spem repo. Located at `~/Spem/spem-tools`. The default branch is **`core`** (not `main`). This is a guard rail: if you see `main`, you are in the wrong repository.

### What is backed up

#### From `~/Spem/`

Files and directories listed in `.git/info/exclude` are mirrored under `spem/` in the backup repo. This includes `scripts/`, `tests-local/`, `AGENTS-LOCAL.md`, `pyproject.toml`, and `.kimi/`.

#### From the Windows user profile

- `~/.local/bin/*.py` and `method-*.md` → `windows/local-bin/`
- `~/.github/copilot-instructions.md` → `windows/github/`
- `~/.kimi/skills/` → `windows/kimi/skills/`

### Sync script

Run `python ~/Spem/spem-tools/sync_tools.py` from any directory. It copies sources into `~/Spem/spem-tools`, detects conflicts via SHA-256 checksums stored in `.sync-state.json`, and optionally auto-commits.

```console
python ~/Spem/spem-tools/sync_tools.py --dry-run
python ~/Spem/spem-tools/sync_tools.py --auto-commit --agent <AGENT>
```

- `--dry-run` — preview without writing
- `--force` — overwrite despite conflicts
- `--auto-commit` — commit if changes detected
- `--agent` — agent name recorded in `~/.local/share/agents/spem-lock.json` during the sync
  lock. Always pass this; omitting it logs the claim as "unknown".
  Use your own agent identifier — e.g. `KIMI`.

The `tests-local/method-bye.md` end-of-session routine runs `sync_tools.py --auto-commit` automatically.

### Which repo gets the commit

Three separate git repos coexist for this work; the file location decides
where a commit goes:

- **Spem** (this repo, `c:/Users/Andrew/Spem`): tracked source — TypeScript,
  SCSS, HTML, `package.json`, `AGENTS.md`, `doc/`, `src/`, `public/`,
  `index.ts`, `index.html`, configs. Commit on a feature branch via the
  usual workflow.

- **spem-tools** (`~/Spem/spem-tools`, branch `core`): everything in
  `.git/info/exclude` plus the external Windows-profile files listed
  above. Commit via `sync_tools.py --auto-commit`, not directly.

- **wiki** (`~/Spem/wiki`, separate repo): wiki pages. Edit the source in
  `tests-local/` or `~/.local/bin/` and run `update_wiki.py`, except for
  no-source pages which are edited and committed directly inside `wiki/`
  (see the `update_wiki.py` script entry above).

When unsure, `git status --short` in Spem first. If Spem is clean, the
changes are in excluded files — `sync_tools.py --dry-run` will show them.

## Local Tooling and Architecture

Conventions for wiki documents, refactor reports, and architecture pages.

### Ticket and item references

Use consistent terminology whenever you refer to a board ticket or Workbench
item — whether in prose output, HANDOVER notes, or written documents.

**Prose and output** (survey findings, HANDOVER blocks, verbal reports):

- Board ticket → `Ticket #NNN`
- Workbench item → `Item #NNN`
- Epic parent → `Epic #NNN`
- Sub-issue child → `Ticket #NNN` (a normal ticket); name its parent only where
  the relationship matters: `Ticket #NNN (child of Epic #MMM)`.

Never say "Board #NNN" or "Workbench #NNN" — those forms are ambiguous
and inconsistent.

**Structural failsafe (thousands-parity).** Beneath the prefix convention, the
number itself discloses the repo: **items are odd-thousand** (`spem-tools`,
1000 or higher), **tickets are even-thousand** (`spem-player`). Read the
thousands digit: odd means item, even means ticket. The prefix stays the
default way to refer to things, and parity is the backstop, so a dropped prefix
is recoverable from the number rather than silently wrong (no "close #345"
misfires). Clean for numbers 1000 and above; items below 1000 are legacy. See
Item [#1000](https://github.com/wainwright1000/spem-tools/issues/1000). Project
startup enforces this: `boot_data.gather_number_boundary` warns when a repo's
counter is 900 into its in-band thousand and shouts at 950, so a parity burn is
flagged before the counter would cross into the wrong thousand (see ARCH §
Startup).

**Documents** (refactor reports, wiki pages, method files): use a linked
format so `apply_board_status.py` can annotate status automatically.

- **Board ticket:** `[#315](https://github.com/wainwmr/spem-player/issues/315)` — no prefix, linked to Mark's repo.
- **Workbench item:** `Item [#147](https://github.com/wainwright1000/spem-tools/issues/147)` — `Item` prefix, linked to the spem-tools repo.

Plain-text references (`Workbench #NNN`, `Workbench item #NNN`) are legacy.
Use the linked form for all new document writing.

#### Practical constraints for `apply_board_status.py` compatibility

- Board ticket links in list items must be a bullet containing `[#NNN](url)` followed by a separator and description; a bare link with no following text is not annotated. The `Ticket` prefix breaks the annotation regex.
- Only one board ticket per bullet line. Multiple tickets on the same line (e.g. `[#93](url) / [#268](url)`) are silently skipped.
- Workbench items must keep the `Item` prefix: `Item [#NNN](url)`.
- PR references in documents should use the same linked format (`[#NNN](url)`) since GitHub redirects issue URLs to PRs.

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

**The split has a consequence for READING, not just for committing.** Anything that
reads the tree **through git** — `git show <ref>:<path>`, a diff against a ref, and
therefore **our own Vera-gate reviewers** — cannot see the excluded paths at all.
Invisible by that route: `scripts/`, `tests-local/`, `probes/`, `wiki/`, `temp/`,
`AGENTS-LOCAL.md`. They are present in every worktree; only the **ref** cannot reach
them. Read them from the working tree.

**The danger is not the blindness. It is how it gets reported.** A reviewer does not
say "I cannot see this". It says the file **does not exist**, and an absence stated as
a fact reads as a finding. Two live cases, both 2026-07-14, both on the Vera gate: one
reviewer reported `scripts/sweep_publish.py` (24KB) as absent from the repo, which
invites the next agent to write a second copy of it; another concluded that Mark's
ratified #630 steer "is not codified", called it "a rule with no author", and told the
agent to **stop citing it**. It is codified, in `tests-local/what-is-a-bug.md` Q7 —
one of the invisible files. The first misses our code. The second overrules our
governance.

So **discount any reviewer claim about local tooling or about our own rules, and check
it in the working tree yourself.** A reviewer that cannot find one of these has not
discovered that we lack a rule; it has discovered the limit of its own read.

### Build Prerequisites

After a fresh clone, run `pnpm build:ohm` before `pnpm test` or `pnpm dev`.
This generates `packages/scores/src/lily/ly-grammar.ohm-bundle.{js,d.ts}` from the Ohm grammar
source.

### Staying current

Local `main` is never committed to: feature branches are created from
`origin/main` and PRs target it, so `main` only ever moves by fast-forward to
match `origin/main`. Keeping current is therefore a `fetch`, not a rebase —
run `report` to fetch `origin` (and `fork`) and see where you stand. There is
no routine force-push; the old rebase-`main`-and-push-`fork/main` dance
belonged to the single-tree world.

`fork` (`wainwright1000/spem-player`) is a backup and the home of parked
branches (see `tests-local/ARCH.md` § PR parking lifecycle), not part of
routine syncing.

Never force-push to `origin/main`.

### Publishing to Mark

The `publish` command (see Commands below) replaces the old `publish.py`
script. The agent reviews commits on a feature branch, confirms which to
include, pushes the branch to `origin`, and opens a PR to `origin/main`.

### Handling Divergence

If `main` and `fork/main` diverge:

1. Identify commits unique to each branch (`git log --oneline --left-right
   main...fork/main`).

2. Verify content parity — cherry-pick missing content or rebase `main` onto
   `origin/main` to rewind and replay.

3. Force-push `main` to `fork/main` once parity is confirmed.

## Issues, Tickets, and Items

Every ticket is a GitHub issue, but not every issue is a ticket.

- Ticket — an issue that has been added to Mark's project board
  (wainwmr/spem-player). This is the only form of work we track on Mark's
  board. The board is the canonical register.

- Item — an issue in wainwright1000/spem-tools tracked on the Workbench
  project. Items are local work: tooling changes (Local) and code investigations
  (Spem). Items are not tickets.

In conversation, an unqualified "items" defaults to Workbench items. Say
"tickets" or "board tickets" when you mean Mark's board. Avoid using "issue"
where possible because of the potential ambiguity.

GitHub does not allow deletion of issues or tickets. A gap in issue numbers
means the missing number was a PR or an item not on the board. Do not assume
a ticket went missing.

### Epics and sub-issues

GitHub native **sub-issues** group a set of tickets under an **epic parent**
(Mark's #508 precedent; #565 is the first local epic). The local tooling models
the family **minimally — no hierarchy**:

- **Children are normal tickets.** Each sub-issue is a board ticket, worked,
  specified, and published on its own. `perseus` surfaces the native hierarchy
  on **board and Workbench** reads (Item #1014 board; #1021 Workbench): each item carries `content.subIssues`
  (`total > 0` marks an epic parent) and `content.parent` (set on a child);
  use the canonical `perseus.is_epic_parent` / `epic_family_key` accessors
  rather than re-deriving. Board consumers (`board_stats`, `rerank_bughunt`,
  `apply_board_status`) collapse a family by these so a parent and its children
  are not multi-counted. The Workbench carries the same hierarchy (Item #1021): perseus surfaces it on the workbench scope too, consumed by `plan-session` (subissues listed under their listed parent).

- **The epic parent is an umbrella, not a unit of work.** It has no branch and
  no PR. `work` step 1 and `publish` step 2 refuse on it at entry-state and
  redirect to the children, and `specify` does not specify it (its children are
  specified individually). Detection is a native point-query —
  `subIssuesSummary.total > 0` — **not a label**:

  ```console
  gh api graphql -f query='query { repository(owner:"wainwmr", name:"spem-player") { issue(number:<NNN>) { subIssuesSummary { total completed percentCompleted } } } }'
  ```

- **Create a child** with `ticket_helper.py --parent <epic-NNN>`, which files the
  ticket and links it as a native sub-issue of the epic.

- **Link an existing issue** under a parent with
  `op.py sub-issue-link <parent> <child...>` (batch, idempotent; `--repo` for
  Workbench items). Use this for consolidation, where the children already exist;
  `--parent` is for a child created fresh. See § Scripts.

- **Lifecycle.** An epic parent does not move through `work`/`publish`. It is
  closed once all its children are done (`subIssuesSummary.completed == total`,
  `percentCompleted` 100, the "all children done" signal): `op.py epic-autoclose
  --close` closes every such epic across the board and the Workbench in one sweep (`--repo OWNER/NAME` restricts; Item #1021), and `plan-session` runs it during list
  curation, so closure is gated on the coordinator being in the loop, not fired
  on every boot (Item #1019).

### Board ticket fields

The **Difficulty** field on board tickets records the ticket's size,
with values `XS`, `S`, `M`, or `L`. When the user talks about a
ticket's "size", they mean this field. Look up the Difficulty when
asked about a ticket's size, and update it when the user gives a new
size assessment.

### Finding classification and routing

The classifier is `tests-local/what-is-a-bug.md` (boot-read: six buckets,
Q1 to Q10); the ratified criteria are `doc/CONTRIBUTING.md` § Principles;
the in-line triage method is `tests-local/method-isitabug.md`. Call
`isitabug` on any finding that is sufficiently fishy: true, and it would
change a decision to merge, to reuse code, or to trust a documented
invariant. Purely stylistic or renaming findings are false positives by
construction: handle them upstream and do not triage them.

The local-only routing, which lives here and nowhere else:

- Workbench Spem items exist for one purpose: investigations
  (classification-pending findings, `--type Spem --subtype investigate`).
  A confirmed source-code finding is never filed as a Spem `fix` item: it
  is rr-only Tech Debt or a board ticket.

- Local process gaps (broken method files, stale local scripts, agent
  infrastructure) are NOT tooling bugs: route them via `fixnow` or a
  Workbench Local item, never the board.

- **Features are approved, not classified.** The classifier and `isitabug` cover
  defects and tech debt (findings about *existing code*); a new capability has no
  bucket and `isitabug` cannot emit one. A feature is filed with an explicit
  `--type feature`, is born unapproved, and cannot be worked or published until
  Andrew sets the `approved` label (he agrees it with Mark first). A hunt never files
  a feature: a capability idea grounded in existing code is a design finding and takes
  the tech-debt branch as today; one with no anchor in existing code goes to Andrew.
  See `tests-local/spec-feature-handling.md`.

- Repository code-quality findings with no current user-facing impact
  default to rr-only Tech Debt.

- Every repo-tracked finding needs an architecture page (intent) and a
  refactor report (reality); if either is missing on first contact, create
  both (`method-isitabug.md` step 1; `method-sub-update-architecture.md`).

### Fix small things now rather than filing them

When you discover a small, self-contained **process gap**
during another task — a failing method file, a broken helper script,
a stale board check, an obvious lint violation in a method, or a small
local-tooling improvement worth making while you are here — **call
`fixnow`** (`tests-local/method-fixnow.md`) rather than filing a
Workbench item for "later". `fixnow` classifies; if the outcome is
`fix-now`, apply it immediately.

Do **not** apply this rule to code changes discovered during an
investigation. A bug belongs in a board ticket; a refactor belongs
in the refactor report. Both are content, not process.

Apply when all of these hold:

- The change is small and contained: a handful of files, a modest edit, no substantial new tests, reversible. Kind does not gate it (a small feature counts, not only a repair); a small settled design call is fine, an unsettled or far-reaching one is not.
- You understand the root cause well enough to be confident.
- It does not derail the current task or branch scope.
- The user has not asked you to stay focused on something specific.

If any condition fails, file it. The aim is to fix small in-flow things
directly rather than defer them to the Workbench.

### Filing items vs reporting in chat

When you discover a problem that extends beyond the current task — a
platform-specific bug, a process gap, a method shortcoming, a flaky
behaviour, a stale doc, an open research question — **call `fixnow`**
(`tests-local/method-fixnow.md`), do not just describe it to the user
in chat. `fixnow` routes the finding to its canonical home. Chat is not persistent storage;
the user should not have to remember problems across sessions, and the
agent should not assume "telling the user" is the same as "tracking the
problem".

Default destinations, in order of preference:

1. **Spem app or upstream methodology** (user-facing in the app, build,
   tests, or doc/) → ticket via `tests-local/method-ticket.md`.

2. **Local tooling, process, research question, embedded reminder** →
   Workbench Local item via `python scripts/workbench.py add ... --type Local`.

3. **Cross-cutting agent behaviour** (something every agent should know
   in future, or a personal reflex to correct) → memory entry
   (per-agent) and/or AGENTS-LOCAL edit.

Inform the user of the filing — one short line referencing the item
is enough ("Filed Item #224 for the knip-on-Windows divergence; one
line of `knip.json` is the immediate fix, tracked separately as
Ticket #338"). Do **not** paste the whole problem description into
chat: the description lives in the item.

A second pattern: when a follow-up depends on the current item (a
"deeper investigation" or a "fix later" thread), default to **filing
both, and cross-referencing** rather than burying the second concern in
the first item's body or in chat. Cross-reference is cheap, an
unfilable concern is not.

If in doubt: file it. A redundant item is cheap; a forgotten problem
is not.

## Process

See `doc/CONTRIBUTING.md` for the canonical board workflow, ticket lifecycle, and
PR process. The following sections are local agent-specific additions.

### Agent Status Transitions

The agent performs status transitions at the following points:

- `work` moves an item from Todo (`.WS1`, formerly the `specified` label) to
  In Progress, painting the `.WS2` spine at branch creation.

- Publishing a PR moves an item from In Progress to Review.
- Mark's merge of the PR to `main` moves an item to Done.

#### Wait-state label model

Three orthogonal label families: the spine (exactly one computed `.WSx`),
trust (the decided Vera and UI enums, set at `specify`), and flags. The
full model, allowed-state table, and audit live in
`tests-local/spec-wait-states.md` and `scripts/ws.py`. The load-bearing
rule: the spine and the computed flags are observe-only (methods read
ground truth and correct them in passing, never branch on them); trust is
load-bearing (`publish` gates on `vera...`, pauses for sign-off on
`UI...`, and never re-decides). `ws set` and `ws audit --fix-computed`
paint only the spine, never trust.

`needs-triage` is set automatically by the `.github` issue forms on an
externally-filed ticket (the speculative external-feedback path, no such users
yet). It marks a ticket whose Type/Area/Difficulty are not yet assessed, so
treat it as held until a maintainer triages it. **Deliberately not documented
in `doc/CONTRIBUTING.md` yet**: external feedback is a silent feature, so do not
surface it there during a doc review.

### Reading a ticket's board state

An In-Progress ticket with no `origin` branch is normal (parked), not
anomalous; the judgement rules are in ARCH's perseus entry (Reading a
ticket's board state).

### The `stop!` hold signal

A `stop!` label on a PR (and, belt-and-braces, on its ticket) is the
Andrew↔Mark signal that the item is held and should be ignored, even
though it may look ready. The hold usually accompanies the ticket being
moved out of Review.

Agents must:

- **Recognise it.** Never treat a `stop!`-held PR or ticket as ready,
  never mis-set its state, and never "tidy" it (for example, by moving
  it to Review or closing it).

- **`stop!` is a human hold; machine rebase-conflicts use `conflict`.** The
  park-sweep no longer sets `stop!` for a rebase conflict — it sets the
  `conflict` label (machine-set, auto-managed; see ARCH § Background
  components). `stop!` means "held, needs a human", so setting it is legitimate
  only when an agent genuinely needs to hold an item it cannot safely proceed
  on, provided the reason is recorded. Be more cautious removing it: never
  clear a `stop!` you did not set without confirming the hold is
  actually resolved, since lifting someone else's hold can let an item
  through that should not. Do not add or remove it speculatively or to
  "tidy".

First arose on PR #557 / Ticket #551 (2026-06-11).

### Local work and the shortlist

Local work defaults to the Workbench (backstage). Promote an item to the
shortlist when it is current and actionable. Spem BAU stays on Mark's board.
When the user asks "what's on the list?", they mean promoted Local items, not
the full backlog or board tickets.

### Receiving a dispatch: the `sharpen-then-run` token

When a dispatch you receive ends with the token `sharpen-then-run`, first **improve the brief**, then **execute the improved version**. It is improve-**and**-execute, never improve-only. The improve pass: tighten the commands, add any map the brief is missing (old-to-new, in or out of scope, already-done), and fence the scope; you are the fresh pair of eyes the brief's author could not be. Then run the sharpened version and hand back as the brief specifies. Rationale in `ARCH.md` § Craft the dispatch; the send-side drill is `AGENTS-LOCAL.md` § Dispatching a job.

### Dispatching a job (the jobs-table send side)

The jobs table is the dispatch channel for any agent, not only the coordinator. If you need another agent to do work, record a job and tell them to check.

- **Size the job to the executor's live runway.** Before recording, read the
  executor's context from Matt's snapshot (`agent_context_poll.py --report`)
  or the driver's live reading, noting the sample's age; never dispatch
  against a stale checkpoint figure. Prefer several bounded jobs (one
  coherent move each, restarts as required) over one large dispatch: an executor
  that auto-compacts mid-job pays a full re-boot and loses its working
  state, costing more than the split would have. Dispatching multi-move work
  to an executor near its compaction trigger is the named anti-pattern
  (2026-07-04). **The numbers, for every Kimi-family executor, panels
  included** (KIMI, ZIMI, JACKIE, YASMIN): a ~1M window compacting at ~95%,
  similar to a Claude's -- so one bounded target per job still applies (a
  multi-move job that compacts mid-run pays a full re-boot), and 70% on their
  gauge still leaves roughly 300k of headroom. A panel cannot take a second job mid-run (extension
  errors): wait or cancel, never stack an addendum (2026-07-10). **Cost tier:**
  K3 is not the cheap executor tier. Haiku-based Claude subagents are the
  cheapest option for shallow per-unit work; Kimi-family dispatch is for
  parallelism and isolation, not cost. The fuller
  runway doctrine is `method-coordinate.md` § Kimi-family context.

- **A shared input the executor must read goes in the EXECUTOR's `temp/`, not
  yours.** `temp/` is per-worktree (§ Scratch goes in temp/), so your own
  `temp/path.json` does not exist in the executor's worktree. Write it into the
  executor's `temp/`, in a subdir named after you:
  `~/Spem/spem-<executor>/temp/from-<you>/<file>`. The executor then reads it by the
  local path `temp/from-<you>/<file>`. This keeps it in the executor's own scratch
  (cleaned up on its own), namespaced by sender (no collisions), and out of the
  shared tooling dirs (`probes/`, `scripts/`, `tests-local/` are not scratch). For
  small data, inline it in the dispatch body instead. A brief pointing at the
  dispatcher's own `temp/open-tickets-audit.json` left one executor unable to read
  it and another silently reading the live ticket instead (2026-07-09).

- **Record when the dispatch is final.** `op.py job record --to <target> --from <AGENT> --title "<t>" --prompt "<body>"` creates the job `fresh`. Record when the dispatch is final, not while drafting. *Fallback:* until the target agent has booted with the convention, paste the prompt in chat too.
- **Cancel only before the taker starts.** `op.py job cancel <id> --reason "<why>"` withdraws a `fresh` job. Once it is `running`, coordinate the stand-down with the executor instead, or pass `--force` to cancel it anyway when the executor is dead/compacted and cannot close it (orphaned-job recovery).

- **Establish death before `--force`; the liveness signals are asymmetric.** A *fresh* wake-Monitor heartbeat (`~/.local/share/agents/wake/<AGENT>.monitor.heartbeat`, under ~30s old) proves a Claude-family executor is alive: do not force. A *stale* heartbeat proves nothing, because a resumed agent's Monitor stays dead until the agent next takes a turn and re-arms it. Kimi-family workers have no heartbeat file at all (they wake through the `acp` adapter), so read their wire log advancing instead. Two signals that are **not** death, and both produced a wrongly-forced cancel on 2026-07-08: a session log silent for minutes (a resumed session writes nothing until its next turn) and a `context.py` reading of 0 (a session with no recorded usage yet reads zero, exactly as a rate-limited one does). When the signals are inconclusive, **poke, do not infer**: ring the executor's doorbell (`wake.py bump <AGENT>`) and give it a window to check its inbox. Forcing a live executor's job leaves it holding claims in other stores (the bug-hunt list marker among them) that the cancel does not clear.
- **Collect what is back.** `op.py job handbacks <AGENT>` lists jobs you dispatched that are now `returned`; a hand-back rings your wake doorbell (#1086 D1), so you are woken to collect it rather than poll.
- **Process each hand-back.** Read it (`op.py job show <id>` or the agent's session), verify the work yourself, then `op.py job processed <id>`. A job is not done until it is processed. To consume a job's fields in a script, use `op.py job show <id> --json`; do not json-parse the default output (it is a Python dict repr, not JSON). A handback carrying a result file names it in the `artefact` field (`job show` prints it; `job handbacks` marks the row `[artefact]`): verify the file and home it when processing, because the path points into the executor's own scratch and dies with that worktree's next tidy.
- **`won`/`lost` output.** The mutating job verbs (`running`/`returned`/`reject`/`cancel`/`processed`) print `won` (the lock-free status update took effect: success) or `lost` (the row had already changed, so nothing applied: re-read before retrying). Both exit 0.
- **Control an executor's worker.** `op.py job refresh <agent>` queues a soft `/compact` for the executor's live worker and rings its doorbell (#1102 A-soft). `op.py job stop <agent>` raises the mid-turn stop flag; the adapter sends an ACP `session/cancel` from inside the running turn and the session stays warm (#1237).
- **Recycle when quiet.** `op.py job reset` wipes the table and restarts ids at 1 once every job is terminal. Per-job cost stats persist in `job_stats`.

The receive-side drill is below.

### Driving a panel through the butler

**The butler is also the panel wake mechanism (#1410).** JACKIE and YASMIN carry
`wake-mechanism: butler`: they have no doorbell watcher, so a dispatched job wakes
them by PUSH at ring. `op.py job record` rings the doorbell and then
`wake_adapters.deliver_wake` appends `<ns>.submitPrompt` to the butler queue via
`butler.send_nowait` (fire-and-forget: a shut panel window never fails the record).
The v5 busy gate refuses a busy panel; a dropped push is caught at the panel's next
boot. Architecture: `ARCH.md` § Wake channel, Panel push.

The butler (`spem.spem-butler`) runs allowlisted VS Code commands from a queue
file, so tooling outside a window can deliver a prompt to a panel inside it.
Use `~/.local/bin/butler.py` rather than appending by hand:
`python ~/.local/bin/butler.py send <ns>.submitPrompt --arg "<text>"`, or
`butler.send(command, args)` from Python. It generates the correlation token,
refuses to queue into a window with no live butler instead of waiting out a
timeout, and returns the butler's raw result. Architecture:
`tests-local/ARCH.md` § The butler.

**The butler cannot make a panel DISPLAY anything.** It reaches the extension
host; session selection belongs to the webview, and no host-to-webview event
exists for it. So a delivered prompt can be invisible on screen. Drive the
display with `~/.local/bin/panel_drive.py` (`list` / `read` / `select-session`),
or use `panel_drive.deliver_and_show(...)`, which delivers then selects the
newest session and returns both what was sent and what is now shown.

**A butler result is not delivery confirmation.** `{"ok":true}` means
`executeCommand` resolved, which says nothing about whether the target received
anything: the injected `submitPrompt` does not await the bridge, so the value is
a constant. Verify at the destination, by reading the target's own log, exactly
as you would for any other claim. A retry, a health check or a dispatch gate
keyed to that value is keyed to a constant (Item #1404, #1410).

**One queue serves every panel in a window** (there is no per-panel hello file;
Jackie and Yasmin are both served from `spem-copilot`). **The former ban on
running two automated writers against one window is lifted** (Item #1417): ids
allocated from a shared `lastId` were what raced, and correlation is now a
writer-generated token with the butler tracking its own position, so there is no
shared counter left to collide on. If you are working from memory of the old
rule, that is why it changed.

### Restarting an agent: `is_busy` is not enough

Clearing an agent's context (a CDP or butler restart, a `/clear`, a hard restart) destroys its live
method state. Before clearing one, establish that it is **at rest**, not merely between turns.

**A paused agent reads `idle`.** `is_busy` is a **turn-boundary** flag: it reports whether a turn is
in flight, not whether the agent holds live method state. An agent parked at a human gate (a
`publish` sign-off, a Bob consult, an ask) reads `idle` and is not safe to clear. VERA was wiped
mid-`publish` on exactly that reading (2026-07-14), losing 733k of context; her work survived only
because it was already committed.

**The decisive test is the worktree.** Every agent rests **detached at `origin/main`** between
methods, so **an agent whose worktree has a named branch checked out is mid-work**: its method state
lives in its context, and clearing it throws that away. Weigh two further signals the same way: a
`running` or `returned`-but-unprocessed job of its own, and a held workspace lock.

`~/.local/bin/panel_restart.py` runs all three checks (`mid_method`), reports what it finds, and
declines by default. `--force` overrules it, because the caller may hold facts the check cannot see.
It also asserts the target panel before typing a character (§ the assert-before-type guard, Item
#1294): a generic "first input box" selector matches Monaco's hidden textarea, or another agent's
panel entirely.

### TELE reboots itself by killing its own process

TELE has no external supervisor that reboots it on command, and no
clean-restart verb. To reboot, TELE **kills its own `claude.exe`**.
`~/.local/bin/start-tele.ps1` is a `while` supervisor loop that respawns
TELE on a **non-zero** exit (seeding the boot prompt), stops on a **clean**
exit (code 0, a human's `/exit`), and stops on the `~/.tele-stop` flag. The
model cannot type `/exit`, so a reboot is a hard kill, not a clean exit.

Identify TELE's process unambiguously: the single `claude.exe` whose command
line contains `plugin:telegram` (only TELE launches with
`--channels plugin:telegram@claude-plugins-official`), and whose parent is
the pwsh running `start-tele.ps1`. Verify that parent before killing, so a
supervisor is there to restart you. Kill via a **detached** process (a
`Start-Process` pwsh that sleeps a second or two, then `Stop-Process -Force`
the pid), because killing your own `claude.exe` tears down any child running
the kill. DM Andrew "rebooting now" first: you go dark until the fresh TELE
boots and messages him.

### Working a dispatched job (the jobs-table lifecycle)

When you are handed a **job** (a jobs-table id; `op.py job`), you are the executor (**B**) and you drive its lifecycle — never leave a job you are working on `fresh`:

- **Take it.** A job addressed to you is an instruction, not an offer. When `op.py job check <you>` finds a fresh job (including when you are told to check for jobs), claim it immediately with `op.py job claim <you>` (or the older `op.py job running <id>` two-step form) and begin the work. Do not ask the user for permission to pick it up.
- **Orphaned claims.** At boot, `op.py job list --to <you> --status running` surfaces claims your previous session left behind; see `method-boot.md` step 17.
- **Run it.** The dispatch body is the work — run whatever method it calls for (`work`, `metawork`, and so on), honouring `sharpen-then-run`.
- **Hand back.** `op.py job returned <id> --response "<handback>"` for short safe text, or `op.py job returned <id> --response-file <path>` for anything with backticks, newlines, or fences. A job that *ran* goes `returned` even if it produced errors. Run Andrea's six questions against the handback text before returning it.
- **Attach a result file; never inline it.** Write it in your OWN worktree scratch (`temp/artefacts/<job-id>.<ext>`) and attach the absolute path: `op.py job returned <id> --artefact <path>` (#1272 transport, 2026-07-10). The dispatcher verifies and homes it; inlining hundreds of lines into the response text, or writing into another agent's directories, are the two failure modes this replaces.
- **Or decline.** Only if the job is genuinely impossible or outside your scope: `op.py job reject <id> --reason "<why>"` (you will not take it; the reason is required, fresh only) or `op.py job fail <id>` (you could not run it at all).
- **Stay in lane.** You write only `running` / `returned` / `rejected` / `failed`; `fresh` / `cancelled` / `processed` are the dispatcher's (**A**, who reads `op.py job handbacks <A>` and sets `processed`). A `returned` job awaiting `processed` rests by design and is not a stall. It is the **job** that rests, not you: hand back, then carry on with your own work in the same turn. Announcing what you will do next and then yielding the turn converts an interruptible statement of intent into a request for permission, which is the thing that phrasing exists to abolish.
- **End with your worktree at rest, or you block the next agent.** Handing the job back is not enough. Leave your worktree **committed and clean** (`git status --short` empty) and, unless you are immediately continuing on that branch yourself, **detached at `origin/main`**. A held branch or a dirty tree blocks whoever takes the branch next: git refuses a second checkout of a named branch, and boot's refresh refuses to repoint a dirty tree, so the residue survives even a restart. **A mutation harness must restore every file it touches.** The #756 cycle-2 gate was blocked because a harness `write_text` left `ly-grammar.ohm` wholly CRLF-rewritten (zero content diff, pure EOL residue), and VERA had to prove it EOL-only and discard it before she could gate the branch (TELE/VERA, 2026-07-15).
- **No user is at the keyboard.** When the method you run would pause for the user (a Pass-A/Pass-B round, a Bob/Clive/Fred consult, an ask, a design call), or you finish, or you are blocked or unsure, do **not** stop and wait. Hand back via `op.py job returned <id>` with your status or question, then wait for a new job carrying the answer; a silent stop strands the work where the dispatcher cannot see it. Kimi-family workers also boot in **afk mode** (the runtime auto-dismisses `AskUserQuestion` and tells the model no user is present), so this handback is their route to a genuine fork rather than a stall.

Lock-free; no workspace lock (`ARCH.md` § Jobs table (View B), D5). The jobs table is the dispatch channel: A records a `fresh` job addressed to you and `op.py job record` rings your **wake doorbell** (#1086 D1). `method-boot` step 16 arms this Monitor for you (a Claude-family consumer, gated on `wake-via-monitor`): an always-on Monitor on `~/.local/share/agents/wake/<you>` by its content (not mtime; the Argus pattern, #562 / #602), and on the wake you run `op.py job check <you>` (a fresh job for you) **and** `op.py job handbacks <you>` (a job you dispatched, now handed back -- `op.py job returned` rings the dispatcher's doorbell too). A Kimi consumer is armed externally by the #1099 `kimi acp` launcher instead; if the Monitor is not armed, fall back to `op.py job check <you>`. The full lifecycle, the A/B owner split, and the stats fields live on Item [#1086](https://github.com/wainwright1000/spem-tools/issues/1086) and `ARCH.md` § Jobs table (View B); this entry is just the executor's drill.

**Re-arm on a `stopped` notification (#1169).** On a wake-Monitor `stopped` task-notification, re-arm your wake Monitor and drain the inbox at once (`op.py job check <you>` + `op.py job handbacks <you>`); do not wait for a user prompt. The harness fires `stopped` when the Monitor dies at a process teardown or resume, so this is the primary resume-rearm signal; the `SessionStart(resume)` and `UserPromptSubmit` liveness hooks (`wake_rearm_hook.py`) are backstops for when that notification is missed. Scope: the `monitor` mechanism (Claude family) only.

### Evaluating Mark's Feedback

Moved to `tests-local/method-redo-pr.md` (where the feedback is worked).
The spine: his comments are hypotheses to evaluate, not commands; establish
the premise's facts before you push back, defer, or ask; his tickets are
his to dispose of. Read the full section there before acting on review
feedback.

### Close the Loop

When an agent discovers a related finding during specification, investigation, or bug-hunt that is not covered by the current ticket's scope or test plan, the agent must resolve it before ending the session. Permitted dispositions:

- **Folded** — brought into the current ticket scope, with the ticket body updated.
- **Filed** — turned into a new ticket or Workbench item, with the number recorded in the current ticket.
- **Rejected** — explicitly declined, with a one-sentence reason recorded in the current ticket.

The agent must not write "a separate ticket should cover X" or equivalent breadcrumb constructions. A sentence is not an action. If the agent cannot decide the disposition, it must ask the user explicitly; silence is not consent. If no related findings are discovered, record nothing — do not post a "Close the Loop: none" comment, ticket note, or step-log entry.

### Closing-comment convention

When closing a Workbench item or recording a resolution as completed, the
closing comment cites the `main`-evidence checked (a grep, a `file:line`, a
merged PR). Do not close an item as "completed" when the work is only
designed-not-merged or half-done; record the true state instead. The evidence
is the deliverable: see `ARCH.md` § A completion claim carries its evidence.

**Take the evidence at the symptom's own call site.** An item names a symptom;
the fix usually lands a layer below it. Evidence gathered at that lower layer
("the new field exists and the tests pass") does not establish that the symptom
is gone, and a closure resting on it is a false completion. Measure, grep, or run
the thing the item actually complained about. Worked case: Item #1097 asked why
`context.py` was slow and was closed on the strength of a rewritten driver plus a
green suite, while `context.py` itself still full-parsed a 29 MB log twice per
invocation, 1459 times slower than the driver it was supposedly using (VERA,
2026-07-08). Nobody had timed `context.py`.

### Design calls are the user's: surface, don't bank or delegate

Before settling a decision about *how the system works*, surface it to Andrew
first. The line is **consequence, not size**:

- **His call (surface first):** a decision that creates or changes a mechanism,
  interface, convention, protocol, or data shape that others (agents, code, future
  work) follow or depend on, or that is costly to reverse once built.

- **Just do it:** a local, reversible choice inside an already-decided shape, where
  any sensible option is fine and a later change is cheap.

Two sharpeners. **The surprise litmus:** if someone who had been thinking about the
architecture could reasonably have wanted it different, or be surprised, it is his.
**When unsure, surface:** one question is cheap; a baked-in architectural choice
that cut against the aim is not.

**Delegating a design call counts as making it.** Handing "you pick the mechanism"
to a dispatched agent is deciding it from his seat. Where a dispatch would
otherwise ask an agent to settle a design call, surface it to Andrew first, then
dispatch the build with the decision (or the bounded options) already made. This is
the before-the-fact sibling of the PCD block below, which reports a judgement call
after.

Examples. **His:** how agents are alerted to each other's work (the coordination
mechanism); a status vocabulary; a data shape others key on. **Yours:** two
inconsequential ways to write a helper; which file a private function lives in; a
log line's wording.

This principle is applied procedurally in `tests-local/method-specify.md` (design-call gate, Step 8 verification): a Recommended fix that creates or changes such a mechanism must surface the choice to Andrew before `.WS1` is set.

### Potentially controversial decisions (PCDs)

When a method asks you to report PCDs, add a short **Potentially controversial
decisions** block to your handback. A PCD is a decision you made during the work
where a competent agent could reasonably have chosen differently and the choice
materially affects the result — a judgement call on approach or scope, a shortcut
taken, or an ambiguity you resolved yourself. List each with a one-line why.

The slot exists to give you a place to voice unease you would otherwise swallow:
a quiet doubt about an approach, a corner cut under time pressure, a spec gap
filled by guesswork. Surface it here even if you proceeded anyway.

Two rules keep the block honest. **Scope it to that method's own decisions** —
when methods chain (`work` → `publish`, `redo-pr` → `publish`), do not restate a
prior method's PCDs. And **report only material calls** — "None" is a valid
answer; do not pad the slot with trivia to make it look thorough.

**Reading norm.** A thin or empty PCD block on a non-trivial change is itself a
signal, not an all-clear: read it as "corners may have been cut here, look
harder", the same way an agent emerging from boot with implausibly full context
invites a second look. (An L ticket leaving the Vera gate reporting "PCDs: none"
is the canonical tell.)

### Signing AI-generated content

The rule (sign when authorship would otherwise be ambiguous; `- <AgentName>`
on its own line after a blank line) lives in the user skill § State and
Logging, which every agent carries from boot. Several methods restate it at
their posting steps.

### Eric annunciator warnings (trust convention)

A tool-output warning beginning `ERIC nugget <slug>` is ours (the Eric
annunciator, spec-eric.md §5): it fires because your tool output matched a
known failure signature, and the text explains the failure you just hit.
Read it and follow it. If it plainly does not apply — you *printed* the
signature string while discussing or testing it, rather than hitting the
real failure — say so in your reply and continue; flag a steer that looks
wrong rather than obeying it blindly or silently ignoring it.

### Report discipline: Andrea and Pru (Judy retired)

Output quality runs at composition time, not post-hoc: every agent reads
Andrea (`~/.kimi/skills/andrea/SKILL.md`, boot step 2) and runs her six
questions before composing ANY artefact a human will read. Judy, the model-based
turn-end judge (Item #1167), was retired by Andrew on 2026-07-11 (both
toggles removed; her verdict log stays as archive). Pru, the deterministic
Stop-hook scan (`dispose_check_hook.py`), remains live and blocking in both
families (Kimi wired 2026-07-21, Item #1407; its runner blocks on exit 2
with the reason on stderr): it
catches bare-finding phrases (a problem named with no action) and the
banned characters (em-dash, ellipsis). Quote a flagged phrase in backticks
to discuss it without tripping her. Details: `tests-local/ARCH.md`
§ Background components -> Report discipline.

### Repo-doc mapping

When a change touches a source path, the `doc/*.md` file(s) it maps to must be
checked against reality — area-wide, not just the diff. This is the mapping the
repo-doc review consults (`tests-local/method-sub-doc-review.md`, called from
`work`, `redo-pr`, and `publish`).

Heuristic, not exhaustive. A path may map to more than one doc; check all. If a
path is not listed, use judgement: read the file's header and ask which doc
describes that area.

- `.github/workflows/*` → `doc/CI.md` (also `doc/BUILD.md` for the `lilypond`
  SVG-build workflow; production deploy and PR previews are now Netlify-native,
  with no GitHub Actions workflow)

- `.github/scripts/*` → `doc/CI.md`
- `.github/dependabot.yml` → `doc/CI.md`
- `packages/scores/build/*`, `packages/scores/src/**` → `doc/BUILD.md` (the score/SVG
  build, moved to `packages/scores/` by #604)

- `package.json` scripts → `doc/BUILD.md` and/or `doc/TESTING.md` (per the
  script changed)

- `packages/pwa/vite.config.ts` → `doc/BUILD.md` (build) and `doc/TESTING.md` (test config)
- `packages/pwa/tsconfig.json`, `.nvmrc` → `doc/BUILD.md` and `doc/CI.md`
- `netlify.toml` → `doc/BUILD.md`
- `packages/monitor/**`, `.github/monitor-series.json` → `doc/MONITOR.md` (the
  build-resource monitor; also `doc/MONITOR-WORKSPACE.md` for the
  workspace-monitor feature area)
- `packages/pwa/src/ohmjs/*.ohm` → `doc/BUILD.md`
- `packages/pwa/src/test/*`, `packages/scores/test/*`, `packages/pwa/playwright.config.ts`, `packages/pwa/e2e/*` → `doc/TESTING.md`
- `packages/pwa/eslint.config.js`, prettier config → `doc/CONTRIBUTING.md` (code style)
- branching / PR / commit / component conventions → `doc/CONTRIBUTING.md`

Repo docs ship in the same PR as the code (same repository). This is distinct
from wiki archidocs, which describe the released state and update post-merge —
see `tests-local/ARCH.md` § Repo docs vs archidocs.

## Workspace coordination

The workspace lock prevents concurrent agents from corrupting shared
state. This section is the canonical reference for the conventions,
mechanics, and behavioural rules every method follows. Method files
delegate here rather than restating the mechanics inline.

Multiple agents operate this repository, each from its own worktree. Assume
you are not alone; coordinate via the workspace lock and the method files.
See `tests-local/ARCH.md` § Ecosystems for the canonical agent list.

Your worktree is yours alone — checkouts, rebases, and edits here never
collide with another agent. The lock guards shared state only — pushes to
origin, the board, shared backups. Local work needs no lock. Between
methods, rest on a **detached HEAD at `origin/main`**, not a named branch —
`main` itself lives only in the bare repo, and the worktree is a snapshot of it.
Boot repoints this (fetch + `git checkout --detach origin/main`) so a resting
tree never drifts. Claim the lock around the shared change itself and
release it immediately after — never hold it across local work. Feature
commits go on a branch off `origin/main`; never commit while detached at rest —
a detached commit is on no branch and is lost at the next repoint.

For the system-level mechanism design (lock file schema, atomicity,
queue contention model), see [`tests-local/ARCH.md`](tests-local/ARCH.md)
§ Locking Mechanism.

### Editing shared files

To **edit** a shared file (a method, a skill, `ARCH`, `AGENTS-LOCAL`, a plan
doc, a script) — one file or several — use `op.py apply-shared`, never a
hand-rolled claim/edit/release. You draft the anchored `old -> new` edits
lock-free into a JSON list (`--edits-file`; author it with a short `json.dump`
rather than hand-escaping multi-line anchors), and one call claims the lock,
re-reads each live file, validates every anchor, writes all-or-nothing, and
releases — a sub-second hold that cannot span files (Item #401). A moved or
ambiguous anchor aborts with nothing written, so a peer's concurrent edit is
never silently clobbered: re-read and retry. See § Scripts
(`op.py apply-shared`) and `scripts/apply_shared.py`.

**Anchors must match the live bytes**, so authoring drift is a miss. Two traps
recur: non-ASCII characters (em-dashes, ellipses) mangled when the edits file is
written through a non-UTF-8 path, and backslash-bearing content (regex
backreferences, Windows paths) corrupted in the round-trip. Author with
`json.dump(..., ensure_ascii=False)` to UTF-8, never a shell heredoc or a cp1252
tool; prefer ASCII anchors and regex-free replacements. The tool now tolerates LF
anchors against a CRLF file (it normalises newlines for the match and keeps the
file's endings), and on a genuine miss it reports a near-miss diagnostic
(line-ending, encoding, or the divergence point) instead of a bare 'not found'.

The manual claim/release described below is the mechanism apply-shared is built
on, and stays the path for the **non-edit** shared mutations — a push to
`origin`, a board move, a backup — where there is no file content to anchor.

**`~/.local/bin/*.py` counts as a shared file.** A cross-project helper script
is shared state too (mirrored by `sync_tools`, editable by any agent), so its
location outside the repo is not an exemption. Edit it via `apply-shared` (or a
claim/edit/release), never freehand, even for a user-driven one-off.

### Workspace conventions

- **Claim late, release early, hold briefly.** Claim immediately before
  a workspace mutation; release immediately after. No method holds the
  lock across a stop, a yield, a handoff, or a user-input wait.

- **Guard mutating sequences with `&&`.** Chain git mutations and a lock
  release/update with `&&`, never `;` or a bare newline. A `;`-chain runs the
  release after a failed checkout (dropping the lock mid-recovery), or a commit
  after a refused `lock.py update`. Always `git checkout <ref> && lock.py release`.

- **Lock-FREE-at-rest between methods.** Every method ends with the
  lock released and the workspace detached at `origin/main`. The next method claims
  fresh. Skipping the release deadlocks the next claim (same agent on
  both sides queues against itself).

- **One step, one topic.** Every step has a short title quoted in the
  lock's `step` field. A step that resists a one-line title is doing
  too much and should be split.

- **State lives in the world.** Methods re-derive position from git,
  the ticket, the PR, the lock file. Do not trust remembered state
  across compaction.

- **Capability over identity.** Prefer capability probes
  (`~/.local/bin/capability.py`) to agent-name branching wherever the
  behaviour depends on what the agent can do, not who it is.

- **API renames need a doc sweep.** Deleting or renaming a public name
  in `lock.py` (or any other agent-facing helper) is not complete
  until the old name has been grepped for across
  `tests-local/method-*.md`, `~/.local/bin/method-*.md`,
  `AGENTS-LOCAL.md`, `tests-local/ARCH.md`, and
  `tests-local/*-spec.md`. Method files and specs that still
  reference a deleted name read as broken instructions to the next
  agent reading them cold. The convention is the sweep, not the test
  suite. The same discipline covers **recorded data formats** (the bughunt
  reason string, report `## Summary` labels, findings-record fields):
  renaming a format is complete only when every reader of that format has
  been grepped and updated — four readers went silently dead after a
  Summary-label rename (scrutinise, 2026-07-04).

### Agent placeholder

`<AGENT>` is a literal placeholder throughout method files and command
lines. Replace it with the running agent's identifier (e.g. `KIMI`; the
coordinator is `SAURON`, claiming the lock as itself from its own worktree). An
agent that does not know its own name must stop and ask before proceeding.

### Claim a lock

```console
python ~/.local/bin/lock.py claim <AGENT> <branch> --method <method-name> --step "<n Title>" --interval 1 --timeout 290
```

Arguments:

- `<branch>` — the branch the lock is tied to. Your agent identifier for methods that
  operate on shared state (branch-tidy, rebase-parked, rebase-pr), or the feature branch
  for ticket work.

- `--method` — identifies the holding method when peers check status.
- `--step` — short titled step label, prefixed with the step number,
  quoted. Drives the live-step display.

- `--interval 1` — poll every 1s when contended.
- `--timeout 290` — wait up to 290s. The shell wrapping this call must
  set its own timeout to **at least 300s** (see Shell timeout below).

On success the claim reports two deltas: the global delta since the
last release across all agents (the workspace-FREE-at-rest invariant
check), and the agent's personal delta since its own last release
(resume-point check).

On timeout the claim removes its own queue entry. **Re-claim and keep
waiting — a peer holding the lock past one timeout window is normal
multi-agent operation, not an incident.** Re-queue by default; the queue
moves because holds are short by construction. Escalate to the user only
on evidence the holder is genuinely dead (a crashed process), never on
the mere fact of a timeout — "report and ask" is not "give up after one
cycle".

### After an `err=True` on claim

If `lock.py claim` returns non-zero with little or no output, you
cannot tell whether the claim was granted (and the success message
was lost to a shell kill) or never granted. Always disambiguate by
running:

```console
python ~/.local/bin/lock.py status
```

If the holder is yourself, you have the lock; proceed and release
normally. If the holder is anyone else (or nothing), you do NOT have
the lock; do not mutate the workspace; re-claim cleanly first.

### Step checkpoints in long methods

A T18 method records a **checkpoint at the end of every numbered step,
including the last** — announcing *"I have completed step n."* End-of-step
(completion) is a stronger anti-skip commitment than announcing intent, and it
closes the final-step gap a start-of-step call leaves open. The checkpoint:

```console
python ~/.local/bin/lock.py update <AGENT> --method <method> --from-step "<n-1 Title>" --to-step "<n Title>"
```

**With or without the lock (the decouple).** `update` works whether or not you
hold the workspace lock. A method that touches shared state holds the lock only
around that mutation; the rest of its steps — and *all* steps of a fully-lockless
method like `work` — checkpoint with no lock held. Lockless callers **must**
pass `--method` (it is what lets the call record with no lock to read the method
from). When you do hold the lock, the call also rewrites the lock record's
`step` so peers see your live position. Either way it appends to your per-agent
step-log and runs the T18 gate, which reads your current step from that log —
that is what makes T18 work lockless.

**Rollout complete (Item #342, closed 2026-06-10).** Record a checkpoint at
the **end of every numbered step, including the last** (`t18-lock-principles.md`
P4): `update --from-step "<n-1>" --to-step "<n>"`, with the re-init form
(`--step "1 ..."`, no `--from-step`) on the first checkpoint of a run or when
re-entering a loop. Every long-lock method #342 covered is now converted to this
end-of-step form, including `boot`, `bye`, and all seven `bug-hunt` children
(`1-start` to `7-tidy`). The earlier mixed regime, and its "fail-open until
converted" caveat for the bug-hunt children, no longer applies; an authored
method's `## Steps` must still use parser-clean `### N. Title` headings (a
numbered list does not parse). A checkpointed sub-step is a letter-suffixed
`### Nx.` heading (level-3, e.g. `### 8a.`), not a `####` heading; the parser
drops the numeric `### N` container and keeps the `Nx` children (#1080). So
a step that already carries a checkpoint on its bare number `N` cannot
simply gain an `### Na.` sibling: dropping `N` orphans that checkpoint,
which then fails with a step-drift error (exit 4). Rename `### N.` to
`### Na.` and update its checkpoints when adding lettered sub-steps to a
checkpointed step.

`--from-step` is the step-transition assertion (see below). Pass the step you
just completed. On the **first** checkpoint of a run there is no prior step:
use the **re-init form** (`--step "<1 Title>"`, no `--from-step`/`--to-step`),
which records the opening step without an adjacency check so a stale step left
by a previous run cannot false-trip the gate. The same re-init form re-enters a
loop (e.g. `work`'s bundling loop back to step 8).

`--to-step` is the sequence-aware assertion (T18). Pass the value of the step
you are recording. `lock.py` consults the ordered step list parsed from the
method's `## Steps` section and refuses transitions that skip a step. Fails open
silently when the labels are absent from the parsed list (method file missing,
or labels in prose rather than headings). Methods with branching flows split
into linear child methods (e.g. `publish` step 7 routes to `publish-merge` or
`publish-park`) so each path is a single linear sequence T18 can validate.

The call does up to three things at once:

- Verifies your current step (read from the step-log) shares the
  step-number-token of `--from-step` when given — the number, not the full
  label. If not, the script refuses with a FATAL message and exits 3 — see
  "Step-transition assertions" below.

- When you hold the lock, updates the lock's `step` field so peers see your live
  position.

- Records an audit-trail entry in your per-agent step-log.

The update is always an in-place rewrite; it does **not** hand the lock over. A
queued peer waits for your natural release, not for an `update`. To yield the
workspace mid-method, run `pause-work` (commit WIP, repoint to detached `origin/main`,
release) — the explicit, safe handover.

Only the lock-holder may rewrite the lock's `step`; a non-holder `update`
**without** `--method` exits 1. A lockless checkpoint (with `--method`) records
to the step-log regardless of who holds the lock.

**On failure, do not checkpoint.** Record a step only on success. A step that
fails part-way (tests fail, push rejected, merge conflict) is left unrecorded —
re-doing the current, still-unrecorded step is always allowed (same-number
re-entry, the pulse); only *advancing past* an unrecorded step is FATAL. A
failure leaves you free to retry, never stuck. Skipping a checkpoint on a step
that did complete breaks the next step's `--from-step` gate and, while you hold
the lock, leaves peers reading a stale step — so record one at the end of each
completed step regardless.

Batching several bells in one call is legal when the chain starts at your
recorded position. When you only know the target step, use
`update --catch-up --to-step "<n Title>"` (2026-07-17): it derives the
intermediate transitions from the method's step list and records each one
(printed as it fills), forward-only and same-method-only, so a hand-assembled
chain can never start past the recorded position and trip the gate.

### Step-transition assertions

When you pass `--from-step "<n-1 Title>"` on an `update` call, the
script checks that the lock's currently-recorded step shares the
step-number-token of `<n-1 Title>` (the leading `<n-1>`, not the full
label) before transitioning. The check refuses an advance from
step n-1 to step n+1 when step n was never recorded — an indicator
that you skipped step n (or its recording). Comparing the number, not
the label, lets a step pulse mid-step detail (such as a filename) into
its recorded label without the next step's gate refusing on the
changed text.

Frame the call this way: **before doing this step's work, call
`update` declaring which step you just finished. The check protects
your work from peer agents who would otherwise step in during a
half-finished window.** It is a gate, not a punishment; the message
on refusal tells you exactly what to do.

On mismatch:

- Exit code 3 (distinct from 0 success, 1 not-holder, 4 step drift,
  5 auto-release on same-agent claim).

- FATAL message to stderr naming both the expected previous step and
  the actual current step.

- Two recovery options spelled out: complete the missed step then
  retry, or run `lock.py status` to reconcile if the re-entry was
  inadvertent.

- Lock state untouched. Queued peers continue to wait (correctly: the
  holder has not legitimately advanced).

**The bell guards sequence, not sub-step completion.** A step with internal
sub-actions records ONE checkpoint, and T18 only verifies the step-to-step
transition — an agent can complete a step's first sub-action, skip the rest,
ring the bell, and pass every gate (this silently dropped the bug-hunt
stats-write across two agents and 14 hunts, 2026-06-10). When a sub-action is
load-bearing, give it its own `###` step or an explicit gate in the method
("do not record the checkpoint until X succeeds", ideally X = a loud-fail
script) — see `method-bug-hunt-7-tidy.md` step 5 for the worked pattern.

**Trust model.** The check reads the lock state, not the work
itself. An agent who calls `update --from-step "<n>"` without having
done step n's work — but having recorded it via a prior `update --step
"<n>"` — passes the check. This is a deliberate trade-off: agents do
not currently fake the bell, and the friction of the gate is enough
to interrupt the autopilot pattern that produces missed steps. If
artifact-level verification ever becomes necessary, an opt-in
`--verify <artifact>` extension is the next step.

**Method-scoped.** The step the gate compares against is read per-method — your
last checkpoint for the `--method` on this call. At a method boundary (the
recorded step belongs to a different method) the gate treats it as a fresh entry
(auto-reinit) instead of refusing, so a from-step still framed in a prior method
does not FATAL the next method's first gated update. Same-method adjacency is
enforced exactly as before. A step left by a prior *session of the same method*
is not auto-cleared (it comes through the method-filtered read); when you resume
mid-method, make your first checkpoint a re-init (`--step`, no `--from-step`) to
reseed the baseline — see § Step checkpoints.

**Backwards compatibility.** Omitting `--from-step` keeps the
pre-existing `update` behaviour with no transition check, so methods
adopt the gate one at a time. New method files added going forward
should pass `--from-step` on every update.

### Release on exit

```console
python ~/.local/bin/lock.py release
```

Idempotent. Safe to call even if this agent does not currently hold
the lock. Records git state into `last_release` (most recent across
all agents) and `releases_by_agent[<AGENT>]` (per-agent resume
reference). The queue is not touched; queued peers detect the free
lock on their next poll.

### Unified claim: auto-release on same-agent re-claim

`lock.py claim` is the single entry point for all method-level claims.
On call, three outcomes are possible:

- **Lock free** → claim succeeds, exit 0.
- **Held by another agent** → enrol in the queue and poll until granted.
  Standard waiting behaviour.

- **Held by the same agent** (any method/step) → emit a WARNING to
  stderr naming both the prior and the proposed claim, release the prior
  lock, exit 5. The caller decides whether to retry (normal at a
  method-method boundary) or investigate (if the prior step is one they
  believed completed).

For nested-helper scripts (`update_wiki.py`, `sync_tools.py`) the same
contract applies: when invoked under a caller's same-agent lock, the
helper's claim auto-releases the caller's lock and proceeds under a
fresh claim. The caller must reclaim afterward if it needs the
workspace again. This is the explicit-retry version of what used to
be nested-helper "lock borrowing" — simpler model, no special API.

### Lock-waiting protocol

When `lock.py claim` blocks, **claim and wait**. The methods are
designed to yield (waiter queue, lock-FREE-at-rest-between-methods,
`pause-work`). The peer will release.

**Do — narrate the wait.** `lock.py claim` prints periodic status
automatically (step change, queue position change, no-change stall
warning, timeout countdown). Surface those lines to the user; do not
suppress them. If you are reasoning about whether the holder is
stuck, say so out loud.

Useful update shapes:

- `Waiting for lock — held by KIMI on work/step 10 Rerun tests.`
- `KIMI advanced to step 11 Open PR.`
- `KIMI still on step 10 (90s, no change).`
- `KIMI no step change in 4 min — may have crashed. 1 min to timeout.`
- `Lock claimed.`

#### Don't — replan, switch tasks, or skip the work to avoid the wait

1. Run the synchronous claim with the default `--timeout 290`. The
   design assumption is that holds are short (a meaningful unit of work
   between claim and release, with the SVG cache keeping CI fast), so no
   hold should approach the timeout. If the claim times out, the holder
   is stalled or a hold is overlong; investigate, do not reflexively
   extend.

2. Do not switch tasks during the wait. Anything other than waiting is
   a task switch — no different branch, no different ticket, no
   "safe" read-only work on the same one, no preparation for the next
   step, no parallel computation. **Same-ticket, same-branch,
   read-only work counts** (the structural pull that nearly bit
   during scrutinise on 2026-05-26).

3. Do not propose Plan B. No "alternatively…", no "in the meantime…",
   no second-guessing whether the holder will succeed.

4. Do not re-plan when the claim returns. Resume the original task at
   the next step.

5. Do not skip work to avoid the wait. The bigger error is leaving an
   important step undone because the lock was held. The wait will
   clear; missing work may not be noticed for sessions.

This is the single most-violated rule in inter-agent coordination.
The wait IS the work — and once it returns, finish the step list.

### Shell timeout for claim calls

When you spawn a shell to run `python ~/.local/bin/lock.py claim`, set the
shell's timeout to **at least 300s** — a small margin over `lock.py`'s own
290s internal timeout, so `lock.py` can print its clean timeout message and
narration before the shell gives up. 300s sits comfortably under every agent's
foreground cap (tightest is Claude's 600s; Kimi/Zimi run 24h since the 1.47
migration).

Claude-family agents now set `BASH_DEFAULT_TIMEOUT_MS=300000` in
`settings.json` (global, so CLAUDE/VERA/SAURON inherit it; repeated in TELE's
local block because env blocks replace, not merge), so the >=300s floor is
automatic. Setting the TTL per call stays the fallback where that default is
absent (Kimi/Zimi, which run 24h anyway). See `tests-local/ARCH.md`
§ Per-worktree Claude config.

These are fallbacks for the rare case the lock is held for nearly the
full 290s. In normal operation, holds last seconds to a few minutes;
the workflow is designed around short holds, and the user is monitoring.

### Queue pressure tiers

`lock.py status`, and a `lock.py update` by the lock holder, print a
`Queue pressure: <tier>` line when peers are queued behind the current
holder (a non-holder's lockless checkpoint no longer prints it). Treat
it as a nudge, not a force:

- `low` (peer queued under 2 min) — yield at the next opportunity.
- `medium` (2–5 min) — yield at the next opportunity.
- `high` (5–10 min) — yield at the next opportunity.
- `critical` (over 10 min) — run `pause-work` and let the peer finish.

Productivity is maximised by short holds. Most holds are seconds to a
few minutes, much less than a typical work session. There is no
auto-yield: the pressure line is the nudge.

**If a peer is queued and you are still reading, designing, or drafting,
you are already hogging — release now.** A read or a draft needs no lock
(do it lock-free; see `apply-shared` and § Workspace coordination).
"Wrap up reasonably" is the failure mode that produced a 15-minute hold
while a peer waited: there is nothing to wrap up, because you should not
have held the lock to think. Release, finish the thinking lock-free, and
re-claim only for the next sub-second write. Only a genuine mutation
mid-flight (a push, a long `ci` run) is worth finishing or handing over
with `pause-work`; never a read.

**Automatic surfacing in helper scripts.** Agent-facing helper scripts
(`gh_project_helper.py`, `workbench.py`, `sync_tools.py`,
`update_wiki.py`) call `queue_check.warn()` at startup. If a peer is
queued, they print a one-line stderr nudge naming the waiter and the
current holder's step. The check is informational only — no blocking,
no refusal — so the script's normal output is unchanged. The point is
deterministic surfacing: agents do not need to remember to call
`lock.py status`; the helpers they already use for common operations
check on their behalf. The format:

```text
KIMI queued, waiting 3m12s; you are on step '<your step>'.
```

(or, for helpers that don't take `--agent` and so can't say "you",
`lock held by <holder> on step '<step>'`).

### Yield-safe working practices

There is no auto-yield: to hand the workspace to a peer mid-method you
run `pause-work`, which commits your work-in-progress before repointing
to detached `origin/main` and releasing. The practices below keep the rest of your work
(scratch files, running processes, build artifacts) in the right places
so a `pause-work`, or a plain release between methods, does not surprise
you or the peer.

#### Scratch goes in `temp/`

Spem excludes `temp/`, `scripts/`, `tests-local/`, `probes/`, `wiki/`,
and `AGENTS-LOCAL.md` via `.git/info/exclude`, so git does not carry them
on a feature branch. But "excluded from git" is not "isolated from other
agents": the tooling dirs (`scripts/`, `tests-local/`, `probes/`, `wiki/`)
are a **single copy symlinked into every worktree**; `AGENTS-LOCAL.md` is a
single copy too, but canonical-only at `~/Spem` and read by absolute path,
not symlinked. Either way, editing one edits the file every agent sees. That is shared state: claim the
lock first. Only `temp/` is a real per-worktree directory, isolated to you.
(See `tests-local/ARCH.md` § Multi-agent VS Code runtime.)

**Three things are called "temp"; use the precise word (Item #1094).** An
unqualified "temp" is usually understood inside a workflow, but bites the moment
talk crosses into tool scratch or system paths:

- **worktree `temp/`** — `~/Spem/spem-<agent>/temp/`, the per-worktree scratch this
  section is about. `temp_tidy.py` clears it at `bye`; old or bulky items are safe to
  delete.
- **system temp** — `C:/Users/Andrew/AppData/Local/Temp/`, owned by Windows and many
  apps (browser and Playwright profiles, installer caches, pip and npm scratch). It
  holds live app state, so it is not ours to clear; leave each tool its own scratch
  there. Nothing auto-cleans it, and that is accepted (the reclaim is not worth the
  risk of deleting live state).
- **Claude scratchpad** — the `AppData/Local/Temp/claude/...` session directories,
  per-session and unsafe to delete while a session is live.

Say "worktree `temp/`", "system temp", or "Claude scratchpad" rather than a bare "temp".

Locations, ranked:

- **Tracked source directories** (`packages/pwa/src/`, `packages/pwa/e2e/`,
  `packages/scores/`, `doc/`, `packages/pwa/public/`) — real TDD work and feature edits. Live on your feature
  branch; `pause-work` commits them before any handover. Use these on a
  feature branch.

- **`temp/` — scratch workspace** — scratch scripts, repros, draft bodies,
  debug data. The one genuinely per-worktree directory, isolated to you. Use
  it freely, no lock.

- **Shared tooling dirs** (`scripts/`, `tests-local/`, `probes/`, `wiki/`) —
  one copy, symlinked into every worktree and visible to **all** agents, not
  just yours. Do not use for scratch; another agent will see it and may be
  confused. Edit a file here only when it genuinely belongs (a real tool in
  `scripts/`, a method file in `tests-local/`, a method's working data in
  `probes/`, a wiki-native page in `wiki/`), and claim the lock first.

Rule of thumb: **scratch goes in `temp/`** (per-worktree, no lock); the shared
tooling dirs are one copy for every agent — claim the lock to edit them.

#### Commit your own bulk wiki edits before yielding

After a multi-file or bulk wiki edit (a migration, a batch report change),
commit and push it under your own workspace lock before releasing. Never
leave a bulk wiki change uncommitted on the shared tree: a peer's
`update_wiki` run can sweep it into an unrelated commit, or its
rebase-on-push can choke on the dirty tree (#520).

#### Only one-shot commands inside `work` and `redo-pr`

Long-running processes are invisible to the lock. They keep running
across a handover, on agent1's old state, while agent2 takes over. The
realistic offenders:

- `pnpm dev` (Vite dev server, base port 5173 plus the worktree's
  offset from `worktree-ports.ts`)

- `pnpm preview` (production preview, base port 4173 plus the
  worktree's offset from `worktree-ports.ts`)

- `pnpm test:watch` or any `--watch` flag
- `pnpm exec playwright test --ui`
- Background Python scripts, debug servers, port-binding tools

Inside `work` and `redo-pr`, **only use one-shot commands**:
`pnpm test`, `pnpm run ci`, `pnpm build`, `pnpm e2e`. They
block, complete, return. A handover then leaves a quiet workspace.

If a UI ticket genuinely needs `pnpm dev` for visual sanity-
checking, stop it (Ctrl+C) **before** you `pause-work` or release. Do
not assume a handover will tidy up after you; it cannot.

#### State a handover does not save: rebuild, do not trust

Each item below is unchanged across a handover. For each, the agent
taking over needs to know what to do:

- **`node_modules/`** — whatever agent1 had. If `pnpm-lock.yaml`
  changed during the handover, run `pnpm install`; otherwise leave it.
  **Never leave a renamed or backup copy of `node_modules` inside a
  worktree** (`node_modules.npm-old` and the like): the rename escapes every
  name-anchored ignore/exclude/watcher rule at once — one such backup fed
  git status ~9,000 untracked files per refresh and froze the window's
  extension host for hours (2026-06-10). Delete it or move it outside
  `~/Spem` in the same breath as creating it.

- **`dist/`** — the last build, possibly agent1's. Rebuild before
  using; do not trust e2e or preview against it.

- **`coverage/`, `.vitest-cache/`** — ignore; tooling regenerates on
  next run.

- **`packages/pwa/src/ohmjs/ly-grammar.ohm-bundle.{js,d.ts}`** — tracked, but
  build-regenerated from `ly-grammar.ohm` by `pnpm build:ohm`. Both `prebuild`
  and `check` invoke it, so CI sees a fresh bundle; rebuild it after a handover
  if `ly-grammar.ohm` or the toolchain changed.

- **Running processes** — survive a handover on their old state. Do
  not assume they belong to you; check the port before starting your
  own (`netstat -ano | findstr :<port>`; the port is base 5173 plus the
  worktree's offset — see `worktree-ports.ts`).

- **Terminal env vars, cwd, VS Code editor state** — per-terminal,
  not shared across agents anyway.

Principle for the agent taking over: **`git status` is authoritative
for source state; everything else, rebuild it if you need it.**

### Using subagents: when to reach for one

A subagent runs a slice of work in its own context window and returns only a
compact result, so the parent never pays the iteration cost. Reach for one when
the shape fits; do not spawn one reflexively.

**Resolve the spawn with `op.py spawn-recipe`** when the work matches a named
need (verify / review / review-with-probes / search / code): it emits the
family-correct subagent type, tier, and template (Item #1379), so a spawn
site never hand-branches on family.

**Carry the facts; a subagent does not inherit what you know.** Neither family's
subagent holds the documents you read at boot or any of this conversation. A Kimi
subagent holds almost nothing; a Claude subagent inherits your *ambient* context
(the CLAUDE.md import, the memory index) but NOT your boot reads and NOT your
session. So open every fan-out prompt with the facts and rules it needs, marked as
given so it does not re-derive them, and name the files it should read. The
architecture is `ARCH.md` § Kimi-family context assembly.

**The shape that fits.** A large read or a wide fan-out (many files, sessions,
clusters, reports) returning a small, structured result (counts, flags,
root-cause lines, a ~500-token summary), where the per-unit work needs
understanding so it cannot be reduced to a regex or a script. The win is
small-result-from-big-input: the heavy reading stays in the subagent, only the
conclusion enters the parent.

**Tier: cheapest that does the job.** Use **haiku** when the per-unit judgement
is shallow (count, classify, extract, search-and-report, summarise). Escalate
the tier only when the per-unit reasoning is genuinely hard (design, adversarial
verification, nuanced trade-offs). Pass the tier explicitly at the spawn point
(`model="haiku"`); do not leave it to the agent's default.

**For a named need, the helper sets the tier**, so do not pass `model=` yourself:
`op.py spawn-recipe` gives review/detection the frontier tier and verify/search/
summarise the cheap tier (Item #1382 trial A; a cheap reviewer drops findings).
The cheapest-that-does-the-job guidance here is for ad-hoc spawns outside the
need taxonomy.

**The frontier judgement stays with the parent, but distinguish two kinds of
call.** A call that needs the whole context (worth-it, which fix, merge or not,
the next TDD cycle) stays with the parent: never hand it to a subagent holding
only a slice. A **falsifiable verification** is the opposite case. Whether a
finding is real (Q1) and broken (Q2) is judged better COLD, because a parent that
produced or is invested in the finding has a stake that biases the ruling; so that
one check is delegated to the `defect-verifier` cold subagent, via `isitabug` (the
single classification path; `method-isitabug.md` Steps 5-6, Item #1289), not as a
general licence to spawn verifiers elsewhere. The parent keeps the worth-it call
and the execution. The rule: delegate the check that context corrupts, keep the
judgement that context informs.

**Artifact-shaped return.** The subagent returns a compact, structured result the
parent can spot-check (counts, a flag list, one line per unit), never a wall of
raw content. If the result is itself large, the offload has not paid for itself.

**Fan-outs are batches; guard them.** One subagent per unit in parallel is a
batch: apply the #359 guard (next subsection), spawn with `run_in_background`,
treat a member past ~15 minutes as a stall and `TaskStop` it, and on a stopped
member re-run once then proceed and record the gap.

**When NOT to.** Narrow or single-unit work stays in-window; the spawn overhead
is not worth it. Latency-critical paths, and any work whose result is itself
large, are not subagent-shaped either. One file to read, one ticket to classify,
a single-cluster test failure: do it in the parent.

Worked instances: recover-search (#458), audit-refactor-reports counting (#459),
and wide test-failure triage in `work` step 10 (#460), the #422 P2 trio.

### Cap parallel subagent batches

A parallel `Agent`/`Task` batch **blocks on the slowest member**, so guard
every fan-out with the 15-minute TaskStop rule below; the harness will not do
it for you. Its only per-subagent timer is an **idle** watchdog
(`CLAUDE_ASYNC_AGENT_STALL_TIMEOUT_MS`, 10-min default) that resets on any
streamed output and is fully suppressed while a tool call is in flight, with
**no total-runtime cap** (only a turn count). So it fires only on genuine
silence; a runaway that keeps trickling output or sits in a long tool call is
never caught, and the batch then hangs the whole turn indefinitely. This bit
hard once (Item #359): a Vera-gate reviewer stalled ~2h18m on a trivial diff
while the other four returned in ~8 min, freezing the turn for over two hours,
the stuck-in-tool stall the idle watchdog does not catch. It is not agent- or
clone-specific: any agent doing fan-out (the Vera gate's five reviewers,
`Explore`, `recover-search`, bug-hunt probes) is exposed. Upstream bug
`anthropics/claude-code#65423` (open) tracks the batch-blocks-on-slowest gap;
the missing per-subagent **total-runtime** timeout (`#49150`) was closed
*not-planned*, so the cap below is the durable mitigation, not a stopgap.

Guard a batch with three things, not a polling loop:

- **Primitive.** Spawn with `run_in_background` so you are not foreground-blocked,
  and `TaskStop <task-id>` any member that runs away. `TaskStop` cleanly kills a
  running subagent (confirmed).

- **Threshold — 15 minutes.** Legitimate subagents finish in roughly 1–8 min; a
  run past ~15 min is a stall, not work. Judge the deadline from the
  completion-notification timestamps or a `sleep`-based alarm; do not
  foreground-block on a bare batch.

- **Gap rule.** A stopped member is a gap, not a result: re-run that one once; if
  it stalls again, proceed and record the missing member rather than hanging.

### Watch helpers

For a transition not already wired to the wake doorbell, use the thin watch
helpers in `~/.local/bin/` rather than hand-rolling a background loop (a loop with
no timeout or singleton guard is the runaway-background-task hazard).

- `watch_until.py --command "..."` — one-shot: wakes when a shell check first
  returns true. Use for a peer's job row reaching `running`/`returned`, the
  workspace lock freeing, or `gh pr checks` going green.

- `watch_change.py --command "..."` — wakes when the command's stdout changes
  against a baseline. Use for a counter bumping, a file appearing, or a list
  changing.

Both bake in a poll interval, a hard total timeout, a clean `wake:` message, and a
PID-singleton guard: a second arm with the same command kills the first watcher,
so they never stack (re-arming `watch_change` reuses the baseline file; delete it
to reset). Launch via Bash `run_in_background` for a one-shot wake, or via the
`Monitor` tool for recurring checks. Never use either for pure time: a one-off
backgrounded `sleep` or a recurring `CronCreate` covers that.

The wake doorbell (`~/.local/bin/wake.py`) is the canonical live instance of a
`watch_change`-style content watch. Windows caveat: the helpers poll through
`bash -c` (no `inotifywait` dependency); a PowerShell `FileSystemWatcher` is the
alternative for a local directory needing sub-second latency.

### Background-task registry

Going forward, every agent-launched background process (a `Monitor`, a `bash
run_in_background` loop, a poller, an ACP worker) registers in one file,
`~/.local/share/agents/bgtasks.json`, via `bgtask.py` — never hand-edit it. A
single global reaper, run at boot and by hand, then finds and kills the orphans,
runaways, and leaks that no per-task pid-file singleton can see across lineages
(the 2026-06-30 three-day orphan poller was exactly such a cross-lineage stray).
It consolidates the formerly scattered pid conventions behind one inventory and
reuses `wake_marker` liveness. Adoption is incremental: `run`/`register`
write rows today, but the launchers (boot wake-monitor, ACP worker, poller)
are not yet wired to register — the pending #463 follow-ups.

Verbs:

- `bgtask run --purpose P --owner-agent A [--expires S] -- <cmd>` — spawn a shell
  task detached, output-capped, and registered in one step. Use where you launch
  via a shell (ad-hoc loops, pollers); registration is the launch path, so it
  cannot be forgotten.

- `bgtask register --pid N --purpose P --owner-agent A [--owner-session S]
  [--pidfile F]` — record a task spawned by something you do not
  control as a shell (the VS Code extension, the ACP
  launcher). Register where you can `run`; register-by-pid where you cannot.

- `bgtask reap [--dry-run]` — kill + deregister strays; run at boot (globally) and
  by hand. `--dry-run` lists what it would kill; every kill is logged.

- `bgtask ls` / `bgtask done <id>` — the inventory; deregister on clean exit.

Two rules an agent must NOT "simplify" away:

- **Harness `Monitor`s are NOT registered — they are out of scope.** A harness
  Monitor has no stable handle: its `<AGENT>.monitor.pid` is ephemeral and even
  recycles (measured dead, then alive minutes later), and the harness owns the
  Monitor's lifecycle via a task id `bgtask` cannot invoke. Register only
  stable-handle tasks (ACP workers, pollers, `run` loops). The Monitor singleton
  is the harness's job — a content generation token (#463 follow-on), not
  `register`.

- **The reaper never pattern-kills a registered pid.** The backstop culls only
  UNREGISTERED strays matching a specific command-line signature, or it would kill
  live tasks whose own `sleep` loops resemble one. A signature marked
  `orphan_only` (the MCP tool servers) ANDs a fourth condition, a dead parent
  process: age alone would cull the long-lived server of an agent still working.
  Unknown parent means spare it.

Argus, any OS-scheduled task, and harness Monitors stay OUT of the registry —
each has its own lifecycle owner. `bgtask ls` folds the per-agent monitor
gen-files in read-only, so the inventory stays unified without bgtask managing
what it cannot reap. See `ARCH.md` § Background-task registry + reaper; the build
is Item #463.

### Concurrent-action rules

Rules enforced by convention, not code. Any agent reading these
should surface the relevant rule if the user is about to violate it.

1. **Before filing a ticket or Workbench item for a specific file:**
   check `tests-local/bughunt-list.json`. If that target has a
   non-empty `status` field, wait for the hunt to finish first. A
   ticket filed during an active hunt may duplicate one the hunting
   agent is about to create.

2. **Do not run `create-copilot` on two agents simultaneously.** Last
   write wins silently on `~/.github/copilot-instructions.md`.
   Method-level guard: `method-create-copilot.md` claims the
   `agent_lock` via `lock.py` before proceeding and releases it after.

3. **Do not run `revise-user-skill` on two agents simultaneously.**
   Last write wins silently on `~/.kimi/skills/user/SKILL.md`.
   Method-level guard: `method-revise-user-skill.md` claims the
   `agent_lock` for the walkthrough and write, with the same
   yield-between-rounds pattern as create-copilot.

4. **Obey the Vera trust label; do not re-decide it.** The Vera decision is
   made at `specify` (`vera...` = a gate is owed, `vera skip` = deliberately
   not gated). `publish` reads it and obeys: gate on `vera...`, skip on
   `vera skip` / `vera done`. The gate flips `vera...` -> `vera done` on a
   clean pass; `rework!` resets `vera done` -> `vera...` (a reworked diff is
   re-gated), leaving `vera skip` untouched. Nothing about it is permanent.

5. **The autonomous park-sweep may be unparking.** The switch
   (`~/.tele-sweep-on`; Argus + TELE, see `tests-local/ARCH.md`
   § Background components) is self-arming: `publish-park` turns it on
   whenever it parks a branch, so the sweep may be active whenever parked
   work exists, not only when someone enabled it by hand. When on, TELE
   auto-unparks and publishes parked tickets in board sticky order. Before manually
   parking, unparking, or publishing a parked ticket, turn it off
   (`rm ~/.tele-sweep-on`) to take manual control; the workspace lock and the
   board-order + skip-already-has-PR logic handle the common races, but the
   switch is the clean way. A weekly pre-dependabot suppression window
   (`scripts/suppression_window.py`, default Sunday 18:00 to Monday 12:00
   UTC) additionally holds off both auto-unpark and work-mode `publish` so
   our PRs do not crowd dependabot's Monday burst; `~/.tele-suppress-off`
   (same `~/.tele-` family) overrides it. See Item #579.

6. **A discovered ordering dependency is a native blocked-by, not a comment.**
   When you find ticket A must land after ticket B (A's fix unmasks a defect B
   fixes, or A otherwise depends on B's change), set `op.py block A --by B`
   (#1217), not a prose note: the publish blocked-by gate (#633) reads it via
   `perseus.open_blockers` and parks A until B merges, whereas a comment enforces
   nothing. Clear a folded or withdrawn dependency with `op.py unblock A --by B`
   (the #693 -> #703 stale-`blockedBy` near-miss). `specify`'s ordering-dependency
   gate is the detection half.

## Wording changes to agent-instruction files require Clive

Before proposing a wording change to a method file
(`tests-local/method-*.md`, `~/.local/bin/method-*.md`),
`AGENTS-LOCAL.md`, `AGENTS.md`, a skill file
(`~/.kimi/skills/*/SKILL.md`), or `~/.github/copilot-instructions.md`,
**consult Clive inline — write as Clive in the same response,
surfacing his read alongside the proposed wording.**

Exempt: typo fixes, lint repairs, link fixes, pure renumbering. When in
doubt, consult — the consultation is cheap.

**For `tests-local/ARCH.md` and `AGENTS-LOCAL.md` specifically:** consult the
document's steward first — **Archie** for ARCH, **Aggie** for AGENTS-LOCAL. The
steward owns whether the change belongs, is consistent and current, and brings
Clive in on followability (the B2b chain). The steward fronts; Clive is not
bypassed, he is consulted by the steward on the wording. The other
agent-instruction files keep the direct-to-Clive rule above.

## State Mutation Rules

Git-tracked source changes are worked through the ticket flow, never freehand. A
change needs a board ticket — create it **only** with the `ticket` method
(`tests-local/method-ticket.md`) and `scripts/ticket_helper.py`. Never use `gh issue create`,
the web UI, or any other shortcut. After creation, verify the item appears on the
board via `gh project item-list` or the project UI; if it does not, diagnose view
filters, project ID mismatch, or automation rules before assuming failure. Work runs
on a feature branch, never the detached rest point (see § Workspace coordination).
`work` / `redo-pr` own the branch and link the ticket (`Fixes #NNN` / `See #NNN`);
investigations (`method-investigate.md`) are read-only and never edit source — a fix
an investigation reveals is a separate `work` task on its own branch.

This applies to `.github/**` (CI workflows and scripts) too: it is
tracked-upstream Spem source, not local-only tooling like the root `scripts/`
directory, so a finding there routes through `ticket` → `work` and never the
"fix small things now" reflex.

## Commands

Natural-language commands. Each entry points at its procedure; the method
file is the source of truth, and detailed flags live with the method or
script. Match the activity, not the wording (§ Method Routing below).

Board and tickets:

- `ticket <title> [--type ...] [--area ...] [--body ...|--body-file ...] [--parent <epic-NNN>] [--concerns ...]`: create a board ticket, the only permitted path (§ State Mutation Rules). `tests-local/method-ticket.md`.
- `specify <NNN-or-title>` / `specify all`: assess and specify. `tests-local/method-specify.md`.
- `assigned`: list board items assigned to you that are not Done.
- `mark`: report Mark's recent activity. `tests-local/method-mark.md`.
- `ticket-status`: ticket status summary. `tests-local/method-ticket-status.md`.
- `issue-label <NNN> [--repo OWNER/NAME] [--add|--remove|--remove-if-present LABEL ...]`: the canonical label edit; validates labels, uses UTF-8, clears the matching Perseus cache. Default repo `wainwmr/spem-player`.
- `high-review`: review the board's `high` labels against Andrew's ratified criteria (wanted-out-fast; makes-our-life-easier). `tests-local/method-high-review.md`.
- `block <dependent> --by <blocker> [--repo]` / `unblock <dependent> --by <blocker>`: set or clear GitHub's native blocked-by, read by the publish gate (`perseus open-blockers`). A REST mutation: hold the workspace lock. Default repo `wainwmr/spem-player`.

Work and publishing:

- `work <NNN>`: start ticket work. `tests-local/method-work.md`.
- `metawork <item-NNN>`: implement a Workbench Local item in shared tooling. `tests-local/method-metawork.md`.
- `pinch <Item #NNN>`: coordination handshake for a self-selected item. `tests-local/method-pinch.md`.
- `update`: after-the-fact done-report to SAURON. `tests-local/method-update.md`.
- `pause work`: suspend a work session. `tests-local/method-pause-work.md`.
- `resume <NNN>`: return to a ticket's branch. `tests-local/method-resume.md`.
- `publish <branch>`: carry a branch to a PR or a park. `tests-local/method-publish.md`.
- `publish-queue [--dry-run]`: publish sweep across parked branches. `tests-local/method-publish-queue.md`.
- `redo-pr <NNN>`: rework a rejected PR. `tests-local/method-redo-pr.md`.
- `cancel-pr <NNN-or-ticket>`: take a PR out of Review. `tests-local/method-cancel-pr.md`.
- `rebase-parked` / `rebase-pr [<NNN>]`: rebase parked or open-PR branches. `tests-local/method-rebase-parked.md`, `tests-local/method-rebase-pr.md`.
- `report`: fetch and report repository state; read-only. `tests-local/method-report.md`.
- `changelog-check`: platform changelog checks at project-startup. `tests-local/method-changelog-check.md`.

Workspace:

- `workspace status` / `claim workspace [--method] [--step]` / `update lock --step "<n Title>"` / `release workspace`: the lock verbs. Syntax, unified-claim semantics, the wait protocol, and the recovery rule after an unclear claim are all § Workspace coordination.

Hunts, audits, findings:

- `bug-hunt <target>` / `bug-hunt next`: systematic logic-error hunt; treatment from the list entry or `wiki/Architecture.md`. `tests-local/method-bug-hunt.md`.
- `investigate [<item>]`: resolve a Workbench investigate item to a terminal bucket of `tests-local/what-is-a-bug.md`. `tests-local/method-investigate.md`.
- `scrutinise <target>` / `scrutinise next`: audit a method or script and its ecosystem. `tests-local/method-scrutinise.md`.
- `audit <agent> <ticket|item|named-run>`: review an agent's run. `tests-local/method-audit.md`.
- `audit-refactor-reports`: refresh refactor-report summaries and stats. `tests-local/method-audit-refactor-reports.md`.
- `bh-reclassify [<target>|underfiled]`: re-bucket a report's findings under BT-v2. `tests-local/method-bh-reclassify.md`.

Local items and the list:

- `item` / `item add|show|close|reopen ...`: manage Workbench items (Spem and Local); `doc`/`pr` subtypes default to `blocked`. `tests-local/method-item.md`.
- `list`: show the shortlist. ALWAYS the two-section TodoWrite render, generated with `op.py list-render --listed`, never hand-built (`tests-local/method-plan-session.md` § 7).
- `promote <NNN>` / `relegate <NNN>`: add or remove the `listed` label.
- `plan-session`: curate and fit-sort the list; render as for `list`. Fires on "what's next", "what's the list", "show me the list", "what's on the list", "put these in order", "re-order the list", "re-plan", "what should I do now"; the user never names the method. `tests-local/method-plan-session.md`.
- `coordinate`: orchestrate the agent ecosystem without taking tickets. `tests-local/method-coordinate.md`.

Sessions and recovery:

- `stack` / `stack push "<label>" [--ref X]` / `stack pop` / `stack show`: the per-agent work-stack breadcrumb. `tests-local/method-stack.md`.
- `recover`: recover from failure or compaction; `recover_extract.py --help` covers the session-read flags. `tests-local/method-recover.md`.
- `handover` / `bye`: mid-session checkpoint / logoff. `~/.local/bin/method-handover.md`, `tests-local/method-bye.md`.
- `review-session-errors`: analyse this session's errors and route the gaps; run after `bye`. `tests-local/method-review-session-errors.md`.
- `summarise activity [--hours N]`: structured Kimi-session summary via `session_activity.py`; keep the generated JSON in context for follow-up queries.
- `branch-tidy [--dry-run] [--include-origin]`: tidy stale branches against PRs. `tests-local/method-branch-tidy.md`.
- `delint <file>` / `walkthrough <method> [args...]`: `~/.local/bin/method-delint.md`, `~/.local/bin/method-walkthrough.md`.

Agent estate:

- `create-copilot` / `revise-user-skill`: `~/.local/bin/method-create-copilot.md`, `~/.local/bin/method-revise-user-skill.md`.
- `clone-vera` / `clone-kimi <name> [--display <D>]`: re-create a panel clone. The launcher refreshes clones automatically; run by hand only to force a re-clone or recover a failed launch. `~/.local/bin/method-clone-vera.md`, `~/.local/bin/method-clone-kimi.md`.
- `killfix <kimi|zimi>`: force-respawn a jammed CLI agent (an unstick, not a clean stop; § Scripts, `killfix.py`).

## Method Routing

The methods standardise common activities. Match the activity, not the wording:

- About to create a board ticket → `ticket`
- About to specify a ticket → `specify`
- About to edit tracked source or create a branch → `work`
- About to implement a Local item or edit shared local tooling (`scripts/`, method files, `AGENTS-LOCAL`, `ARCH`) → `metawork`
- About to self-select a list item to work → `pinch`
- About to report completed off-allocation work that bears on SAURON's coordination → `update`
- About to open or update a PR → `publish`
- About to take a PR out of Review (cancel it for rework or to clear the queue) → `cancel-pr`
- About to stand up or refresh a Kimi-family panel agent (Jackie/Yasmin) → `clone-kimi`

If the next action touches tracked source or mutates shared state and you cannot name the method, stop and ask.

## Markdown Linting

Every `.md` file must pass `markdownlint-cli2` before commit. Run `delint`
(`~/.local/bin/method-delint.md`).

## Tooling and CLI Reference

Shell pitfalls and Windows encoding guidance: see the user skill.

### Shell

**Default: Bash.** Use Bash for all shell commands. PowerShell is available
for Windows-specific operations only when Bash cannot do the job.

- Use forward slashes in paths: `c:/Users/Andrew/...` not `c:\Users\Andrew\...`.
- Paths with spaces must be quoted: `"packages/pwa/src/scores/Hugh Keyte/modern"`.
- Forward slashes matter most in **JSON-embedded command strings**
  (settings.json hooks, `statusLine.command`, MCP `command` arrays): the
  dispatching shell (bash or pwsh) is unpredictable, so backslashes get
  reinterpreted and the command silently fails.

- `~` is not expanded in Git Bash arguments; use absolute paths or `$USERPROFILE`.
- **Git Bash `ps` does not enumerate native Windows processes.** `ps -p <pid>` returns
  a bare header for a live `python.exe`, which reads exactly like a dead process.
  Settle Windows process liveness with `tasklist //FI "PID eq <n>"` instead. On
  2026-07-20 the `ps` reading had a healthy KIMI adapter declared dead and queued for
  a needless mid-sweep restart; `kimi_wake_launcher.py status` had said `running` all
  along, so a second instrument disagreeing is the signal to check which one is blind
  (Item #1391).
- Do not pipe `update_wiki.py` or `sync_tools.py` through `tail` / `grep` /
  `head`, and do not background them: the pipe makes the shell (and the
  harness's exit code) see the filter's exit — `0` — not the script's, so a
  non-zero lock-abort reads as success and a failed sync looks done (#457,
  #454). Their output is terse by default; run them bare. If you must trim,
  use `set -o pipefail` or check `${PIPESTATUS[0]}`. (`update_wiki.py --verbose`
  restores the diagnostic footer.)

- **Kill runaway background tasks; check disk on a mystery stall.** A
  backgrounded bash task keeps running with no output cap, so a misfiring one
  can write gigabytes and fill the (chronically ~95%-full) disk; an `ENOSPC`
  then write-stalls a live agent holding the lock. `TaskStop` a superseded or
  misbehaving background task rather than routing around it, and check `df -h`
  early when an agent stalls with no progress. Never feed `python -` a heredoc
  through `xargs` (the heredoc feeds xargs's stdin, not python's, looping a REPL).

- **Verification reads must be complete.** For any check of the form "is X present / how many / list all / does the code do Z", never bound the read with `head`, `tail`, or a small cap and then treat the truncated slice as the whole. Use the Grep tool in `count` mode or with `head_limit: 0`, or a full Read of the region. Truncation is for browsing, not for verifying: a `head -N` peek that misses a later match yields a false "that is all there is" verdict (it cost a false divergence call on 2026-06-16). This is the read-side of `tests-local/ARCH.md` § A completion claim carries its evidence.

- **Use `git stash` for a negative control, never `git checkout -- <file>`.** `git checkout -- <file>` (and `git restore <file>`) silently discards uncommitted changes, with no confirmation and no recovery (working-tree changes are not in the reflog). To revert a file to confirm a test fails without the fix, `git stash` it (recoverable) and `git stash pop` after.

- **A negative control that does not go red has not run.** `git stash` moves **uncommitted** changes only. If the fix is already committed, stashing reverts nothing: the build under test still contains the fix, every test passes, and the control proves precisely nothing while looking like proof. Sibling of the vacuous-lint trap, and it cost a false all-clear on 2026-07-14 (#796). When the change is committed, revert to the true base ref instead, rebuild, run, then restore:

  ```console
  git checkout origin/main -- <paths>   # recoverable: the commit still holds your work
  pnpm build && <run the tests>         # MUST go red here
  git checkout HEAD -- <paths>          # restore
  ```

  The check is the red, not the ceremony: if you expected a failure and did not get one, suspect your control before you believe your code.

- To read a file at a ref that is NOT checked out, use `python ~/.local/bin/gitshow.py <ref> <path>`: it joins `ref:path` internally and never goes through the shell, so Git Bash's MSYS conversion cannot mangle the colon. When the ref IS checked out (worktrees usually rest at `origin/main`), just Read the working-tree file instead.

### GitHub CLI

- `gh project item-edit` requires `--project-id` (the GraphQL node ID, not the
  number) and `--single-select-option-id` (not `--single-select-option`).

### GitHub API Rate Limits

The GraphQL API has a primary limit of 5,000 points per hour, resetting at the top of the hour. Bulk operations (creating issues, editing project fields, archiving items) consume approximately 10 points each. Monitor usage before large batches. The adaptive queue processor at `~/.local/bin/gh_queue.py` checks `rateLimit { remaining resetAt }` before each command and adjusts delay automatically.

**Startup cost reduction:** `scripts/perseus.py` caches board and Workbench reads per scope (Workbench 4-hour TTL) so the repeated reads during startup (`workbench.py list` and `branch_tidy_helper.py`) cost at most one real API call per session. See `ARCH.md § GitHub CLI Subsystem`.

Check current usage at any time:

```console
gh api graphql -f query='{ rateLimit { limit remaining resetAt used } }'
```

### Helper Scripts

Scripts in `~/.local/bin/` are shared across projects.

- `~/.local/bin/gh_project_helper.py` — safe wrapper for `gh project` JSON
  parsing. Uses `encoding="utf-8-sig"` as defensive BOM-tolerant decoding (gh
  itself emits no BOM). The old Windows rule to place `--project` and
  `--owner` after the subcommand is convention, not a requirement: gh 2.90.0
  parses either order identically.

- `~/.local/bin/fix_markdown.py` — fix common markdownlint errors that
  `markdownlint-cli2 --fix` cannot auto-fix (MD040 bare fences, MD036
  emphasis-as-headings, MD060 tables, MD026 trailing punctuation, MD022/MD032
  blank lines, stray fences). Aborts with a clear error if corrupted closing
  fences are detected. Reads the nearest `.markdownlint.json` (resolving
  `extends`) and skips fixers for rules the config disables; fails loudly
  when no config is found or it cannot be read.

- `~/.local/bin/session_audit.py` — audit Kimi session `wire.jsonl` files for
  Shell tool failures. Use to audit past sessions for recurring command errors.

- `~/.local/bin/analyse_headings.py` — scan markdown files and report heading
  structure while skipping fenced code blocks. Use to verify document structure
  before editing.

#### Reading another agent's thinking

The canonical reader is `recover_extract.py --thinking N --agent
<identity>` (Item #1095). What it surfaces is format- and model-dependent
(verified 2026-07-28, jobs 35-37):

- **Kimi family**: full native think text, always (`payload.think`).
- **Claude family**: at best a model-written SUMMARY, never the raw chain
  of thought. Models up to the 4.6 generation wrote summaries by default
  (old `claude-sonnet-4-6` sessions carry text); every newer model
  defaults to `omitted` (an empty block plus signature), and the tool then
  reports "N thinking block(s) present but EMPTY", naming the cause
  rather than printing a bare zero. Recovery is a request made at session
  START: interactive sessions send it when `showThinkingSummaries: true`
  is in `~/.claude/settings.json` (enabled estate-wide 2026-07-28);
  launch-controlled and headless sessions pass `--thinking-display
  summarized` (a hidden flag, which is also what makes SUBAGENT thinking
  recordable; the settings key alone does not). Both surfaces are
  undocumented: re-verify after each CLI update.
- **Copilot**: `thinking` parts are present in the rich `chatSessions`
  log (not live-verified).

**Field-name pitfall (raw Kimi parsing).** A `ContentPart` with
`payload.type == 'think'` stores its text in `payload.think`, NOT
`payload.text` (`payload.text` is for `type: text` parts — what the agent
says out loud). A grep for `payload.text` on think entries returns empty
strings and yields the false conclusion "this agent runs silent". Each
`think` entry carries the full accumulated text to that point
(cumulative, not a delta); one entry maps to one visual bubble between
tool calls.

### JSON Schema Notes

When parsing `gh project item-list --format json` output, the `assignees` field
is not always a list of objects. It may be a single string (the login name), a
list of strings, a list of objects, or absent entirely. Write defensive parsing
code that handles `str`, `list[dict]`, `list[str]`, and `None` rather than
assuming a uniform shape.

The `status` field is a plain string (e.g. `"Todo"`, `"In Progress"`), not an
object with a `.name` property. In PowerShell, filter with `$_.status -eq 'Todo'`
rather than `$_.status.name -eq 'Todo'`.

Before writing logic that assumes a schema shape, always print a sample record's
keys.

### Pagination guards for `gh` list commands

`gh project item-list`, `gh issue list`, and `gh pr list` all paginate. The CLI may return fewer records than the `--limit` you request, or fewer than the `totalCount` reported in the JSON metadata. Never assume the first page is complete.

**Rule:** before filtering or searching the output of any `gh * list` command, verify `totalCount` (if present) against the length of the returned array. If they differ, fetch remaining pages. perseus is the durable
enforcement (paginated internally, defensive shape-parsing); these notes
guard ad-hoc `gh` calls.

### Moving board items via GraphQL

Prefer **`op.py board-move <NNN> --to <Status>`** (Item #624): it resolves the
project / item / field / option IDs, validates `<Status>` against the live
options, and self-clears the Perseus board cache. The manual recipe below is
what the gadget does under the hood — reach for it only for a board the gadget
does not cover.

For board **position** (reordering a ticket within its column), prefer
**`op.py board-reorder <NNN> --after <MMM>`** (or `--top`) (Item #638), the
position counterpart to `board-move`: it resolves the node IDs internally and
self-clears the board cache, replacing the raw `updateProjectV2ItemPosition`
mutation. `--after <MMM>` places #NNN immediately after #MMM; `--top` places
it at the top of the column.

The **Development**-field
link between a PR and its board item is created automatically by the
`Fixes #NNN` / `See #NNN` keywords in the PR body (see `doc/CONTRIBUTING.md`
§ Pull Request Process) — the `gh` CLI cannot set that link directly, but does
not need to.

## Common Workflows

When arriving fresh into this folder, the likely activities are:

1. **Report from Mark**: Run `report` to see Mark's latest commits and your PR status.
2. **Check the board**: Look at Todo items and assigned items.
3. **Specify tickets**: Run `specify all` or `specify <ticket>`.
4. **Work on a ticket**: `work <ticket>`, code, test, then `publish <branch>`.
