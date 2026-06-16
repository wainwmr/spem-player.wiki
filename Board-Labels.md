# Board Labels

**Status:** model agreed 2026-06-15; implementation pending (Workbench Item #550).
Full design and the auditor's allowed-state constraints live in
`tests-local/spec-wait-states.md`. This page is the high-level rationale.

The board is a deliberately narrow kanban (Todo / In Progress / Review / Done).
Rather than add columns, we carry sub-state in **labels**. The redesign below
keeps that choice but makes the labels logically consistent.

## The current system

Workflow labels in use today: `specified`, `to publish`, `pr park`, `vera`, plus
the holds `stop!`, `question`, `expensive`, and the intake flag `needs-triage`.
(`dependencies` / `javascript` / `github_actions` are dependabot's own labels on
dependency-update PRs, not part of our workflow.)

## The problems

- **The column lies.** Humans and agents do not reliably move cards between
  columns, so a card's column shows where it was *left*, not its actual state.
- **`vera` is triple-booked.** It means "this needs a gate" *and* "the gate is
  owed" *and* (permanently) "always re-gate". So you cannot tell from the board
  whether Vera has been **done**, or is still **owed**, or was never needed.
- **`pr park` cannot be trusted to mean "ready".** It was being applied to
  tickets whose gate had not run (ticket #598), so "parked" did not reliably mean
  "work done, gate settled, just queued".
- **Redo-PRs cause confusion.** When Mark bounces a PR we pull the ticket back to
  In Progress to rework it, but the open PR persists and the gate status from the
  first round is stale — nothing on the board distinguishes "being reworked" from
  "fresh work", or signals that the rework needs re-gating.

## The proposed model: three orthogonal label families

Each card reads as **one progress state + two trust states (Vera, UI) + any flags**.
A regular bedrock makes exceptions legible.

- **Spine — `.WSx`** (exactly one; the lifecycle, numbered):
  - `.WS0` raw ticket (Todo, not specified)
  - `.WS1` specified (Todo)
  - `.WS2` in work / pre-PR (branch, no open PR)
  - `.WS3` PR open (Review, or In Progress if being reworked)
  - `.WS4` merged
  - `.WS9` abandoned (closed not-planned / duplicate)
  - The spine is a **script-computed projection of the real world** (column,
    branch, open PR, close reason) and is deliberately redundant with the column,
    so a `.WS2` sitting in the Review column visibly stands out as misplaced.
- **Trust — two enums** (each exactly one, from specify on; orthogonal):
  - **Vera** (code-review gate): `vera...` (gate owed, not yet run — not
    trustworthy), `vera skip` (deliberately not gated), `vera done` (gated and passed).
  - **UI** (human visual sign-off): `UI...` (sign-off owed — not trustworthy for an
    unattended publish), `UI skip` (no user-visible change), `UI done` (a human
    signed off the rendered result).
- **Flags** (zero or more, orthogonal): `ready` (work complete, handed off),
  `parked` (ready but held off the Review queue), `rework!` (Mark bounced it, our
  court), plus the unchanged `stop!`, `question`, `expensive`, `needs-triage`.

The cross-checks that catch the old bugs: `parked` requires **both** trust axes
settled (`vera done`/`vera skip` and `UI done`/`UI skip`), so "parked before gating"
is flagged (that was #598), and an open PR (`.WS3`) cannot carry `vera...` or `UI...`
(a PR can't be open with a gate or a sign-off still owed).

## Key decisions, and why

- **Numbered `.WSx`, not descriptive words.** A regular ordinal run lets an
  anomaly (`.WS2` where you expect `.WS1`) pop in a way a list of varied words
  cannot — and colour is already saturated on the board.
- **The spine is redundant with the column on purpose.** The column records where
  a card was left; the .WSx records its re-derived actual state. In a healthy
  system they agree; the gap *is* the misplacement detector, and it sharpens as
  the system gets cleaner.
- **Trust is a three-value enum, not a single flag.** A lone `vera` flag forces
  you to infer done-ness from *absence*, which is exactly the ambiguity that bit
  us. Three explicit values (owed / skip / done) say it on the card's face.
- **The Vera decision moves to `specify`; `publish` obeys it, no override.**
  Whether to gate is orthogonal to the normal flow and is sometimes a deliberate
  "do not gate this" (e.g. the PR that fixes a broken Vera). Once we have decided
  `vera skip` and not reverted it, publish trusts that decision.
- **`rework!` resets `vera done` -> `vera...`.** A reworked diff is new code and
  must be re-gated; a deliberate `vera skip` is left alone. It resets `UI done` ->
  `UI...` the same way (a reworked diff may change what the user sees).
- **A second trust axis, `UI`, mirrors Vera so parked tickets can auto-unpark
  unattended.** The publish UI sign-off is the one human step left in an automated
  re-publish; encoding it as a label (`UI...` owed / `UI done` / `UI skip`) lets the
  unattended run know whether a sign-off is still owed. `parked` requires UI settled,
  so a parked ticket is sign-off-clear by construction — auto-unpark never silently
  skips a needed human check.
- **`parked` and `rework!` are flags, not spine states.** Parking may never
  happen for a given ticket; folding it into the numbered spine would imply a
  normal 1->2->3 step that isn't one. Keeping the spine purely linear is what
  makes the ordinal-anomaly cue work.
- **`ready` exists because "work is done" has no other signal.** It distinguishes
  a finished, handed-off branch from one still being coded — the job the old
  `to publish` did, which a bare `.WS2` would lose.
- **Computed vs decided.** `.WSx`/`parked`/`rework!` are computed from the world,
  so methods read the world (the open PR, the branch, the lock), never the label,
  and correct a stale label in passing — a wrong label never misroutes work.
  Trust and the holds are *decided* (no other signal), so methods act on them.
- **Labels, not Project fields.** A single-select field would enforce
  "exactly one" for free, but labels are more visible on the card and the methods
  already key on labels; the "exactly one" invariant is enforced by the `ws`
  script instead.

## See also

- `tests-local/spec-wait-states.md` — the build-ready spec (constraints table,
  the `ws` script, the method/script sweep, and the migration).
- Workbench Item #550 — implementation tracker.
