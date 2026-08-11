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

Local work (Spem and Local items) is tracked on the **Workbench** GitHub
Project: `https://github.com/users/wainwright1000/projects/3`. Use
`python scripts/workbench.py` to query and manage items (run `--help` for the
verbs).

Each item carries a **Type** (`Spem` for repo/code artifacts; `Local` for
tooling, process, ideas) and exactly one **readiness label**: `buildable` (has
a plan, dispatchable), `blocked` (waiting on a dependency: a native `blockedBy`
issue, set or cleared with `op.py block`/`unblock`, or a non-issue block
recorded in a body note), or `undecided` (needs a decision first). A `doc`/`pr`
subtype filed with no readiness flag defaults to `blocked`: both wait on their
dependency by nature (#1046).

To **deprioritise** an item, give it the `not-yet` flag (Andrew, 2026-07-14).
It is a flag, not a readiness value: the readiness underneath survives, so
lifting it restores the item with nothing to re-derive. Do not reach for
`blocked` or `undecided` instead: `blocked` sends an agent hunting a dependency
that does not exist, and `undecided` is backwards, he has decided, and it is
"not now". `not-yet` gates both computed sets, out of Dispatchable and out of
`undecided`, and the `list` render carries a count row for it so the pile
cannot become a graveyard.

The computed **Dispatchable** set (`op.py perseus dispatchable`) is open +
`buildable` + not `blocked`/`undecided`/`not-yet` + no live job.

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
  Probe scripts live under a per-agent subdir `probes/<AGENT>/` (never the
  shared root), so a hunt's probe-clear deletes only the agent's own probes
  and can never touch a peer's live ones (Item #1446).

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
  overwritten on the next sync — edit the source, not `wiki/` (the
  page-to-source map for non-method pages is `EXTRA_SOURCES` inside
  `update_wiki.py`). Exceptions
  (refactor reports, `Home.md`, `_Sidebar.md`, `_Footer.md`) are wiki-native
  and edited directly.

- `~/Spem/spem-tools/` — Private backup repository for local tooling, configuration,
  and scripts that live outside the Spem repo. See the **spem-tools** section
  below for contents and sync procedure.

## Scripts

Local helper scripts live in two places: `scripts/` (Spem-specific, excluded
from git via `.git/info/exclude`) and `~/.local/bin/` (cross-project, mirrored
to spem-tools; see `tests-local/plan-spem-tools-sync.md`).

**The catalogue is generated.** `tests-local/scripts.md` lists every script
with its purpose and when-to-run, built by
`python scripts/scripts_index.py --write tests-local/scripts.md` from each
script's own docstring and published to the wiki as `Scripts.md`. To change an
entry, edit the docstring and regenerate; do not hand-edit the catalogue.
`update_wiki.py` regenerates both catalogues at every sync, so a forgotten
regenerate cannot reach the wiki. A
script's full contract (flags, exit codes, tests) lives in its docstring and
`--help`. What follows is only what no producer can carry: the naming rule,
the routing blocks, and the walked-trap residue.

### Naming: a script must not collide with its method's command

A script that backs a method is named for its function and must never equal
the method's command name (modulo `_` versus `-`). When a name would otherwise
collide, append `_helper`, for example `sweep_parked_helper.py` backs the
`sweep-parked` method and `ticket_helper.py` backs `ticket`. Helpers already
named for their function need no suffix (`board_stats.py` backs
`ticket-status`, `park_planner.py` backs `publish-queue`); the rule fixes
collisions, it does not rename compliant scripts.

### `scripts/perseus.py` routing (the GitHub read gateway)

- Read GitHub through perseus, never raw list calls: `perseus.board_items()` /
  `workbench_items()` / `prs(...)` / `pr_file_paths(...)`, or
  `op.py --agent <AGENT> perseus <sub>` (flags per subcommand: `--help`).
  Never `run_gh_project(["item-list", ...])` or `gh pr list --limit`.
- A single-issue read survives a REST 5xx on its own (GraphQL fallback), so do
  not hand-roll a retry or your own query when one fails. A 404 still raises:
  an absent issue is an answer, not an outage. Attached comments are REST-only
  and have no fallback. Rationale: `ARCH.md` § perseus coverage boundary.
- Invalidation is automatic: every `gh project` mutation self-clears the
  affected scope's cache at the runner boundary (#436). The exception, a REST
  issue write outside `gh project` (e.g. `workbench.py close`), invalidates
  explicitly; `perseus.invalidate(scope)` covers that case.
- Labels read the same by either path since Item #1315: `content["labels"]`
  mirrors the item's labels, so the #1316 silent-`None` trap is structurally
  dead.

### "Kimi Code" is not what we run

We run **Kimi CLI** (Python). **Kimi Code** is its TypeScript successor, and
we have **not** adopted it: moving is a planned project (Item #350), not a
command. Three things say otherwise, and all three are branding: the VS Code
extension id `moonshot-ai.kimi-code`, the panel header "Kimi Code", and
`default_model = "kimi-code/kimi-for-coding"` in `~/.kimi/config.toml` (a
model, not a runtime).

**The check, because a warning with no test is a slogan.** Every Kimi process,
panels included, runs `uv/tools/kimi-cli/Scripts/python.exe` beside
`kimi.exe`. Read the process, not the label. (SAURON read the extension name
on 2026-07-13 and nearly filed the migration items as stale; what he checked
was the label. Keep-evidence:
`tests-local/research-kimicode-misidentification.md`.)

### `~/.local/bin/killfix.py`

Force-respawn a jammed Kimi or Zimi CLI agent (an unstick, not a clean stop;
usage, exit codes, the process-matching rules and the after-the-kill drill are
in its docstring and `--help`).

**Before you reach for this, read the agent's log, not its panel.** A
hung-looking Kimi is usually mid-think (think bubbles flush to `wire.jsonl`:
`recover_extract.py --thinking 2 --agent <name>`, #1095) or finished with the
display trailing (a panel webview redraws in proportion to the whole
transcript on screen: about 2s in a fresh chat, 163s in a 19-hour session;
Item #1304, `render_lag.py`). Display stillness is not evidence of agent
stillness; this entry itself said "check the UI" until the measurement
disproved it (2026-07-13).

### Testing scripts

Every Python script that mutates state, performs I/O, or is non-trivial must
have pytest coverage, regardless of whether it lives in `scripts/`, `build/`,
or `temp/`. `temp/` is not an exemption from testing; it is a staging area for
scripts that may be promoted. Before writing the first test for any new
script, consult `tests-local/method-test-new-script.md`. It contains a
checklist of recurring pytest patterns that have caused false test failures in
this codebase.

## Which repo gets the commit

Three separate git repos coexist for this work; the file location decides
where a commit goes. (What `spem-tools` is, what it backs up and how
`sync_tools.py` works: `tests-local/ARCH.md` § Spem-tools Repository.)

- **Spem** (this repo, `c:/Users/Andrew/Spem`): tracked source — TypeScript,
  SCSS, HTML, `package.json`, `AGENTS.md`, `doc/`, `src/`, `public/`,
  `index.ts`, `index.html`, configs. Commit on a feature branch via the
  usual workflow.

- **spem-tools** (`~/Spem/spem-tools`, branch `core`): everything in
  `.git/info/exclude` plus the external Windows-profile files listed
  above. Commit via `sync_tools.py --auto-commit`, not directly, and run it
  bare: piping it through `tail` / `grep` masks a failed sync as success
  (#457, #454).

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
`apply-now`, apply it immediately.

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
   in future, or a personal reflex to correct) → a per-agent memory entry
   where it is yours alone. Where it should become a SHARED rule it goes to
   Aggie's inbox (`aggie-intake <thing>`), never a direct edit: no agent
   edits `AGENTS-LOCAL` or Eric off its own bat, because Aggie decides
   whether it needs to be a rule at all, whether code should remove the need
   for it, and where it lives (`tests-local/method-aggie-intake.md`).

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
full model lives in `scripts/ws.py`: its docstring carries the families
and their meanings, and `audit()` encodes the allowed-state table. The
load-bearing rule: the spine is observe-only, and so are `parked` and
`rework!` (method-set and audit-checked; `ws.py` computes neither):
methods read ground truth and correct labels in passing, never branch on
them. Trust is load-bearing (`publish` gates on `vera...`, pauses for
sign-off on `UI...`, and never re-decides). `ready` is decided too: no
ground truth says "work finished", so the flag marks a finished `.WS2`
ticket that a gate-runner may act on. `ws set` and
`ws audit --fix-computed` paint only the spine, never trust.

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

- **Size the job to the executor's live runway.** Read its current context
  first. Prefer agents to have at least 100k left for all but the shortest jobs.
  Boundedness and sizing live in `method-coordinate.md` § Sizing a Kimi job: a
  task with no known endpoint goes to a Claude window or is capped first, and
  its shape list records the window each verdict was measured on. **Cost:** tier and price come from
  `~/.local/share/agents/model-tiers.json` via `op.py spawn-recipe`; pick the
  cheapest that does the job.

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

- **Record when the dispatch is final.** `op.py job record --to <target> --from <AGENT> --title "<t>" --prompt "<body>"` creates the job `fresh`. Record when the dispatch is final, not while drafting.
- **Cancel only before the taker starts.** `op.py job cancel <id> --reason "<why>"` withdraws a `fresh` job. Once it is `running`, coordinate the stand-down with the executor instead, or pass `--force` to cancel it anyway when the executor is dead/compacted and cannot close it (orphaned-job recovery).

- **Establish death before `--force`; the liveness signals are asymmetric.** A *fresh* wake-Monitor heartbeat (`~/.local/share/agents/wake/<AGENT>.monitor.heartbeat`, under ~30s old) proves a Claude-family executor is alive: do not force. A *stale* heartbeat proves nothing, because a resumed agent's Monitor stays dead until the agent next takes a turn and re-arms it. Kimi-family workers have no heartbeat file at all (they wake through the `acp` adapter), so read their wire log advancing instead. Two signals that are **not** death, and both produced a wrongly-forced cancel on 2026-07-08: a session log silent for minutes (a resumed session writes nothing until its next turn) and a `context.py` reading of 0 (a session with no recorded usage yet reads zero, exactly as a rate-limited one does). When the signals are inconclusive, **poke, do not infer**: ring the executor's doorbell (`wake.py bump <AGENT>`) and give it a window to check its inbox. Forcing a live executor's job leaves it holding claims in other stores (the bug-hunt list marker among them) that the cancel does not clear.
- **Collect what is back.** `op.py job handbacks <AGENT>` lists jobs you dispatched that are now `returned`; a hand-back rings your wake doorbell (#1086 D1), so you are woken to collect it rather than poll.
- **Process each hand-back.** Read it (`op.py job show <id>` or the agent's session), verify the work yourself, then `op.py job processed <id>`. A job is not done until it is processed. To consume a job's fields in a script, use `op.py job show <id> --json`; do not json-parse the default output (it is a Python dict repr, not JSON). A handback carrying a result file names it in the `artefact` field (`job show` prints it; `job handbacks` marks the row `[artefact]`): verify the file and home it when processing, because the path points into the executor's own scratch and dies with that worktree's next tidy.
- **Control an executor's worker.** `op.py job refresh <agent>` queues a soft `/compact` for the executor's live worker and rings its doorbell (#1102 A-soft). `op.py job stop <agent>` raises the mid-turn stop flag; the adapter sends an ACP `session/cancel` from inside the running turn and the session stays warm (#1237). A stop raised while the worker is idle is discarded at the next turn start, so it cannot cancel a turn it did not target. The hard reset is `kimi_wake_launcher.py restart --agents <X>` (stop and respawn a fresh session: new uuid, full runway). Mind the name collision: `kimi_wake_launcher.py stop` stops the adapter process itself, a different verb from `op.py job stop`.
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

**Check whether YOU live in the window before reloading it.** `workbench.action.reloadWindow` is in the butler's allowlist, so an agent can reload a window to make a bundle patch live. A window hosts every panel whose `<ns>.workDirOverride` sits in that folder's `.vscode/settings.json`, and the Claude-family panels (CLAUDE, VERA) are commonly in the same window as the Kimi panels: `spem-copilot/.vscode/settings.json` carries `claudeCode`, `veraCode`, `jackie` and `yasmin` overrides together. So reloading "the panels' window" can tear down the agent issuing the reload, mid-turn. Read that settings file first, and say in the plan whose sessions the reload will kill, your own included. (VERA reloaded her own window three times during the Item #1424 rollout, each time resuming from a forced teardown, which read from outside as a loop.)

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

Lock-free; no workspace lock. A recorded job rings your wake doorbell, and a
hand-back rings the dispatcher's; `method-boot` step 16 arms the Monitor for a
Claude-family consumer, and if it is not armed, `op.py job check <you>` is the
fallback. The full lifecycle, the A/B owner split, and the stats fields:
Item [#1086](https://github.com/wainwright1000/spem-tools/issues/1086) and
`ARCH.md` § Jobs table (View B); this entry is just the executor's drill.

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
origin, the board, shared backups, and any REST write to GitHub (an issue
or PR mutation, a comment post, a sub-issue or blocked-by link). Local work needs no lock. Between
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
never silently clobbered: re-read and retry. See `scripts/apply_shared.py`
(catalogue: `tests-local/scripts.md`).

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
location outside the repo is not an exemption. Edit it via
`apply-shared`. A manual claim/edit/release is only for what
apply-shared cannot do: creating a new file, or a mutation with no file
content to anchor (a push, a board move). Never freehand, even for a
user-driven one-off.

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

### Step checkpoints (T18)

Record a checkpoint at the **end of every numbered step, including the last**:

```console
python ~/.local/bin/lock.py update <AGENT> --method <method> --from-step "<n-1 Title>" --to-step "<n Title>"
```

- **Re-init form** (`--step "<n Title>"`, no `--from-step`) opens a run,
  re-enters a loop, and resumes mid-method: a step left by a prior session of
  the same method is not auto-cleared and would otherwise false-trip the gate.
- Works with or without the workspace lock; a lockless caller **must** pass
  `--method`.
- **On failure, do not checkpoint.** Re-doing the current, still-unrecorded
  step is allowed; only advancing past an unrecorded step is fatal.

`lock.py` explains its own refusals, and `lock.py update --help` carries the
flag semantics and exit codes. Rules for *authoring* a T18 method, including
the heading grammar the parser requires and the trust model, live on
[Item #342](https://github.com/wainwright1000/spem-tools/issues/342).

### Release on exit

```console
python ~/.local/bin/lock.py release
```

Idempotent. Safe to call even if this agent does not currently hold
the lock. Records git state into `last_release` (most recent across
all agents) and `releases_by_agent[<AGENT>]` (per-agent resume
reference). The queue is not touched; queued peers detect the free
lock on their next poll.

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

### Queue pressure

`lock.py` prints the tier, the waiting peer and what to do when one is queued
behind you. The judgement it cannot make: **if a peer is queued and you are
reading, designing or drafting, you are already hogging**, because none of
those needs the lock. Release, think lock-free, and re-claim for the next
sub-second write. Only a genuine mutation mid-flight (a push, a long `ci` run)
is worth finishing, or handing over with `pause-work`.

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
subagent holds almost nothing; a Claude subagent inherits only the memory index,
NOT your boot reads and NOT your session. Neither family inherits the user skill,
Andrea, or `AGENTS-LOCAL` (the global `~/.claude/CLAUDE.md` that once imported the
first two was deleted 2026-08-02: it served one family, which is the asymmetry
this rule exists to remove). So open every fan-out prompt with the facts and rules it needs, marked as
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

Every agent-launched background process (a bash `run_in_background` loop, a
poller, an ACP worker) registers in `~/.local/share/agents/bgtasks.json` via
`bgtask.py`, never by hand-editing the file: `bgtask run` where you launch
through a shell, `bgtask register --pid` where something you do not control
spawned it, `bgtask done` on clean exit, `bgtask reap` at boot and by hand
(run `--help` for flags). Harness `Monitor`s are NOT registered: they have no
stable handle, and their singleton is the generation token, not a registry
row. Argus and OS-scheduled tasks stay out too, each with its own lifecycle
owner. The reaper's guarantees and the full architecture:
`tests-local/ARCH.md` § Background-task registry + reaper.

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

**For `tests-local/ARCH.md` specifically:** consult **Archie** first. He owns
whether the change belongs, is consistent and current, and brings Clive in on
followability (the B2b chain). The steward fronts; Clive is not bypassed, he is
consulted by the steward on the wording. The other agent-instruction files keep
the direct-to-Clive rule above.

**For `AGENTS-LOCAL.md` and Eric the route is wider than wording:** any change
goes to **Aggie** first, through her inbox, not only a rewording. She decides
whether it should be a rule at all, whether code should remove the need for it,
and where it lives, then brings Clive in on the wording of whatever survives.
See `tests-local/method-aggie-intake.md`.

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

Natural-language commands. **The catalogue is generated.**
`tests-local/commands.md` lists every command beside the method file that
declares it, built by `python scripts/commands_index.py --write
tests-local/commands.md` from each method's own opening ```text``` block and
published to the wiki as `Commands.md`. To change an entry, edit that
method's block and regenerate; do not hand-edit either catalogue.
`update_wiki.py` regenerates both catalogues at every sync, so a forgotten
regenerate cannot reach the wiki. Match the
activity, not the wording (§ Method Routing below).

The verbs below are the exception. Each is a script or an `op.py`
subcommand with no method file, so nothing declares them and the generator
cannot see them. They stay here until they have one.

- `assigned`: list board items assigned to you that are not Done.
- `issue-label <NNN> [--repo OWNER/NAME] [--add|--remove|--remove-if-present LABEL ...]`: the canonical label edit; validates labels, uses UTF-8, clears the matching Perseus cache. Default repo `wainwmr/spem-player`.
- `block <dependent> --by <blocker> [--repo]` / `unblock <dependent> --by <blocker>`: set or clear GitHub's native blocked-by, read by the publish gate (`perseus open-blockers`). A REST mutation: hold the workspace lock. Default repo `wainwmr/spem-player`.
- `workspace status` / `claim workspace [--method] [--step]` / `update lock --step "<n Title>"` / `release workspace`: the lock verbs. Syntax, unified-claim semantics, the wait protocol, and the recovery rule after an unclear claim are all § Workspace coordination.
- `list`: show the shortlist. ALWAYS the two-section TodoWrite render, generated with `op.py list-render --listed`, never hand-built (`tests-local/method-plan-session.md` § 7).
- `promote <NNN>` / `relegate <NNN>`: add or remove the `listed` label.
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

## Tooling and CLI Reference

Shell pitfalls and Windows encoding guidance: see the user skill.

**An instrument's dash or empty answer means cannot-measure, never zero or
healthy.** Every instrument has states it structurally cannot see: render_lag
behind a shut DevTools port, the hwinfo widgets past the 12-hour share expiry,
`context.py` on a session with no recorded usage, and `roster_store.py status`,
which reads command lines, so TELE (launched via its channels flag) and the ACP
workers show `stopped` while demonstrably running. Read the instrument's `why`
field, or name its blind spot, before trusting a silence.

### Shell

Bash is the default; the shell doctrine (rules, the PowerShell fallback,
Windows encoding) lives in the user skill. What follows is the
Windows/Git-Bash specifics and verification discipline with no other home.

- **Windows path forms.** Use forward slashes (`c:/Users/Andrew/...`). They
  matter most in **JSON-embedded command strings** (settings.json hooks,
  `statusLine.command`, MCP `command` arrays): the dispatching shell (bash
  or pwsh) is unpredictable, so backslashes get reinterpreted and the
  command silently fails. `~` is not expanded in Git Bash arguments; use
  absolute paths or `$USERPROFILE`.
- **A hand-run `gh api` in bash is unguarded against MSYS path conversion**:
  Git Bash silently rewrites a leading-slash endpoint into a filesystem path.
  Drop the leading slash yourself, or set `MSYS_NO_PATHCONV=1` (scripts are
  guarded at the `_gh_runner.run()` boundary, #1091).
- **Git Bash `ps` does not enumerate native Windows processes.** `ps -p <pid>` returns
  a bare header for a live `python.exe`, which reads exactly like a dead process.
  Settle Windows process liveness with `tasklist //FI "PID eq <n>"` instead. On
  2026-07-20 the `ps` reading had a healthy KIMI adapter declared dead and queued for
  a needless mid-sweep restart; `kimi_wake_launcher.py status` had said `running` all
  along, so a second instrument disagreeing is the signal to check which one is blind
  (Item #1391).
- **Kill runaway background tasks; check disk on a mystery stall.**
  `TaskStop` a superseded or misbehaving background task rather than
  routing around it, and check `df -h` early when an agent stalls with no
  progress: the disk is chronically ~95% full, and an `ENOSPC`
  write-stalls a live agent holding the lock.

- **Verification reads must be complete.** For any check of the form "is X present / how many / list all / does the code do Z", never bound the read with `head`, `tail`, or a small cap and then treat the truncated slice as the whole. Use the Grep tool in `count` mode or with `head_limit: 0`, or a full Read of the region. Truncation is for browsing, not for verifying: a `head -N` peek that misses a later match yields a false "that is all there is" verdict (it cost a false divergence call on 2026-06-16). This is the read-side of `tests-local/ARCH.md` § A completion claim carries its evidence.

- **Use `git stash` for a negative control, never `git checkout -- <file>`.** `git checkout -- <file>` (and `git restore <file>`) silently discards uncommitted changes, with no confirmation and no recovery (working-tree changes are not in the reflog). To revert a file to confirm a test fails without the fix, `git stash` it (recoverable) and `git stash pop` after.

- **A negative control that does not go red has not run.** `git stash` moves **uncommitted** changes only. If the fix is already committed, stashing reverts nothing: the build under test still contains the fix, every test passes, and the control proves precisely nothing while looking like proof. Sibling of the vacuous-lint trap, and it cost a false all-clear on 2026-07-14 (#796). When the change is committed, revert to the true base ref instead, rebuild, run, then restore:

  ```console
  git checkout origin/main -- <paths>   # recoverable: the commit still holds your work
  pnpm build && <run the tests>         # MUST go red here
  git checkout HEAD -- <paths>          # restore
  ```

  The check is the red, not the ceremony: if you expected a failure and did not get one, suspect your control before you believe your code.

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

- `~/.local/bin/gitshow.py <ref> <path>` — read a file at a ref that is not
  checked out. It joins `ref:path` internally, off the shell, so Git Bash's
  MSYS conversion cannot mangle the colon; rationale in its docstring. When
  the ref IS checked out, just Read the working-tree file.

- `~/.local/bin/analyse_headings.py` — scan markdown files and report heading
  structure while skipping fenced code blocks. Use to verify document structure
  before editing.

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

### Moving and reordering board items

Use **`op.py board-move <NNN> --to <Status>`** (Item #624) to change a ticket's
Status column, and **`op.py board-reorder <NNN> --after <MMM>`** (or `--top`,
Item #638) to change its position within one. Both resolve the project, item,
field and option node IDs internally, validate against the live options, and
self-clear the Perseus board cache (#436), which a hand-rolled `gh project
item-edit` or a raw `updateProjectV2ItemPosition` mutation does not. Both take
`--repo OWNER/NAME` and cover the Workbench (`wainwright1000/spem-tools`) as
well as Mark's board, which is the default.

The **Development**-field link between a PR and its board item is created
automatically by the `Fixes #NNN` / `See #NNN` keywords in the PR body (see
`doc/CONTRIBUTING.md` § Pull Request Process). The `gh` CLI cannot set that
link directly, and does not need to.

## Common Workflows

When arriving fresh into this folder, the likely activities are:

1. **Report from Mark**: Run `report` to see Mark's latest commits and your PR status.
2. **Check the board**: Look at Todo items and assigned items.
3. **Specify tickets**: Run `specify all` or `specify <ticket>`.
4. **Work on a ticket**: `work <ticket>`, code, test, then `publish <branch>`.
