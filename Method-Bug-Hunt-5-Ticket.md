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
delegates the board mutation to `scripts/ticket.py`, which runs lock-free (it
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
not add a per-finding or per-batch gate. A large batch to triage is acceptable;
the de-dup gate (b) is the only safeguard. The filing set is:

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

b. **De-dup gate (the one safeguard).** Before drafting, search open and closed
issues for a real match:

```console
gh issue list --repo wainwmr/spem-player --state all --search "<file> <keyterms>"
```

A real match is the same file plus the same root cause or fix shape. On a real
match, **skip** this finding and record `already #NNN` against it in the step 2
Tickets log instead of filing. If it is not a match but an open ticket would
gain from the new evidence, comment on it (g) rather than file a duplicate. No
match: proceed.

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

For a **ticketable tech-debt** finding, adapt the template: the symptom is the
performance, complexity, or maintainability cost (not a user-visible failure),
and section 8 is a characterisation test or "N/A" where no failing test applies.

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

g. If it duplicates an open ticket and adds material evidence: post the new
evidence as a comment on that ticket. Stop for this finding. (A pure duplicate
with nothing to add is skipped at b, not commented.)

h. If related: note the dependency. Proceed.

i. If new: create ticket via `method-ticket.md` with the classified type —
`--type bug`, `--type "tooling bug" --area Tooling`, or `--type "tech debt"` for
ticketable tech debt (Area = the file's area).

j. Set the wait-state and trust labels: `.WS1` plus the Vera and UI decision
   (`vera...`/`vera skip`, `UI...`/`UI skip`), as `method-specify.md` step 9 does.
   The ticket carries `.WS0` from creation (step i); remove it as you add `.WS1`
   so the ticket keeps exactly one spine label.

k. Delete any specification test code from the working tree.

This step's terminal artifacts are load-bearing. Do not record the checkpoint
until every confirmed finding has reached a terminal disposition: a new ticket
created and set to `.WS1` with trust labels (i, j), skipped as a duplicate with
`already #NNN` recorded (b), a duplicate comment posted (g), or a one-line
recorded reason for not ticketing (a). The created ticket numbers are captured
for the step 2 HANDOVER write. A finding silently dropped here never becomes a
ticket.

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
