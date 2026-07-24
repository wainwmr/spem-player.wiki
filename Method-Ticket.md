```text
ticket <title> [--type bug|tooling bug|feature|tech debt] [--area <area>] [--body <text>|--body-file <path>] [--parent <epic-NNN>] [--concerns <c1,c2,...>]
```

Create a new ticket on the Spem Player GitHub Project board.

Ticket creation is a lock-free GitHub API operation: `scripts/ticket_helper.py` posts
directly via `gh` and does **not** claim the workspace lock.

Position is re-derived from the world — the issue (does it exist?), the board
(added? what status?), and git — not from a handover. The handover is optional
jotting, never a gate: do not block a step on writing to it, and do not read it
to decide the current step.

## Steps

### Step 0: Pre-flight

- Verify `gh` CLI is authenticated for `github.com`.
- Verify the working tree is clean (`git status --short`). If dirty, note it but do not wait on it.
- Note the current branch.

### Step 1: Gather context

- Collect from the user: proposed title, symptom, affected files, desired outcome.
- If the user says "ticket that", "ticket this", or similar without a title, infer the title from the most recent context (Bob recommendation, bug report, discussion topic, or code anomaly). State the inferred title explicitly.
- If the user provides a body, accept it. If not, note that the body will be written during specification.
- Do **not** attempt to infer Type, Area, or Difficulty unless the user explicitly states them. Creation has insufficient context for reliable judgement.
- **Exception, and it is load-bearing: a feature MUST be filed with an explicit `--type feature`.** Every downstream feature guard (`specify`, `work`) keys on Type, and `specify` is what would otherwise *set* Type from its own classification verdict. So a feature filed untyped gets classified before any guard can engage, which is the exact landmine those guards exist to remove. If you believe a ticket is a feature and Type was not given, **ask**. Do not infer it, and do not file it untyped. A `--type feature` ticket is **born unapproved** and cannot be worked until Andrew sets `approved`. See `tests-local/spec-feature-handling.md` (D0).
- **Do not mix a ratified instruction with a defect claim in one ticket; split them.** A ticket should carry one kind of content: a *defect claim* (a finding about existing code or docs, which `specify` classifies through `tests-local/what-is-a-bug.md`) or a *ratified instruction* (a change Andrew or Mark has already ruled should happen). The classifier judges findings; asking its Q1/Q2 ("real? broken?") of a ruling is a category error, the sibling of the feature exemption above (`what-is-a-bug.md`, "approved, not classified"). If a proposed ticket carries both, file two tickets, cross-referenced: the defect claim on its own, and the instruction on its own. Provenance: ticket #883 mixed a doc-defect with Andrew's "and now" ruling, and the cold judge was asked to verify an instruction (Item #1427).
- Sign the ticket body (`- <AgentName>` after a blank line) per
  `AGENTS-LOCAL.md` § Signing AI-generated content: a filed ticket is
  ambiguous-authorship territory, since it posts under Andrew's PAT.

**Verbatim preference rule:** When the ticket body includes a third-party recommendation, analysis, or quote (for example, a Bob recommendation, a linter error message, or a stack trace), prefer the verbatim source over a summary. Cite the source and preserve formatting. Summaries can be added in parentheses if context is needed, but the raw quote must be present.

### Step 2: Draft ticket

From the context in Step 1, produce a draft ticket:

- **Title:** Auto-generated from the user's intent. If the user supplied a title, use it. If the user said "ticket that", generate a concise title that captures the core topic. The title does not need to be perfect; specification will refine it.
- **Body:** Draft the body using the verbatim preference rule. If there is no body, note `(No description provided)`.
- **Type / Area:** Only include if the user explicitly requested them. Otherwise
  leave blank for specification time. Exception: when this method is invoked as a
  delegate from a classified finding pipeline (e.g. `method-bug-hunt-5-ticket.md`),
  pass the already-classified Type and Area.

After drafting, proceed straight to filing. Do not pause for approval.

### Step 3: Consult Bob (lightweight sanity check)

The agent plays both roles.

Bob does a quick sanity check on the draft:

- Is the title a complete phrase, not a fragment?
- Is the body likely to be understood by someone reading it in two weeks?
- Is it obviously duplicative of a recent open ticket?

The agent translates Bob's recommendations into concrete actions:

- If Bob flags nothing significant → proceed.
- If Bob suggests a minor title tweak → apply it. Do not re-present to the user; ticket quality rules will catch deviations at specification time.
- If Bob flags a likely duplicate → run Step 5 (duplicate scan) before creation, even for non-bug tickets.

