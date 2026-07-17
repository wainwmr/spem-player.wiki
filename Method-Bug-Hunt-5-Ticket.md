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
skipped: record step 1 and step 2 as no-op checkpoints so the sequence stays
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
  to clear the #484 bar and worth a standalone ticket).

RR-TD, False positives, and YeahWeKnow stay in the report, unchanged. For each
finding in the filing set:

a. **Definition check.** For a bug or tooling bug, re-read the bug and tooling
bug definitions in `AGENTS-LOCAL.md` and confirm the finding meets one. For a
ticketable tech-debt finding, confirm it clears the #484 bar
(`doc/CONTRIBUTING.md § Principles`) and is worth a standalone ticket, per the
analyse step's classification. If the finding meets none of these, stop: it
stays in the refactor report, not a ticket.

b. **Coherent-unit bundling gate.** Qualifying under `doc/CONTRIBUTING.md §
Principles` is per finding, but tracking is per coherent unit of work. Before
drafting specifications, group confirmed findings in the same area that
share a root cause and fix shape into one ticket, not several. De-duplicate
against open tickets and Workbench items first. The bundled ticket's
`Concerns` is the union of the concerns of the grouped findings; pass the
combined set to `method-ticket.md`.

c. **Draft specification** using the 11-section template:

1. Title (≤ 12 words, verb-first) — for a **bug**, the user-facing symptom; for a
   **tooling bug**, the developer-perceptible breakage (broken build / test / CI)

2. Symptom — for a **bug**, sensory language ("the user sees / hears / cannot");
   for a **tooling bug**, what is broken now and how it is observed (CI red, a
   test that passes vacuously, etc.)

3. Steps to reproduce
4. Expected behaviour
5. Actual behaviour
6. Affected files (with line numbers)
7. Root cause hypothesis
8. Test code (failing test that proves the bug)
9. Acceptance criteria (observable, not implementation-specific)
10. Risk and scope (what else might this touch?)
11. Notes (Mark's context, related tickets, open questions)

For a **ticketable tech-debt** finding, adapt the template: the symptom is the
performance, complexity, or maintainability cost (not a user-visible failure),
and section 8 is a characterisation test or "N/A" where no failing test applies.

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

h. Set the board fields and labels this inline specification owes. Creation
   (step g) sets Type and Area but never Difficulty (`ticket_helper` has no
   flag; it is deferred to specification), so set it here as
   `method-specify.md` step 6 does, sized from the hunt context. Then set the
   wait-state and trust labels as step 9 does: the ticket carries `.WS0` from
   creation; `ws.py set` clears `.WS0` and computes `.WS1` from ground truth so
   the ticket keeps exactly one spine label. Choose the Vera and UI labels per
   `method-specify.md` step 9.

   ```console
   python scripts/populate_board_fields.py <number> --difficulty <XS|S|M|L>
   python scripts/op.py issue-label <number> --repo wainwmr/spem-player \
     --add "<vera... | vera skip>" --add "<UI... | UI skip>"
   python scripts/ws.py set <number>
   ```

i. Delete any specification test code from the working tree.

This step's terminal artifacts are load-bearing. Do not record the checkpoint
until every confirmed finding has reached a terminal disposition: a new ticket
created and set to `.WS1` with trust labels and Difficulty (g, h), skipped as a duplicate with
`already #NNN` recorded by `method-ticket.md` Step 5, a duplicate comment posted
(e), or a one-line recorded reason for not ticketing (a). The created ticket
numbers are captured for the step 2 HANDOVER write. A finding silently dropped
here never becomes a ticket.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-5-ticket --step "1 Create tickets"
```

### 2. Update HANDOVER

In the Tickets block, fill in:

- Created (numbers and titles — bugs, tooling bugs, and ticketable tech debt)
- Skipped as duplicate (finding -> `already #NNN`)
- Duplicates commented (numbers and the evidence added)

Update Submethod timings: Ticket timestamp.

The Tickets block is the durable record of what step 1 produced. Do not record
the checkpoint until it lists every created number.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-5-ticket --from-step "1 Create tickets" --to-step "2 Update HANDOVER"
```
