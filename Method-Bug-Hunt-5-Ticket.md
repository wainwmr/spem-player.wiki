# Method: Bug Hunt — 5 Ticket

Ticket and PR creation for confirmed bugs and tooling bugs. Skipped if
no bugs or tooling bugs were found in step 4.

## Steps

This method is **T18-gated**: at the **end of every step**, record the
transition under this method's own name (the bug-hunt phase is in the method
name, the step number is local):

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-5-ticket --from-step "<n-1 Title>" --to-step "<n Title>"
```

The first checkpoint uses the re-init form (`--step "1 Create tickets"`, no
`--from-step`). This method holds **no workspace lock** — `method-ticket.md`
manages its own claim around the board mutation; the steps here otherwise push
nothing, so every checkpoint is the lockless form (`--method` is required so
the call records with no lock held). On a failed step, do not checkpoint — fix
and re-run it.

If step 4 found no bugs or tooling bugs, this method is skipped: record step 1
and step 2 as no-op checkpoints so the sequence stays intact, and move on.

### 1. Create tickets for confirmed bugs

For each confirmed bug or tooling bug:

a. **Definition check.** Re-read the bug and tooling bug definitions in
`AGENTS-LOCAL.md` and confirm this finding meets one of them. If not, stop —
it should not be ticketed as a bug or tooling bug.

b. **Early duplicate scan.** Check the board for the same symptom before
drafting.

c. **Coherent-unit bundling gate.** Qualifying under `doc/CONTRIBUTING.md §
Principles` is per finding, but tracking is per coherent unit of work. Before
drafting specifications, group confirmed findings in the same area that
share a root cause and fix shape into one ticket, not several. De-duplicate
against open tickets and Workbench items first. See ARCH § Design Principles: "Qualify per finding; one tracker per coherent unit".

d. **Draft specification** using the 11-section template:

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

e. **Bob review.**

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

f. **Late duplicate scan.** Re-check after specification is complete.

g. If duplicate: post spec as comment on existing ticket. Stop for this bug.

h. If related: note the dependency. Proceed.

i. If new: create ticket via `method-ticket.md`.

j. Set the wait-state and trust labels: `.WS1` plus the Vera and UI decision
   (`vera...`/`vera skip`, `UI...`/`UI skip`), as `method-specify.md` step 9 does.
   The ticket carries `.WS0` from creation (step i); remove it as you add `.WS1`
   so the ticket keeps exactly one spine label.

k. Delete any specification test code from the working tree.

This step's terminal artifacts are load-bearing. Do not record the checkpoint
until every confirmed bug has reached a terminal disposition — a new ticket
created and set to `.WS1` with trust labels (i, j), a duplicate comment posted (g), or a
one-line recorded reason for not ticketing (a) — and the created ticket
numbers are captured for the step 2 HANDOVER write. A bug silently dropped
here never becomes a ticket.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-5-ticket --step "1 Create tickets"
```

### 2. Update HANDOVER

In the Tickets block, fill in:

- Created (numbers and titles)
- Duplicates found (numbers and actions taken)

Update Submethod timings: Ticket timestamp.

The Tickets block is the durable record of what step 1 produced. Do not record
the checkpoint until it lists every created number.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-5-ticket --from-step "1 Create tickets" --to-step "2 Update HANDOVER"
```