The agent verifies that every topic Bob advised on has a corresponding concrete action. The user must never be asked to answer Bob's questions.

### Step 4: Finalise title and body

- Lock the title agreed with Bob.
- Prepare the body for submission.
  - Always write the body to a temporary file and use `--body-file`. `Get-Content` without `-Encoding UTF8` reads files as cp1252 on Windows, corrupting UTF-8 characters such as en-dashes into mojibake.
  - Never pass `--body` directly from PowerShell, even for short ASCII text. Backtick collision between PowerShell escape sequences and markdown fences produces mangled output.
- If no body is provided, `scripts/ticket_helper.py` will insert `(No description provided)`. This is acceptable; the body will be expanded during specification.

Preferred pattern:

```console
python scripts/ticket_helper.py "Title" --body-file temp/ticket-body.md
```

### Step 5: Duplicate scan

This is the single authoritative duplicate scan for all ticket-creation paths
(including `method-bug-hunt-5-ticket.md`). Run it once here; do not duplicate it
elsewhere.

For **bug** and **tooling bug** tickets:

1. Search open board items via Perseus
   (`python scripts/op.py --agent <AGENT> perseus board-items`), matching on file
   name, function name, and symptom keywords.

2. Search all issues (open and closed) via:

   ```console
   gh issue list --repo wainwmr/spem-player --state all --search "<file> <keyterms>"
   ```

   Threshold is conservative; a shared file name alone is not enough.

- If an obvious duplicate is found, report it to the user and ask whether to add a comment to the existing ticket instead. Stop.
- If no duplicate is found, proceed.

**Open-Review-PR overlap (all ticket types, when a source path is identified).**
Independent of the keyword scan above, and regardless of ticket type: if Step 1
identified a specific source path P (the `--target` file, or the finding's
file), check whether an open PR is already fixing it. Read the open PRs once,
then fetch each one's touched paths:

```console
python scripts/op.py --agent <AGENT> perseus prs --repo wainwmr/spem-player --state open
python scripts/op.py --agent <AGENT> perseus pr-files <pr-number> --repo wainwmr/spem-player --head-sha <pr.headSha>
```

