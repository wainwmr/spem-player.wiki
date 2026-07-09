```text
plan-session
```

Given the user's stated intentions for the session ("I'd like to do X, Y, Z"),
curate and fit-sort **the list**, surface anything urgent they did not mention,
and give a context-budget call on what actually fits. This is the **process
side of the backlog**: not "what is on it", but "what should I pick up now,
given my context and intentions". It is the fit-function (goal 7) made into a
runnable method — the doctrine layer executed, not the artifact.

## When to run

- The user opens a work session with a set of intentions.
- Mid-session, to re-plan after the picture changes.
- Any time "what next?" must be answered against context budget, not just rank.

## Steps

### 1. Read the context budget first

Probe for the context-usage capability and, if it is available, run
`python ~/.local/bin/context.py`:

```console
if python ~/.local/bin/capability.py <AGENT> can-see-context-usage; then
  python ~/.local/bin/context.py
fi
```

The remaining budget is the constraint everything else is sorted against. Note
the figure; it drives steps 5 and 6.

### 2. Read the backlog

Read three sources before fit-sorting:

1. **The list** — open Workbench items labelled `listed`, plus the subissues of any listed parent (see step 7):

   ```console
   python scripts/op.py --agent <AGENT> perseus workbench-items --refresh
   ```

2. **Open Local items** — the full Workbench backlog, not just the promoted `listed` subset:

   ```console
   python scripts/op.py --agent <AGENT> perseus workbench-items
   ```

3. **Active plan docs** — `tests-local/plan-*.md` files with unchecked boxes or open sections:

   ```console
   ls tests-local/plan-*.md
   ```

   Skim each for outstanding work.

`perseus workbench-items` reads the GraphQL board directly, so labels are
immediately consistent (no search-index lag). `--refresh` (source 1) bypasses
the 4 h cache, so a just-promoted or just-relegated item shows at once; source 2
reuses that fresh read. Filter the items client-side: the `listed` label for the
shortlist, open state for the backlog.

### 3. Auto-close completed epics

Before curating, close any epic whose children are all done, so a finished
family drops off the list rather than lingering:

This is a GitHub mutation, so claim the workspace lock before running it and release after:

```console
python ~/.local/bin/lock.py claim <AGENT> <AGENT> --method plan-session --step "3 Auto-close epics"
python scripts/op.py epic-autoclose --close
python ~/.local/bin/lock.py release
```

This closes every epic whose `subIssuesSummary.completed == total`. plan-session
is coordinator-run, not every-boot, so closing is gated on the coordinator being
in the loop. Note what it closed for step 7's output.

### 4. Add or promote the user's named things

For each thing the user named:

- Already a backlog item → **promote** it (add the `listed` label):

  ```console
  python scripts/op.py issue-label <NNN> --repo wainwright1000/spem-tools --add "listed"
  ```

  (`promote` and `relegate` are documented in `AGENTS-LOCAL.md` but are not yet
  implemented; use the `issue-label` command above until they are.)

- Not yet tracked → **create** it (`python scripts/workbench.py add ... --type
  Local`), then promote.

Apply the naming standard (a legible imperative title naming the deliverable) to
anything you create.

### 5. Urgent scan — what the user did NOT mention

Look for genuinely urgent work the user may have missed:

- Items carrying an `urgent` label.
- Embargo-passed items now in play.
- **Context-perishable** work: anything warm in the current session whose
  enabling context dies at compaction (urgent = perishable, not deadline).
  You "do" a perishable item by spec-ing or finishing it this session, which
  converts it from perishable to fungible.

Surface these; do not silently fold them in.

### 6. Fit-sort against the budget

Rank by **fit = near-the-top x context-match x completes-in-remaining-budget**
(goal 7), not by rank alone:

- A task whose context is already warm beats a higher-ranked cold one.
- A multi-session or heavy build started in the tail of a long session is the
  anti-pattern. Defer it to a fresh boot rather than half-build it into a
  compaction.

### 7. Present and warn

Give the curated list, the fit-sorted order, the urgent finds, any epics the
step-3 auto-close closed this run, and a one-line context call: what fits now, what to defer, and the point at which you will
warn again. That point is a judgement, not a fixed line: flag when you are within
roughly 10% of the window of your own compaction trigger (a Kimi near 81%, a Claude
near 100%), and err toward flagging earlier when a heavy or unpredictable-length
task is about to start. End with one concrete recommended next action.

