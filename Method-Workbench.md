```text
workbench
```

The Spem coordinator reads this after `coordinate` (`~/.local/bin/method-coordinate.md`, the layer3 method every project coordinator loads at boot): the Spem remainder — the Workbench backlog, the shortlist, relaying dispatches in the window, Spem sprints. Until 17 September 2026 this content was `tests-local/method-coordinate.md`.

## Startup (Spem, after boot and after `coordinate`'s Startup)

1. Load the open Local backlog, not just the `listed` shortlist: `python scripts/op.py --agent <AGENT> perseus workbench-items`, keeping the items whose `content.state` is `OPEN` and whose `labels` do not contain `not-yet`. The shortlist is what you allocate from; the backlog is what stops you re-filing something that already exists, or forgetting a thing nobody has promoted. `not-yet` is Andrew's deprioritisation flag and gates an item out of both computed sets, so those are deliberately out of scope here: carry their count, not their contents.
2. Read `tests-local/method-plan-session.md` in full — the fit-function for the list — and `tests-local/ARCH.md` in full: boot no longer loads ARCH, and the coordinator holds the system view it gives.
Fold the backlog counts and the plan-session and ARCH reads into the `coordinate` Startup report; the handshake is one, not two.

## Principles

- **Relay dispatches through Andrew.** After recording a job, surface the dispatch in the window the human is reading (this chat), inside a fenced block, so the editor shows a one-click copy button and the human relays it without transcription errors. Wrap lines to about 120 chars, and use a longer outer fence if the dispatch itself contains triple-backtick blocks. **Relaying more than one dispatch in a turn: give each its own fenced block, closed and reopened with a label line between, so each gets its own copy button — adjacent fences merge and the human copies both as one.** The jobs table is the written record; the window is what the human copies from, so recording a job alone does not relay it. Don't ask permission to write a dispatch; never edit a relayed one in place — append a delta. Name metawork for shared-tooling/Local edits.
- **New dispatch prompts come first of all** — above the summary — so the human can relay them before reading the rest.

- **The list is the persistent surface; chat is ephemeral.** Incoming handbacks auto-wake you, so what you present in chat can scroll past before the human reads it. Keep every live loose end, pending decision, and in-flight job on the list (via `TodoWrite`), each with a clear title and its next action, refreshed every turn. Tracking is not a licence to file items: prefer completing a loose end, folding it into an existing item, or settling it with a one-line decision, over creating a new tracker -- the aim is a low open count and items driven to done. Keep the list clean: correct, clear, comprehensive, current. Until the dashboard exists, the list is the dashboard.

## Instruments

- **The list / `plan-session`** — your board; render via `op.py list-render` passed to `TodoWrite` (#1132 — never hand-build the shape; number-first, parent codes, one live item, minimal prose), curated by fit not rank, perishable work surfaced first. Board-ticket BAU (specify, work, publish, the backlog) does not go on the list: Andrew watches the board himself, so the board is its own tracker, and the list carries Local and coordination or tooling work only.
- **The Dispatchable set / `perseus dispatchable`** — `python scripts/op.py --agent SAURON perseus dispatchable` computes the allocate-now items (open + `buildable`, not `blocked` / `undecided`, no live job; the #1046 model, whose spec is retired - the decision record is the note on Workbench item #1046). Allocate from it on your own authority, `listed` first; route `undecided` to Andrew (the decision is his, never guessed); leave `blocked` waiting on its dependency. Read the computed set; do not re-derive readiness from raw labels.

## Sprints

A coordinator-led focused push that drives a messy area — a cluster of tickets, items and half-finished plans no one can hold — to a tracked, parallelised, closing state. Reach for one when an area has decayed into cross-referencing half-done work, the topic is bounded and worth finishing (not open-ended BAU), and idle agents are free. The sprint-specific moves (the shared rules are § Principles in `~/.local/bin/method-coordinate.md`):

- **Map before acting** — delegate the cluster gather (items, docs, cross-links, each flagged done/dup/live) to a subagent, so your context goes on judgement, not reading.
- **Consolidate first** — close the done/dup/stale, merge overlaps, make one epic and link the children, create the missing tracker for any orphaned plan; then re-scope each item to what *remains*.
- **Dogfood a new method** on one real artifact before relying on it — it validates and calibrates in one run.