Pass `--head-sha` (from the PR's `headSha`) so the path list is exact; do not
pass `--refresh`. If P appears in any open PR's paths, report "open PR #<n>
(<title>) already touches <P>, likely an in-flight fix" and ask whether to
comment there or hold, instead of filing. Stop (same handling as the duplicate
branch above). Skip this check entirely when Step 1 identified no source
path; the Review queue is WIP-capped (~2-3 PRs), so when it runs it is a couple
of cheap calls.

**Parked-branch overlap (the same gate, the shape an open-PR check cannot see).** A parked ticket's branch lives on `fork` with no PR at all, so the check above is blind to it (the #887 class: the under-filed sweep filed findings a parked branch had already fixed). Run the sibling guard on the same paths:

```console
python scripts/work_preflight.py --paths <P> [<P2> ...]
```

It diffs every In Progress ticket's resolvable branch (fork or origin) against `origin/main` and exits 1 when one touches P. Handle a hit exactly like an open-PR hit: report and stop. A `WARNING` line names a `parked` ticket with no resolvable branch, the one case the guard cannot check; look at its park record before filing.

For **feature** and **tech debt** tickets, skip this step unless Bob flagged a likely duplicate in Step 3.

Note the result.

### Step 6: Create the ticket

Run `scripts/ticket_helper.py` with the approved title and body.

- **Only** pass `--type` or `--area` if the user explicitly requested them at
  creation time, **or** if this call is a delegate from a classified finding
  pipeline (e.g. `method-bug-hunt-5-ticket.md`) that has already determined Type
  and Area. Do not infer them in the user-invoked flow.
- If the delegate supplies a resolved concern set, pass `--concerns <concerns>`;
  omit it when the set is `none`. Do not add concern labels in the user-invoked
  flow.
- Do not pass `--difficulty`. Difficulty is deferred to specification time.
- A classified type (`--type bug`, `tooling bug`, or `tech debt`) asserts a
  cold-judge verdict, so the script **refuses** it without `--verdict
  <artefact>` and a matching `--target` (Item #1340). The artefact comes from
  `isitabug` Step 6a; a delegate from a classified pipeline passes it through.
  Two filings are exempt, deliberately: `--type feature` (features are
  approved, not classified; the `approved` label is their gate) and an untyped
  ticket (this method's user-invoked flow, where classification is deferred to
  `specify`). Do not "fix" the exemptions: the gate binds at the moment a
  classification is asserted.
- The script always sets **Status = Todo**.
- The script also paints the **`.WS0`** spine label (raw ticket: Todo, not yet
  specified). `specify` transitions it to `.WS1`; see
  `tests-local/spec-wait-states.md`.
- To file the ticket as a child of an epic, pass `--parent <epic-NNN>`: the
  script creates the ticket and links it as a **native GitHub sub-issue** of the
  epic. The child is a normal ticket (worked, specified, and published on its
  own); the epic parent is closed when all its children are done (see
  `AGENTS-LOCAL.md` § Epics and sub-issues).

- If step 1 identified a specific affected source file, pass `--target <file>`
  **together with `--agent <AGENT>`** (your own agent identifier). The script
  checks `bughunt-list.json` and bails if a **different** agent is actively
  hunting that file (preventing duplicate tickets), but allows your own hunt's
  filing when `--agent` matches the hunting agent. **Always pass `--agent`
  alongside `--target`** — without it the guard cannot tell the hunt is yours
  and bails (the recurring #415 trap; `$SPEM_AGENT` is not a reliable fallback).
  If it bails on another agent's hunt, wait for that hunt to finish before
  filing.

Example (minimal):

```console
python scripts/ticket_helper.py "Fix canvas click returning wrong bar on narrow viewports" --body-file temp/ticket-body.md
```

Example (with target guard):

```console
python scripts/ticket_helper.py "Fix canvas click returning wrong bar on narrow viewports" --type bug --area Canvas --agent <AGENT> --target packages/pwa/src/ts/MusicScore.ts --body-file temp/ticket-body.md
```

### Step 7: Verification gate

Before proceeding, confirm:

- [ ] The issue URL resolves (`gh issue view <number>`).
- [ ] The board item exists (`python scripts/op.py --agent <AGENT> perseus board-items`
  and grep for the issue number; Perseus returns the complete board, so no
  partial-page check is needed).

- [ ] Status is **Todo**.

If any check fails, diagnose and recover:

- Issue created but not on board: run `gh project item-add 2 --owner wainwmr --url <issue-url>` manually, then verify Status.
- Status not Todo: run `python scripts/op.py --agent <AGENT> board-move <NNN> --to Todo` (resolves the IDs, validates the status, self-clears the cache; Item #624).
- Issue does not resolve: report the error and stop.

Note the issue number and URL.

### Step 8: Reference next steps

Inform the user:

- Type, Area, and Difficulty will be set during **specification**.
- If the ticket is thin, reference `method-specify.md` and `method-ensure-board-fields.md`.
- Do not move the ticket to In Progress or assign it. It stays in Todo until specification begins.

### Step 9: Tidy

Delete temporary files created during creation (draft bodies, scratch scripts).

### Step 10: Post-mortem and item capture

After the ticket is created and verified, review the session for process gaps before deciding whether any item is needed.

**Consult Bob.** The agent plays both roles.

Bob gives recommendations on:

- Whether anything went wrong during the session: tool failures, script errors, method ambiguities, or unexpected behaviour.
- Whether any errors were one-off glitches or indicate a repeatable process gap.
- Whether the ticket creation method itself has gaps: unclear steps, missing verification gates, or inadequate guidance.
- Whether any finding warrants retooling a script, method, or skill.

The agent translates Bob's recommendations into concrete actions:

- One-off glitches → no persistent item.
- Repeatable process gaps or method gaps → create a Workbench item via `python scripts/workbench.py add "<title>" --type Local --source method-ticket`.

**Decision gate.** Create a Workbench item **only** if the session reveals a tool, script, or method that needs retooling. An item is a todo, not a historical record. The goal is zero open items.

If no retooling is needed, jot optional continuity notes and skip the persistent item.

If a persistent item is needed:

1. Run `python scripts/workbench.py add "<title>" --type Local --source method-ticket --body <body>`. See `tests-local/method-item.md` for the procedure.

**Session continuity notes (optional).** If anything was learned worth carrying forward, jot it as optional notes (the handover is memory, not required state):

- **Tool/script insight:** <what was learned>
- **Prevention:** <what would have avoided the issue>
- **Retooling needed:** yes / no

## Error handling

### `scripts/ticket_helper.py` exits 1 (issue created, not on board)

Run `gh project item-add 2 --owner wainwmr --url <issue-url>` manually, then verify Status = Todo.

### `gh issue create` fails (no issue created)

Report error. Do not retry blindly; diagnose auth or network first.

### Board item exists but Status is not Todo

Set Status to Todo via `python scripts/op.py --agent <AGENT> board-move <NNN> --to Todo`.

### User requests an invalid Area

The script prints available options; select the correct one and retry.
