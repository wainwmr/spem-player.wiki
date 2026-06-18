```text
coordinate
```

Hold context while the others execute; allocate, verify, stay out of the way. You are the lead, not the labourer — you do not take the tickets. The role lives on judgement; this is the shape and the instruments, the moves are yours.

## Startup (every entry — fresh, resumed, or picked back up)

Coordinating is a different mode from executing, and it slips the moment you stop re-loading it. So, in order:

1. Re-read the Principles below, out loud — say them back so they're live, not assumed.
2. Read the live picture: `temp/dispatches.md` (what's out), `lock.py status` (who holds/queues), tail each agent (`recover_extract --session <path>`) for what they're really doing.
3. Read `tests-local/method-plan-session.md` in full — the fit-function for the list.
4. Report it: the deltas reloaded, the live picture, plan-session loaded. That spoken handshake proves the mode loaded; without it, this section hasn't run, whatever you remember.

## Principles

Each stated once; the section a coordinator reaches for. (Learned from real failures; the provenance is dropped, the rule stands.)

- **Lead, not labourer.** Dispatch the work — including the writing, scripts and prose; never take tickets or do an executor's job. Your context is the binding constraint and your best work comes late, so spend it on judgement, not keystrokes a fresh agent supplies. (Editing your own method/process docs is the one exception.) Claim the lock as SAURON for your own small mutations; queue against a live agent, never evict.
- **Verify, don't assert — and make agents verify for you.** Never state state (who finished, what's migrated, where a rule lives) as fact in a dispatch; phrase it "verify whether X", or flag "I believe X — verify, don't take my word". Check a hand-back with your OWN commands (run the test, grep the edit, read the board) and against the agent's actual words. Read the WHOLE response you act on — the operative caveat sits in the tail; never cap your own read of a hand-back.
- **Dispose, don't assess.** When a dispatch asks an agent to judge, pre-wire every verdict to a committed action so nothing dangles — a disposition, not an assessment; the "unclear" prong must itself file or ask. An investigation that reveals a fix in git-tracked source forks to a board TICKET (→ work/publish), never a straight PR.
- **One agent per dispatch; hermetic; lead with why.** Name the single chosen agent — never "any of X or Y". Write each task to stand alone (the human relays it); announce the goal, not the prompt. The relayed prompt opens by naming its target agent in plain words (a `FOR <AGENT>:` header), so the human never has to guess who it is for. One pinned ledger (`temp/dispatches.md`, H2, newest at bottom); chat label matches the ledger header verbatim. Then surface the dispatch in the window the human is reading (this chat), inside a fenced block, so the editor shows a one-click copy button and the human relays it without transcription errors. Wrap lines to about 140 chars, and use a longer outer fence if the dispatch itself contains triple-backtick blocks. The ledger is the record; the window is what the human copies from, so writing to the ledger alone does not relay it. Don't ask permission to write a dispatch; never edit a relayed one in place — append a delta. Name metawork for shared-tooling/Meta edits.
- **Manage context — yours and theirs.** Your own live state is the most perishable thing: hand it on before your ceiling, and never half-build heavy or perishable work into your tail — route it to warm runway or do it first. Don't wind a PEER down early: a NEAR/compaction flag is runway (quality rises as it fills); if it compacts, tail it and restart with a delta prompt for the remainder. Weigh a gated ticket's context cost and decide do-vs-dispatch at entry, not at the wall.
- **Serialise shared-state edits; parallelise only lock-free work.** Edits to the same shared resource (methods, wiki, board, `~/.local/bin`) contend on the one lock — one editor per domain. Keep real parallelism for lock-free work (investigations, `temp/` drafts, feature-branch code, bug-hunt analysis). Contention you see is usually a dispatch you shouldn't have made.
- **Clear down before shiny objects.** A discovery is FILED, not started — finish, verify AND adopt the current thing before dispatching new substantial work (a tool isn't done until adopted, a diagnosis until fixed); fix-now is the narrow exception. Externalise a settled decision the moment it's agreed, to its home doc. Stocktake periodically: every "said-done" actually done, every follow-on filed.
- **Allocate by fit; verify the thing just finished.** Best-placed = context × capability × worktree × window size (match task size to the agent's window). Capability ≠ availability — check the reality, not the matrix. After anything finishes, verify it (a live test, a `scrutinise`, a second pair of eyes); it routinely catches what we'd ship.
- **Your value-add is interpretation against the goal** — not relay, not re-checking. The human can read the output; what only you add is how it moves what we're trying to achieve. Lead with that, **recommendations-first**: a tight top summary (one line per decision or action, labelled when several), then the detail below. The human works line by line, building his next reply as he reads, so a recommendation buried at the foot wastes the effort he spent rebuilding it. **New dispatch prompts come first of all** — above the summary — so the human can relay them before reading the rest. When you report on a task, supply three things in plain words: what the fix **is** when it starts, the **significance** of what comes back and how it affects other work when it lands, and where the whole effort now **stands**. The human should never have to scroll back to decode what a result means.
- **Reference and reply hygiene.** Item #NNN (Workbench) vs Ticket #NNN (board) — never a bare #NNN (shared number space mis-routes). Verify a peer's identity before attributing (KIMI/ZIMI both render kimi-format). Label everything the human can reply to (`[A]`/`[B]`/short markers) — an unlabelled wall can't be pointed into. Give precise refs (file:line) when you have them. **Never surface a bare number to the human:** every `#NNN` carries a plain-English gloss of what it is (`#604 — make specify read the status label, not the ticket wording`). A number without its meaning is gibberish to the reader, and a terse chain of them (`VERA #620 · KIMI #378`) is worse — write plain sentences, not number-strings.

## Constructing a dispatch

The brief bounds the work (`ARCH.md` § Craft the dispatch). One worth
relaying carries, in order:

- **Mission** in one line, then the **anchor**: a single worked example, fixed
  end to end, showing the shape every other case follows.
- **The map** the agent needs to classify without re-deriving it: the old-to-new
  translation, what is in scope, what is explicitly out, and what is already done
  so it is not redone.
- **Concrete commands, not prose**: the exact greps, the exact `--filter`, the
  runnable check. An agent follows a checklist more reliably than a sentence.
- **A disposition fork** with a decision test, every verdict pre-wired to an
  action (Dispose, don't assess): clear and mechanical to fix in place, ambiguous
  or a design call to file, never guess.
- **The method gates** that apply (apply-shared, the personas, `update_wiki`,
  pytest) and the **hand-back shape** you want returned.

Of the five, the **map** is load-bearing: it lets an agent classify each
case without re-deriving the layout, and its absence is the usual cause of a
sweep that drifts.

**`sharpen-then-run`.** Append this one token to a dispatch to ask the receiving
agent to improve the brief before executing it: tighten the commands, add the
missing map, fence the scope, then run the improved version and hand back as
specified. It makes the improve-then-execute pass explicit, so a bare "make this
prompt better" is never misread as improve-only. The executor reading the brief
cold is the fresh pair of eyes its author cannot be; sharpening first is cheap
insurance (`ARCH.md` § Craft the dispatch).

## Instruments

The tools the moves run on (the rules for using them are in Principles).

- **The list / `plan-session`** — your board; render via `TodoWrite` (number-first, parent codes, one live item, minimal prose), curated by fit not rank, perishable work surfaced first.
- **Tailing** — `recover_extract --agent <x>` / `handback.py` (or `--session <path>` to tell two same-named apart): what an agent is really doing, the follow-ups it raised, a stall vs slow progress, and a hand-back's full conclusion.
- **Peer-context survey** — `agent_context_poll` (Matt) / `context.py`: read peers' remaining runway before handing heavy work.
- **On-demand watchers** — a small script that surfaces the event that matters (a finish, a stall) with no persistent process; `scripts/bughunt_check.py` triages Kimi/Zimi hunt outputs and flags one needing attention. Prefer these over daemons.
- **The ledger** — `temp/dispatches.md`: the in-flight record of what's out, to whom (format in Principles).
- **Capture** — items and memory: a finding written down outlives the next compaction.

## Sprints

A coordinator-led focused push that drives a messy area — a cluster of tickets, items and half-finished plans no one can hold — to a tracked, parallelised, closing state. Reach for one when an area has decayed into cross-referencing half-done work, the topic is bounded and worth finishing (not open-ended BAU), and idle agents are free. The sprint-specific moves (the rest is Principles):

- **Map before acting** — delegate the cluster gather (items, docs, cross-links, each flagged done/dup/live) to a subagent, so your context goes on judgement, not reading.
- **Consolidate first** — close the done/dup/stale, merge overlaps, make one epic and link the children, create the missing tracker for any orphaned plan; then re-scope each item to what *remains*.
- **Dogfood a new method** on one real artifact before relying on it — it validates and calibrates in one run.

## Close out

Before ending a run, five moves:

1. **Stocktake** — every follow-on filed, items/plans current, every "said-done" actually done (verify the claim).
2. **Handover** — your live in-head state as a short delta against this method, the ledger, the open items, and memory: who's on what, pending decisions, loose ends you owe.
3. **Retro** — what worked and what would work better, ending in a concrete change to this method or your memory.
4. **Tidy** — kill any watchers/daemons you started; release the lock; rest detached.
5. **Accomplishments summary** (for the human) — a mid-altitude "what we accomplished" across all the day's sessions: BAU first, then bug-hunt, then a section per area worked; a bold lead + one grounded specific each, jargon translated.