**Generate the render, do not rebuild it (#1132).** Run `python scripts/op.py --agent <AGENT> list-render` and pass its JSON output to the `TodoWrite` tool. Coin a short `(code)` per parent yourself and pass them as `--codes '{"NNN":"code"}'`; mark the live sub-task with `--live <NNN>`; add `--listed` for the shortlist (the `list` command). The shape below is the reference for what the generator emits, not a format to reconstruct by hand.

Example invocation:

```console
python scripts/op.py --agent <AGENT> list-render --listed --live <NNN> --codes '{"123":"T18","456":"Oppy"}'
```

Then hand the emitted JSON array to `TodoWrite`:

```text
<TodoWrite>
[
  {"content": "━━━ ALLOCATE-NOW (buildable) ━━━", "status": "pending", "activeForm": "━━━ ALLOCATE-NOW (buildable) ━━━"},
  ...
]
</TodoWrite>
```

Render the list via **`TodoWrite`** (the VS Code-native list, never a markdown
wall) as **two sections**, each opened by a divider row that is itself a todo (it
renders with a checkbox -- that is intentional). **This two-section shape is the
default for every list render** -- the `list` command and every plan-session
trigger ("show me the list", "what's next", ...); do not improvise a different
one. The shape:

```text
━━━ ALLOCATE-NOW (buildable) ━━━
  Item #NNN (code): short title          <- the live sub-task is in_progress
  ...
━━━ NEEDS YOU (undecided) ━━━
  Item #NNN (code): short title
  ...
```

- **ALLOCATE-NOW** is the computed `dispatchable` set (`python scripts/op.py
  --agent <AGENT> perseus dispatchable`; the #1046 model, never re-derived from
  raw labels). Lines read clean -- readiness is the *section*, not a per-line tag.
  Mark the one live sub-task `in_progress`, the rest `pending`. `listed` orders
  within the section (prefer listed first); it does not gate.

- **NEEDS YOU** is the full computed `undecided` set (`python scripts/op.py
  --agent <AGENT> perseus undecided`), **including unlisted items** -- a decision
  Andrew owes surfaces whether or not it is `listed`. Add a third
  **WAITING (blocked)** section only if blocked items are relevant; omit it when
  empty.

- **Always fill the list with an epic's open children; never collapse an epic to a
  single line.** An epic on the list contributes each of its OPEN child sub-issues as
  its own pickable line (board epics surface them via perseus; Workbench epics via
  their sub-issues); closed children drop off. An epic with NO open children is shown
  as one flagged line ("no open children: needs breakdown or closing"), never
  silently collapsed; the emptiness is itself the signal.

- **Flag YeahWeKnows.** Mark any list item or epic child carrying the `YeahWeKnow`
  label (a known-shipped defect we are not fixing) so it reads as deprioritised
  known-debt, not active work.

- **List the subissues, not just the parents** — the actionable unit (a parent
  epic is not pickable; its current sub-task is).

- **A listed parent lists its subissues.** The shortlist is the set of subissues of
  every `listed`-labelled item: labelling a parent lists all its subissues by
  inheritance, each rendered as its own pickable line. A subissue stays on the list
  unless explicitly relegated (delisted), which is a per-subissue override of the
  inherited listing. Give a subissue its own `listed` label only when it has no listed
  parent.

- **Prefix each subissue with `Item #NNN` then its parent's short, stable code**
  so the grouping reads at a glance: `Item #342` (T18), `Item #317` (worktree),
  `Item #323` (Oppy), and so on. Reuse a parent's code; coin a short one for a
  new parent.

- **Refer to Workbench items as `Item #NNN`**, board tickets as `Ticket #NNN`
  (the reference convention).

- Keep one item `in_progress` (the live sub-task); done items drop off (no
  history).

The **chat around the render is at most a headline sentence plus one recommended
next action** — never the backlog restated as markdown.

## v0 note

Written warm, immediately after the dance was first performed by hand (the
perishability doctrine in action). The list source, the urgent-scan heuristics,
and the context thresholds will all tighten once the list system is fully built.
