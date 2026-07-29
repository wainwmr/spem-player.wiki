# Bug-hunt reference (deep storage)

Reference material for the bug-hunt method chain, held out of the per-hunt
read and fetched by pointer on demand. A bug hunt loads the operational steps
from the `method-bug-hunt-N-*.md` files; the detail an agent needs only
occasionally (how to shape a ticket spec) lives here so the chain stays
short enough to load cheaply (Item #1382 deliverable H).

No method loads this file in bulk. Each entry is reached by the one-line
pointer left in the method step it came from. When you move or rename an entry
here, sweep the pointers that cite it (`AGENTS-LOCAL.md` § Workspace
coordination, the doc-sweep rule).

## Ticket specification template

The 11-section specification template (`method-bug-hunt-5-ticket.md` step 1c).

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
