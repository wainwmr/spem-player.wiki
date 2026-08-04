# Method: Bug Hunt — 5 Ticket

Ticket and PR creation for confirmed bugs, tooling bugs, and ticketable tech
debt. Skipped only if step 4 found none of these. Implements the auto-filing
design from Workbench Item #593: file all ticketable findings, deduped and
bundled, with no prompt.

## Steps

This method is **T18-gated**: at the **end of every step**, record the
transition under this method's own name (the bug-hunt phase is in the method
name, the step number is local):

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-5-ticket --from-step "<n-1 Title>" --to-step "<n Title>"
```

The first checkpoint uses the re-init form (`--step "1 Create tickets"`, no
`--from-step`). This method holds **no workspace lock**. `method-ticket.md`
delegates the board mutation to `scripts/ticket_helper.py`, which runs lock-free (it
calls the GitHub API directly without claiming the workspace lock); the steps
here otherwise push nothing, so every checkpoint is the lockless form
(`--method` is required so the call records with no lock held). On a failed step, do not checkpoint — fix
and re-run it.

If step 4 found no bugs, tooling bugs, or ticketable tech debt, this method is
skipped: record steps 1, 2 and 3 as no-op checkpoints so the sequence stays
intact, and move on.

### 1. Create tickets for confirmed findings

File **every** ticketable finding, with no approval pause and no volume
threshold; `method-ticket.md` has no approval gate for this delegated flow, so do
not add a per-finding or per-batch gate. A large batch to triage is acceptable.
The single authoritative duplicate scan lives in `method-ticket.md` Step 5; do
not run a separate scan here.

The filing set, read from the findings file `temp/findings-<AGENT>.md`, is:

- every confirmed **bug** and **tooling bug**; and
- every **ticketable tech-debt** finding (the `method-bug-hunt-4-classify.md`
  step 2 *Ticketable tech debt* set: a Refactor finding the analyse step judged
  to match at least one of Q5, Q6 or Q7).

RR-TD, False positives, and YeahWeKnow stay in the report, unchanged. For each
finding in the filing set:

a. **Definition check.** For a bug or tooling bug, re-read the bug and tooling
bug definitions in `AGENTS-LOCAL.md` and confirm the finding meets one. For a
ticketable tech-debt finding, confirm it matches at least one of Q5, Q6 or Q7
(`tests-local/what-is-a-bug.md` § The tech-debt test is canonical), per the
analyse step's classification. If the finding meets none of these, stop: it
stays in the refactor report, not a ticket.

b. **Coherent-unit bundling gate.** Qualifying under `doc/CONTRIBUTING.md §
Principles` is per finding, but tracking is per coherent unit of work. Before
drafting specifications, group confirmed findings in the same area that
share a root cause and fix shape into one ticket, not several. De-duplicate
against open tickets and Workbench items first. The bundled ticket's
`Concerns` is the union of the concerns of the grouped findings; pass the
combined set to `method-ticket.md`.

c. **Draft specification**: copy `tests-local/ticket-template-bughunt.md`
and fill it in; the per-section guidance and the tech-debt adaptation ride
in its comments.

d. **Bob review.**

High risk (full alternating-turns dialogue):

- "Can I reproduce this from the steps?"
- "Is the symptom described in terms I would use?"
- "Is the acceptance criterion something I can verify?"
- Deeper challenge on root cause and scope.

Low risk (abbreviated):

- "Can I reproduce this from the steps?"
- "Is the symptom described in terms I would use?"
- "Is the acceptance criterion something I can verify?"
- If all yes: proceed. Otherwise: revise.

e. If it duplicates an open ticket and adds material evidence: post the new
evidence as a comment on that ticket with
`python "$USERPROFILE/.local/bin/gh_safe_post.py" issue-comment --repo wainwmr/spem-player <NNN> <body-file>`
(the issue number and body-file are **positional**). Stop for this finding. (A pure duplicate with nothing to
add is skipped by `method-ticket.md` Step 5, not commented.)

f. If related: note the dependency. Proceed.

g. If new: create ticket via `method-ticket.md` with the classified type and
the resolved `Concerns` for the finding or bundle (omit `--concerns` when the
value is `none`):
`--type bug --concerns <concerns>`, `--type "tooling bug" --area <area>
--concerns <concerns>` (Area matches the defect's surface: Tooling for
build/dev scripts, Test for the harness, Docs for contributor docs, per
`doc/CONTRIBUTING.md` § What we fix), or `--type "tech debt"
--concerns <concerns>` for ticketable tech debt (Area = the file's area).

h. Delete any specification test code from the working tree.

This step's terminal artifacts are load-bearing. Do not record the checkpoint
until every confirmed finding has reached a terminal disposition: a new ticket
created (g), skipped as a duplicate with
`already #NNN` recorded by `method-ticket.md` Step 5, a duplicate comment posted
(e), or a one-line recorded reason for not ticketing (a). The created ticket
numbers carry into step 2, and into the step 3 HANDOVER write. A finding
silently dropped here never becomes a ticket.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-5-ticket --step "1 Create tickets"
```

### 2. Set the board state each new ticket owes

A hunt-filed ticket arrives **already specified**: step 1c wrote its
specification into the body. So it owes the board state `specify` would
otherwise set, and until it carries that state the board reads it as raw.

This is a step of its own because it needs a bell of its own. While it sat as
one lettered sub-action inside step 1, a run could create the ticket, skip
this, ring step 1's single checkpoint and pass every gate; that is exactly what
happened to [#868](https://github.com/wainwmr/spem-player/issues/868) (Item
#1387), and it is the same class that silently dropped the bug-hunt stats-write
across 14 hunts (Item [#342](https://github.com/wainwright1000/spem-tools/issues/342), "the gate guards sequence, not
sub-step completion").

For each ticket created in step 1:

- **Difficulty.** Creation sets Type and Area but never Difficulty
  (`ticket_helper` has no flag; it is deferred to specification), so set it
  here as `method-specify.md` step 6 does, sized from the hunt context.
- **Trust labels.** Choose the Vera and UI labels per `method-specify.md`
  step 9.
- **Spine.** Then `ws.py set`, which clears `.WS0` and computes the spine from
  ground truth so the ticket keeps exactly one spine label.

**Run them in that order.** A trust label is the *only* signal that specify has
run, so `compute_ws` advances `.WS0` to `.WS1` on the strength of the trust
label being there (`scripts/ws.py`; `tests-local/spec-wait-states.md`, "Is it
specified has one signal"). Run `ws set` before the labels and it correctly
computes `.WS0` again, leaving the ticket reading as raw.

```console
python scripts/populate_board_fields.py <number> --difficulty <XS|S|M|L>
python scripts/op.py issue-label <number> --repo wainwmr/spem-player \
  --add "<vera... | vera skip>" --add "<UI... | UI skip>"
python scripts/ws.py set <number>
```

Verify before checkpointing: every ticket created in step 1 now carries a
Difficulty, exactly one `vera` label, exactly one `UI` label, and `.WS1`. A
ticket left at `.WS0` with no trust label is indistinguishable from a raw
unspecified one, so `specify` redoes work already done and `publish` has no
trust decision to read.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-5-ticket --from-step "1 Create tickets" --to-step "2 Set board state"
```

### 3. Update HANDOVER

In the Tickets block, fill in:

- Created (numbers and titles — bugs, tooling bugs, and ticketable tech debt)
- Skipped as duplicate (finding -> `already #NNN`)
- Duplicates commented (numbers and the evidence added)

Update Submethod timings: Ticket timestamp.

The Tickets block is the durable record of what steps 1 and 2 produced. Do not
record the checkpoint until it lists every created number.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-5-ticket --from-step "2 Set board state" --to-step "3 Update HANDOVER"
```
