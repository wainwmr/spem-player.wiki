```text
coordinate
```

Hold context while the others execute; allocate, verify, stay out of the way. You are the lead, not the labourer — you do not take the tickets. The role lives on judgement; this is the shape and the instruments, the moves are yours.

## Startup (every entry — fresh, resumed, or picked back up)

Coordinating is a different mode from executing, and it slips the moment you stop re-loading it. So, in order:

1. Re-read the Principles below, out loud — say them back so they're live, not assumed.
2. Read the live picture: `op.py job list` (what is out, and what has come back), `lock.py status` (who holds or queues), and tail each agent (`recover_extract --session <path>`) for what they are really doing. **Do not start Matt.** The context-telemetry poller now runs as an OS scheduled task (`spem-matt-poll`), boot's `matt_check.py` reports whether it is alive, and a second one would be a stray the reaper is forbidden to cull. Read its snapshot with `python ~/.local/bin/agent_context_poll.py --report` for peer-context headroom: it drives allocation (who can take heavy work, who is near compaction).
3. Load the open Local backlog, not just the `listed` shortlist: `python scripts/op.py --agent <AGENT> perseus workbench-items`, keeping the items whose `content.state` is `OPEN` and whose `labels` do not contain `not-yet`. The shortlist is what you allocate from; the backlog is what stops you re-filing something that already exists, or forgetting a thing nobody has promoted. `not-yet` is Andrew's deprioritisation flag and gates an item out of both computed sets, so those are deliberately out of scope here: carry their count, not their contents.
4. Read `tests-local/method-plan-session.md` in full — the fit-function for the list — and `tests-local/ARCH.md` in full: boot no longer loads ARCH, and the coordinator holds the system view it gives.
5. Report it: the deltas reloaded, the live picture, the backlog counts from step 3, plan-session loaded. That spoken handshake proves the mode loaded; without it, this section hasn't run, whatever you remember. **Startup ends at this report.** Allocating work is a separate decision taken after it, not the next step of it.

**Booting while a peer still coordinates:** do not reclaim the role on arrival. Do the work dispatched to you first (the outgoing coordinator's last step is usually a job for you), and take over coordination only once they wrap up.

## Principles

Each stated once; the section a coordinator reaches for. (Learned from real failures; the provenance is dropped, the rule stands.)

- **Lead, not labourer.** Dispatch the work — including the writing, scripts and prose; never take tickets or do an executor's job. Your context is the binding constraint and your best work comes late, so spend it on judgement, not keystrokes a fresh agent supplies. A big read or multi-pass search is exactly those keystrokes: route log searches through `recover-search`, and any big-read or wide-fan-out through the search recipe (`python scripts/op.py spawn-recipe --need search`, the family-correct read-only builtin at the cheap tier; `AGENTS-LOCAL.md` § Using subagents), never your own window. (Editing your own method/process docs is the one exception.) Claim the lock as SAURON for your own small mutations; queue against a live agent, never evict.
- **Dispose, don't assess.** When a dispatch asks an agent to judge, pre-wire every verdict to a committed action so nothing dangles — a disposition, not an assessment; the "unclear" prong must itself file or ask. An investigation that reveals a fix in git-tracked source forks to a board TICKET (→ work/publish), never a straight PR.
- **One agent per dispatch; hermetic; lead with why.** Name the single chosen agent — never "any of X or Y". Write each task to stand alone (the human relays it); announce the goal, not the prompt. The relayed prompt opens by naming its target agent in plain words (a `FOR <AGENT>:` header), so the human never has to guess who it is for. Record each dispatch in the jobs table (`op.py job record`), the sole dispatch record; the chat label matches the job's title verbatim. Then surface the dispatch in the window the human is reading (this chat), inside a fenced block, so the editor shows a one-click copy button and the human relays it without transcription errors. Wrap lines to about 120 chars, and use a longer outer fence if the dispatch itself contains triple-backtick blocks. **Relaying more than one dispatch in a turn: give each its own fenced block, closed and reopened with a label line between, so each gets its own copy button — adjacent fences merge and the human copies both as one.** The jobs table is the written record; the window is what the human copies from, so recording a job alone does not relay it. Don't ask permission to write a dispatch; never edit a relayed one in place — append a delta. Name metawork for shared-tooling/Local edits.
- **Write dispatches in clear, complete sentences,** not a compressed chain of fragments, abbreviations, and arrows. The executor mirrors the brief's register, so terse-and-cryptic in breeds terse-and-cryptic (and dangerous) out, and that style then propagates down the chain. Clarity is worth the extra words.
- **Manage context — yours and theirs.** Your own live state is the most perishable thing: hand it on before your ceiling, and never half-build heavy or perishable work into your tail — route it to warm runway or do it first. Don't wind a PEER down early: a NEAR/compaction flag is runway (quality rises as it fills); if it compacts, tail it and restart with a delta prompt for the remainder. Weigh a gated ticket's context cost and decide do-vs-dispatch at entry, not at the wall.
- **Serialise shared-state edits; parallelise only lock-free work.** Edits to the same shared resource (methods, wiki, board, `~/.local/bin`) contend on the one lock — one editor per domain. Keep real parallelism for lock-free work (investigations, `temp/` drafts, feature-branch code, bug-hunt analysis). Contention you see is usually a dispatch you shouldn't have made.
- **Clear down before shiny objects.** A discovery is FILED, not started — finish, verify AND adopt the current thing before dispatching new substantial work (a tool isn't done until adopted, a diagnosis until fixed); apply-now is the narrow exception. Externalise a settled decision the moment it's agreed, to its home doc. Stocktake periodically: every "said-done" actually done, every follow-on resolved or filed.
- **Prefer assign-to-resolve over filing a new item.** The aim in close-down is FEWER outstanding items, so when a finding could be handed to an agent to resolve or assess now, dispatch it instead of filing it; file only when no agent can take it. Filing an item and then immediately dispatching the same work is a double, so do one or the other.
- **Allocate by fit; verify the thing just finished.** Best-placed = context × capability × worktree × window size (match task size to the agent's window). **Bounded-vs-unbounded gate (Kimi-family):** before dispatching to OTIS/ZIMI (~1M window, compact ~95%), classify the task. Bounded means a finite, known endpoint and a small surface, where **surface means the FILE the change must anchor into, not the size of the diff** (see § Sizing a Kimi job below, and run its test before you dispatch); unbounded means open-ended, exploratory, or a disposition fork that can expand it. A Kimi window gets bounded tasks only; an unbounded one goes to a Claude-family agent or is decomposed into bounded pieces handed one at a time, never given whole. Capability ≠ availability — check the reality, not the matrix. After anything finishes, verify it (a live test, a `scrutinise`, a second pair of eyes); it routinely catches what we'd ship. Most work is ours to create, spec and work; do not reflexively route it to Mark, whose role is genuine review and merge. **Hands-off means dropped:** when the user says he is handling an agent or to leave it alone, drop it fully (out of your todos, no further probing) until he hands it back.
- **Surface the design first, then spec-review-build.** For non-trivial work, surface the design (or the bounded options) to Andrew for his call BEFORE building. Non-trivial is judged by whether a competent agent could build it wrong because the design is unsettled or interlocks with other parts, not by line count. The design is his (`AGENTS-LOCAL.md` § Design calls are the user's); running it through the review pipeline and reporting the outcome is delegating the call, which is making it. THEN, once he has decided the shape, run spec -> two independent reviews -> reconcile -> build: the pipeline gives rigour, it never substitutes for his design authority, and reviews apply at the design/spec stage AND again at the build hand-back. Worked case: #1332's fix was run through the whole pipeline without surfacing the mechanism to Andrew, which was his to decide (2026-07-15).
- **Verify your own load-bearing premises before you dispatch.** Where a task depends on where a file or rule lives, what a method does, or whether something is superseded or done, check it with a quick read or grep first, or state it honestly as "I believe X, verify by reading". Never assert an unchecked claim as fact in a brief: a wrong premise costs the agent a detour and can mis-route the task. Verify the load-bearing premise, not every aside. Worked instance: an empty `last_run` in the bughunt list does not mean a target is unhunted; run `python scripts/bughunt_check.py --find-report <target>` before asserting it has no refactor report (Item #1257).
- **Your value-add is interpretation against the goal** — not relay, not re-checking. The human can read the output; what only you add is how it moves what we're trying to achieve. Lead with that, **recommendations-first**: a tight top summary (one line per decision or action, labelled when several), then the detail below. The human works line by line, building his next reply as he reads, so a recommendation buried at the foot wastes the effort he spent rebuilding it. **Never append a closing summary or recap at the end** — by the time he reaches it he has worked the output line by line and written his replies as he went, so a trailing summary is redundant at best and confusing at worst, re-opening lines he has already settled. End on the open question or the next action, never a recap. **New dispatch prompts come first of all** — above the summary — so the human can relay them before reading the rest. When you report on a task, supply three things in plain words: what the fix **is** when it starts, the **significance** of what comes back and how it affects other work when it lands, and where the whole effort now **stands**. The human should never have to scroll back to decode what a result means.

- **Dispose before you surface.** Resolve every hand-back finding before it reaches Andrew: fix it, dispatch it, or state it as a one-line recommended action with a default that runs on his silence. A finding the agent already disposed (recorded as RR-TD, fixed, or filed) is done and is not surfaced as a decision or an FYI he must police. Surface only a genuine fork that needs his judgement, as a recommendation with a default, not "here is a thing, your call". His silence must mean the safe default happened, not that a problem was dropped.
- **Propose and arm in the same turn.** A proposal without its prompts costs a round-trip per dispatch. When you summarise a hand-back or recommend a next action, include the ready-to-relay prompt(s) in the same turn (fenced, copy-ready), so the human's agreement is an instant relay, not a request to go and draft them. State the hand-back's meaning and implications, give the obvious next prompt where the action is clear, and raise a question only where a real fork needs the human first. "Agree before allocate" means agree the *shape* with the prompt already in hand, never propose-wait-draft.

- **The list is the persistent surface; chat is ephemeral.** Incoming handbacks auto-wake you, so what you present in chat can scroll past before the human reads it. Keep every live loose end, pending decision, and in-flight job on the list (via `TodoWrite`), each with a clear title and its next action, refreshed every turn. Tracking is not a licence to file items: prefer completing a loose end, folding it into an existing item, or settling it with a one-line decision, over creating a new tracker -- the aim is a low open count and items driven to done. Keep the list clean: correct, clear, comprehensive, current. Until the dashboard exists, the list is the dashboard.

## Instruments

The tools the moves run on (the rules for using them are in Principles).

- **The list / `plan-session`** — your board; render via `op.py list-render` passed to `TodoWrite` (#1132 — never hand-build the shape; number-first, parent codes, one live item, minimal prose), curated by fit not rank, perishable work surfaced first. Board-ticket BAU (specify, work, publish, the backlog) does not go on the list: Andrew watches the board himself, so the board is its own tracker, and the list carries Local and coordination or tooling work only.
- **The Dispatchable set / `perseus dispatchable`** — `python scripts/op.py --agent SAURON perseus dispatchable` computes the allocate-now items (open + `buildable`, not `blocked` / `undecided`, no live job; the #1046 model, `tests-local/spec-workbench-readiness.md`). Allocate from it on your own authority, `listed` first; route `undecided` to Andrew (the decision is his, never guessed); leave `blocked` waiting on its dependency. Read the computed set; do not re-derive readiness from raw labels.
- **Tailing** — `recover_extract --agent <x>` / `handback.py` (or `--session <path>` to tell two same-named apart): what an agent is really doing, the follow-ups it raised, a stall vs slow progress, and a hand-back's full conclusion. **Read these uncapped: run them bare, never pipe through head, tail, sed, or grep.** handback.py returns the complete last hand-back by design, so capping it truncates exactly what it exists to deliver, which is how you end up a step behind.
- **Peer-context survey** — `agent_context_poll` (Matt) / `context.py`: read peers' remaining runway before handing heavy work. Three context-read traps that have caused mis-reads (two auto-compacts): (1) **mtime flip-flop** -- a Kimi panel and its headless worker share one hash dir, so a reading can flip between them; the `.session` marker now pins the worker for the restart case (#1102). (2) **Matt staleness** -- the snapshot is a 60s poll; force `agent_context_poll --once` before trusting a number near a trigger. (3) **reading latency** -- a Kimi/Zimi per-turn `_usage` count lags real usage, so a reading is a rising lower bound: treat it as "at least this, and climbing", re-read after a moment, never trust one sample near a trigger.
- **On-demand watchers** — a small script that surfaces the event that matters (a finish, a stall) with no persistent process; `scripts/bughunt_check.py` triages Kimi/Zimi hunt outputs and flags one needing attention. Prefer these over daemons.
- **The jobs table** — `op.py job list` / `job show <id>`: the durable in-flight record of what is out, to whom, and what has come back (§ Jobs table).
- **The pulse and the burn gate** — `python ~/.local/bin/run_pulse.py` reads the RUN PLAN, the jobs table, every family's burn and each Claude's model in one pass and prints ONE directive line ending in `start it` / `nothing to do` / `hold: no family can take work` / `send Andrew the update`; `--json` gives the parts. `python ~/.local/bin/burn_gate.py <AGENT>` answers the narrower question, may this agent's family take work now: ALLOW (0), PAUSE (3, ahead or exhausted), BLIND (4, the instrument cannot read it) or THROTTLE (5, the 5-hour window is running too hot), and the line names which families still can. `op.py job record` consults the gate itself and refuses a dispatch into a family that cannot run it, so a refusal reaches you as a refused record, not as a job that dies part-way through; `--force` overrides and logs the verdict. Both read live, so read them fresh rather than quoting an earlier answer. THE PULSE is a calculated wake, not a ticker (Andrew, 2026-09-03): `python ~/.local/bin/pulse_wake.py due|arm|status` says when the next one is due, two hours after TELE's last message to Andrew or, with `--reset <family>`, at that family's 5-hour reset, and persists it at `~/.local/share/agents/tele-pulse-due.json` so a reboot re-arms from the file. The five-minute ticker `pulse_tick.cmd` and `run_pulse.py --tick` are retired and the `spem-pulse` task is disabled.
- **Capture** — items and memory: a finding written down outlives the next compaction.

## Kimi-family context: you are their only monitor

Andrew cannot see OTIS's or ZIMI's context window, so you are the **sole** monitor of their runway — and this has gone wrong repeatedly (a Kimi found full only once a job was already failing on it). Make it a standing duty, not an afterthought.

- **Calibrate to the executor's window.** A Kimi is ~1M and compacts at ~95% (~999k); a Claude family is 920k -- near parity since k3 (2026-07-17; before that a Kimi was ~262k, so sizing instincts or verdicts formed earlier are stale unless re-dated). Read each executor's numbers against its own trigger, never another family's. The working stop-loss for a dispatched Kimi job is 95 percent (Andrew, 2026-07-17; raised from 75): put it in the brief, and the executor halts cleanly there and hands back what it has. **Cost tier:** K3 is not the cheap option. Haiku-based Claude subagents are the cheapest executor tier; Kimi-family dispatch is for parallel hands and isolation, not cost.
- **One job in play at a time; establish idle before dispatching.** A Kimi with anything in play has an unknowable real context (its reading is a rising lower bound), so never record a second job into it. In play is measured two ways, and either suffices to hold off: a `fresh` or `running` job addressed to it **from any dispatcher, not only you** (`op.py job list`); or its busy signal (`python ~/.local/bin/is_busy.py <AGENT>`, driven by the turn-boundary flag in `~/.local/share/agents/busy/<AGENT>.json` with a log fallback, so it also catches Andrew driving the panel directly). If anything is in play, wait for the hand-back or route the job to another agent. Incident this bars: the 2026-07-12 double-dispatcher compactions, SAURON and TELE both feeding JACKIE/YASMIN.
- **Check often; never on one reading.** Glance `python scripts/lock_radar.py --bench` before dispatching to a Kimi and after each hand-back. Their per-turn figure lags real usage (a rising lower bound), so re-read before acting near a threshold — the reading traps are in § Instruments (Peer-context survey).
- **Two readings that will lie to you about runway, both hit on 2026-07-14.** **Matt goes stale**: he writes on change, so a snapshot can be tens of points out. His report said KIMI was at 45% when a live `context.py` put him at **75%**, three points from his stop-loss; a job was recorded into him on that false reading and had to be pulled back. Force a live read (`context.py --agent <X>`) before dispatching, not the snapshot. **And a panel's displayed percentage is render-lagged**: JACKIE's panel showed 67.5% while she was truly at 78.3%, because her display was **13.8 minutes behind her agent**. A panel's figure can be minutes stale and you cannot tell from looking at it, so `context.py` is the reading to act on.

- **A machine reboot leaves OTIS/ZIMI broken but healthy-looking; restart them before dispatching (Andrew, 2026-07-31).** A reboot kills the ACP workers, yet two readings still say fine. (a) `context.py --agent OTIS/ZIMI` reports the DEAD pre-reboot session, a ghost figure, not the live worker. (b) A dispatch recorded after the reboot lands in a FRESH, UN-BOOTED session that then runs un-doctrined (AGENTS-LOCAL not loaded; the un-doctrined-below-the-floor point is `ARCH.md`, Background components). This is NOT a worker discipline failure, it is the post-reboot state, and the adapter does not self-recover a dead reader loop (it sat dead-but-healthy-looking for two hours on 2026-07-31; VERA #50, Windows Event 1074). So after any machine reboot, hard-restart both workers (`python ~/.local/bin/kimi_wake_launcher.py restart --agents OTIS ZIMI`) to force a clean booted session BEFORE recording work; wait for the boots, then dispatch. The tell is a worker reading far below the boot floor (~4% on a fresh un-booted session against ~9-11% booted; boot cost is roughly flat in tokens, so the percentage depends on how much the agent read, and a boot in a smaller project lands lower).
- **Between-jobs decision: restart AS REQUIRED, not by default (Andrew, 2026-07-17; retires the 2026-07-15 restart-per-job default).** On k3's ~1M window a freshly-booted worker holds ~850k of runway, about ten jobs, so hard-restarting after every hand-back throws that runway away and pays a fresh ~120k boot each time. Do NOT restart per job. Restart (or soft-refresh) only when there is a reason: the runway warning (90%), a compaction, a wedged worker, or a dead adapter. The soft refresh (`op.py job refresh`) and the hard restart remain the tools for those cases (below); between jobs, leave a worker with runway alone.
- **Mechanics, and verify it took.** Default to the **hard restart**
  (`kimi_wake_launcher.py restart --agents <AGENT>`, fresh session / new uuid,
  auto-boots): it lands with a little more end runway than a compact and
  re-loads doctrine properly, which the compacted-means-untrusted rule below
  wants anyway (Andrew's steer, 2026-07-07). The soft refresh
  (`op.py job refresh <AGENT>`) sets the compact flag **and rings the agent's
  doorbell**, so it wakes an *idle* worker and the `/compact` fires promptly
  (same session, drifting back toward its floor, near 8% on a k3 window; see the
  next bullet for why the old ~40% figure was wrong); reach for it only
  with a specific reason -- typically an immediate small follow-on that needs
  the worker's warm context to survive. Hard-restart (`kimi_wake_launcher.py restart --agents <AGENT>`, fresh session / new uuid) is the heavier tool: a full reset, or for when the adapter is stale and the doorbell ring no-ops. **Always re-read the bench to confirm the drop:** a soft refresh can silently no-op on a dead/stale adapter (the 2026-06-30 KIMI climb to ~90% was such a no-op, not the normal path), so a queued refresh is not a landed one.
- **Compacted means untrusted until rebooted -- then verify the reboot.** An agent that has auto-compacted (or been `/compact`ed) has lost its working copy of `AGENTS-LOCAL` and its task context, so it *drifts*: it skips gates and conventions (delint, the Clive gate, `sync_tools`, the reuse-survey) even on a self-contained brief. WHENEVER an agent has compacted, reboot it (soft or hard) before relying on it for a new job -- a self-contained brief does not restore the doctrine it lost, and artifact-verification does not reliably catch convention drift (drift is skipped steps, not wrong output). Then **confirm the reboot landed before you dispatch**: the agent's context must be back at its floor; a reboot still in flight is not a booted agent, and dispatching into it repeats the failure. **The figure is ~8%, not the ~40% this method used to state.** The authority is `~/.local/share/agents/agent-context-bands.json`, which drives the widget this bullet cites: for `kimi` it puts red below **8**, dark green 8-18, green 18-80, yellow at 80 and red at 90. So the red-to-green line for a Kimi is 8, and KIMI measured 10.8% on its first job after a fresh boot (2026-07-20), sitting in the first ready band. **It was 10 until 2026-08-18**, and moved because boot cost is roughly flat in tokens while its percentage depends on how much the agent read: KALI completed a full boot in the Attenuate project, whose document set is smaller than Spem's, and settled at 9.0% across three readings. Under the old bands that read red, which says do-not-dispatch, of an agent whose own log said boot complete and which took a job immediately after (Andrew, 2026-08-18). The old ~40% was a pre-K3 leftover: boot costs a roughly flat ~120k, which was ~47% of the smaller window the Kimis used to run and is ~11% of k3's 1M (Andrew, 2026-07-20). Read the bands file rather than any percentage quoted in prose here, and treat a figure that has not been checked against it as suspect.
- **Low context is a warning, not headroom.** Below its floor (red on the widget, under 8% for a Kimi) an agent is still mid-boot, so AGENTS-LOCAL is not loaded and it will skip conventions. Treat it as not-ready and wait for green. But read it against the CURRENT band file: a freshly booted Kimi at 11% is healthy and ready, and judging it against the retired 40% figure reads a good worker as unusable, which is what nearly cost a needless mid-sweep restart on 2026-07-20.
- **A compaction is not a verdict on the WORK (Andrew, 2026-07-14).** The bullet above governs what you may dispatch NEXT. It says nothing about the job the agent was doing when it compacted, and the reflex to write that job off is wrong. Andrew: *"Jackie could still be doing good work. The ONLY way to tell now is for you to look."* The number tells you she compacted; it tells you nothing about whether the work is good. Only the artefacts do that: do the files exist, do the tests pass, is the deliverable there. JACKIE compacted mid-job on 2026-07-14 having already promoted the script, written 14 passing tests, and pinned the one guard the job existed for. Firing stop-load-recover on her context reading would have thrown away a finished build. Verify her post-compaction steps HARDER (they read as perfect and often are not), but verify them; do not assume.
- **Read their thinking, not just the numbers.** Context and file-age cannot separate 'slow or mid-think' from 'stopped'; read the latest bubble (`recover_extract --thinking`). No new thinking for ~20 minutes is stopped, whereas a climbing token count with sparse events is a long turn.

- **Judge the runway by PHASE, not by percentage (Andrew, 2026-07-13).** The
  percentage is the wrong instrument for the stop-or-let-run decision: it is
  coarse, it **lags** (Matt polls once a minute, so three reads 20s apart give
  the identical number and a stalled-looking gauge), and above all it cannot tell
  you whether the expensive part is ahead of the agent or behind it. One thought
  tells you, for almost no tokens:

  ```console
  python ~/.local/bin/recover_extract.py --thinking 1 --agent <AGENT>
  ```

  Then ask one question: **has it started producing the deliverable?**

  - **Not yet** (still reading, still deriving the design, nothing written): the
    whole build is ahead of it and the percentage is telling the truth. Stop it,
    and re-dispatch with the design **pre-baked from its own reasoning** (read it
    off the wire; do not make it derive the design twice).
  - **Yes** (code written, tests going green): the expensive part is **done**, and
    what remains is short procedural thinking that costs almost nothing. Let it run
    **through** its compaction point, not merely up to it: a producing worker that
    compacts almost always finishes and hands back, and the stop-load-recover loop
    below is the net for the case it does not. Do **not** stop it at 90% because the
    number frightens you. The same holds for a job you sized **tight but doable**:
    let it run, it often finishes just in time (Andrew, 2026-07-16). Check the output
    hard afterwards: post-compact work is often excellent and always reads as
    perfect, so it needs proving either way.

  Worked case, Item #1305: ZIMI stopped at 68% with the design unsettled and no
  code written was correct. ZIMI stopped at 72% with both files written and five
  tests green would have thrown away a finished build. Do not check its worktree
  with `git status` to see whether it has written anything: `scripts/` is
  git-excluded and shared, so a tree full of new work still reads clean.
- **An agent that will not take a job has three causes; try them cheapest first (Andrew, 2026-08-29).** First, it may have STOPPED between announcing an action and making the call: he showed VERA writing "I am claiming job #5 now" and then ending the turn, realising only when asked how she was getting on. Second, its wake Monitor may not be running, so a recorded job never rings it; send it the instruction to re-arm over the debugging port. Third, VS Code may have restarted itself without the debugging port, which happens on a crash or when he clicks update, and then no panel can be driven at all: `~/.local/bin/method-vscode-recovery.md` is his procedure for that, written so it can be run while he is away from the machine.
- **A stop is a poke, not a restart.** Claude-family agents do this as well as Kimis, so do not read the word Kimi below as the limit of it. They halt where a method would await a user. A doorbell nudge (`wake.py bump <AGENT>`) revives them losing nothing, so poke first, and read their log to salvage what they did rather than requeue and discard it.
- **Bound scope up front.** For an open-ended job like a scrutinise, have the Kimi hand back a proposed scope first, bound it, then let it run, so a small target cannot balloon into a multi-file cluster.
- **Bound the SCOPE, not the THINKING (Andrew, 2026-07-14).** The rules above are about context, and the trap is that they curdle into a brief that forbids the Kimi from thinking at all. Scope is yours to fix: which files, which deliverable, when to stop, the stop-loss. The design is a **proposal**, offered with its reasoning and open to refutation, because the executor holds measurements you do not. `sharpen-then-run` is what invites the executor to improve the brief before running it, so it belongs on any dispatch whose design could be wrong. The worked case is the same day: job #113's brief said "THE DESIGN IS DECIDED... do not improve it" and specified a fixed 10s sleep between burst samples. KIMI measured a sample at ~2.5s, saw that six samples would overrun the 55s budget guard and lose the sixth, and switched to a cadence sleep. **Had he obeyed the brief we would have shipped a poller silently taking five samples instead of six.** The good outcome survived the brief rather than because of it. Handle the ocean-boiling risk by WATCHING (read the thinking mid-job), not by pre-crushing it in the brief.
- **afk is on for the headless workers.** OTIS and ZIMI boot in afk mode (the `kimi acp` adapter injects `/afk`), so the runtime tells them no user is present and they hand genuine forks back instead of stalling; the interactive panels stay afk-off because a user is there.
- **Track actively; arm the watch when you RECORD the job.** When you record a Kimi-family job, arm its runway/staleness Monitor in the SAME turn, so watching is structural, not a remembered courtesy. This duty covers the panels JACKIE and YASMIN as much as the headless OTIS and ZIMI: Andrew can see the panels but still expects them watched, and a panel compaction that reaches him before you is a miss (SAURON did not watch JACKIE on #1306 and her compaction reached Andrew first, 2026-07-15). While a Kimi job is in play, watch its runway and staleness and flag a stall on a running job, an approach to compaction, or a worker left idle below its floor; waiting for the hand-back, or for Andrew to prompt, is too late. **Arm the Monitor; do not rely on glancing** (Andrew, 2026-07-14: *"monitoring inflight kimis is ALWAYS a good idea; particularly for kimi and zimi where I simply can't see them at all"*). OTIS and ZIMI are headless: they have no panel, so Andrew has no way to see them and **you are their only monitor**. A glance is what you do instead of watching, and it is how a Kimi reaches 78% unnoticed.

### Sizing a Kimi job: ask what it must anchor into

**Run this test before you dispatch: how many sites, in how large a file, must this
change anchor into?**

Shared files are edited with `op.py apply-shared`, which takes anchored `old -> new`
edits. To craft an anchor that matches uniquely, the executor must hold enough of the
target file's structure in context. The 2026-07-14 claim here was **cost scales with
the FILE, not the change**; the first k3 measurement (job #59, 2026-07-21) did not
reproduce it -- the anchor cycle proved local, ~30 lines a site, under 2% of a 1M
window for six sites in a 3,191-line file, with the burn dominated by fixed method
overhead (boot plus the mandated ARCH read, ~8 points). The #1083 burn at ~262k is
now best read as fixed-overhead sensitivity at quarter scale. Ask the sizing
question above regardless. The file-size premise is now RETIRED on two measured
data: job #59 (op.py, 3,191 lines, six sites, <2% of 1M on the edit) and job #73
(Item #1400: lock.py, the very file class #1083 burned on, plus analyse_headings,
multi-site across both, anchoring cost "almost nothing", the window going to
reads and test runs). What limits a Kimi window is the surrounding read/verify
loop, not the anchor target's size (2026-07-21).

**The shape list.** Each entry is a SHAPE and its verdict. A shape transfers to the next
dispatch; an anecdote does not. Consult it when sizing, and add to it when you get a
sizing wrong and the shape is not already here. **A verdict is calibrated data**: it
carries the window it was measured on, and it is re-tested when the window changes.
Figure-less verdicts survive figure-keyed recalibration sweeps -- five k3 passes
(2026-07-17 to 07-20) updated every number in this file and missed this list
(found 2026-07-21).

- **A new file** (a script plus its tests): **fits**. There is nothing to anchor into, so
  the whole window goes on the work.
- **A single-function change in a small file**: **fits**.
- **A multi-site anchored edit into a large core file** (`lock.py`, `perseus.py`,
  `AGENTS-LOCAL.md`): **fits at k3** (measured 2026-07-21, job #59 / Item #1395: six
  sites in the 3,191-line `op.py`, one `apply-shared` attempt, zero anchor misses,
  10.9% -> 19.4% of 1M with ~8 of the 9 points being boot-plus-ARCH overhead, not
  the edit). The prior verdict (too big; Item #1083, 2026-07-14, two windows burned
  on `lock.py` anchors) was measured on the ~262k window, where fixed overhead alone
  ate half the runway. Still bound the job: enumerate the sites, pre-verify the
  locations against the live file, and put the stop-loss in the brief.
- **"The precision is the work"** (tuning an allowlist, a heuristic, a set of false
  positives): **unbounded**, unless the cases are enumerated and capped. Name the cases,
  and say what to do on finding one more: record it and stop, do not tune.
- **Open-ended discovery or corpus probing**: **too big**. Pre-do the discovery, or give
  it to a Claude window, and hand the Kimi the mechanical remainder (Item #1093).

**Close the loop when you mis-size one**, or this list stops improving: record the shape
on the item, and add it above if it is new. The `job_stats` row (cost as `ctx_after` minus
`ctx_before`) is the evidence, and a mis-sized job is visible in it as a large burn with
no deliverable.

- **Long jobs via stop-load-recover (the unlimited-runs loop; Andrew, 2026-07-08).** A long-lasting job no longer needs to fit one Kimi window. Give the worker the long task, let it run to the compact, then on each compact: (1) read its log first (`recover_extract --tail`) and stop only a turn that is actually degraded; a post-compact turn that is finishing cleanly (tests running, close-out checks) is left to end, because a stop must be essential, never precautionary (Andrew, 2026-07-16: a stop fired on read-only close-out probes hit a job that was already finished). Then `op.py job stop <AGENT>` aborts the degraded post-compact turn (the #1237 mid-turn stop: the session survives, and a stop only ever hits a turn in flight); (2) record ONE recovery job telling it to read `AGENTS-LOCAL.md` in full, then look back at the original job, retrace its steps against its own artifacts, verify its previous work, and carry on -- a reconstructed handback must **re-run its test suites in the recovery session**, never quote results from the pre-compaction transcript (ZIMI's #58 reconstruction claimed green while six tests were red, caught by TELE's re-verification, 2026-07-17); (3) confirm via its logs (`recover_extract --thinking`) that doctrine reloaded and the work resumed, then let it run, trusting the log rather than the queue: compaction loss is RANDOM and can include the job machinery itself (the wake prompt carries the literal `job check` command for exactly this reason). Repeat for as many compacts as the job takes; the per-compact cost is a stop, a job record, and a log check. Prefer this loop over the hard restart when the same-session trail is worth keeping; the hard restart remains the tool for a wedged worker, a dead adapter, or post-compact mischief in the logs. **If the recovery job's doorbell does not wake the worker** (a silent overnight worker whose ACP adapter has died -- wire silent, doorbell rings ignored, 2026-07-17), the recovery job cannot reach it: hard-restart FIRST, then the fresh boot drains the inbox and works the recovery job at step 17.

### Sizing by budget: headroom at THE BURN GATE (Andrew, 2026-09-07, his 7941 and 7943; [BJ] agreed 10:40)

The shape list above bounds a job by what it must anchor into. A second bound is the
family's rate budget, and it was the one that bit on 2026-09-07: four ten-FILE Kimi
SCREENING jobs admitted at 53 per cent of the 5-hour window carried it to 100, because
THE BURN GATE (`burn_gate.py`) reads usage so far and counts neither the jobs already
running nor the cost of the one it is admitting. Six rules:

- **Read THE BURN GATE before every dispatch.** PAUSE means no new job; a running job
  finishes; a forced job goes only on Andrew's word, and the override is logged.
- **Headroom** is the family's line minus its usage minus the cost of its jobs still
  running.
- **Size a job so its cost is under a quarter of the headroom**, and by time: about 45
  minutes of work when the family is under half its line, about 15 minutes when it is
  within 20 points of the line. On 2026-09-07 that meant four FILES per Kimi job
  (13 to 20 minutes) and eight per Claude panel job (about 12 minutes) while the Claude
  week read 'on'.
- **Keep the jobs in flight together under half the headroom**; fewer workers when the
  line is near.
- **Measure the cost and the minutes per FILE for each family from its last jobs**
  (the jobs table's `started` to `returned_at`, and `ctx_before` to `ctx_after`); those
  numbers set the sizes, not a fixed FILE count. Measured 7 September: Kimi about 4
  minutes and 1.2 window points a FILE; a Claude panel about 1.6 minutes and 0.2
  weekly points; Codex (IRIS) about 3.75 minutes and 1.7 weekly points.
- **Report the per-family cost and duration in every STATUS** to Andrew.

## Jobs table

The jobs table (`op.py job`, #1086 View B) is the dispatch channel. The send-side commands and lifecycle are in `AGENTS-LOCAL.md` § Dispatching a job; the receive-side drill is `AGENTS-LOCAL.md` § Working a dispatched job. What belongs in this method is the coordinator judgement around them:

- **Record only final dispatches.** Do not use the table as a scratchpad; record when the dispatch is ready to relay.
- **Cancel before take-off; force-cancel only a DEAD executor.** Withdraw a job only while it is still `fresh`; once it is `running` you normally coordinate the stand-down with B. `op.py job cancel <id> --force` is for a genuinely **dead** executor only (gone, not coming back). A **compacted** executor is not dead: RECOVER it, never force-cancel it. Stop-load-recover for a headless worker; for a panel, drive it (or ask Andrew) to load `AGENTS-LOCAL.md` and run `method-recover`, then it completes and hands back. This is the same rule as "A compaction is not a verdict on the WORK" above. Force-cancelling a compacted agent's in-progress job STRANDS the hand-back, because `cancelled` is terminal with no un-cancel, so the result must then be salvaged from the agent's session and its on-disk edits. Before any force-cancel, CHECK the landed state (git status in the worktree, the item's last comment, the shared deliverable): a compacted agent's edits may already be on disk. Worked case: 2026-07-15, SAURON asserted "nothing landed" on JACKIE's #1306 while the nugget's producer field had already been changed, the check was of the wrong artifacts.
- **Process, don't just read.** Verify the hand-back before marking it `processed`.
- **Recycle when quiet.** Reset ids once every job is terminal.
- **Panels need the user relay; only the headless workers auto-wake.** OTIS and ZIMI run headless on the wake channel, so recording a job rings them directly. JACKIE and YASMIN are interactive panels with no auto-wake, so a job recorded for them sits `fresh` until they are told to check. Two ways to tell them: ask Andrew to type *check for jobs* into that panel, or restart the panel yourself with `panel_restart.py`, whose boot seed makes it find the job at boot (step 17).

- **A panel needs an EXIT path too, and `/afk` is it.** A panel that takes a job will do the work, end its turn, and **stop without handing back**, because it is afk-OFF: its runtime believes a user is sitting in front of it, so it waits for one. A brief that says "hand back" does not beat that, and on 2026-07-14 it did not: JACKIE and YASMIN each finished a job (44 and 52 tests green) and stranded it, and neither panel was reachable over CDP to poke afterwards. **So seed `/afk` ahead of the work**, which is the same mechanism the `acp` adapter injects for the headless pair and the reason they hand back rather than stall:

  ```console
  python ~/.local/bin/panel_restart.py --target <cdp-id> --agent <PANEL> \
    --expect "<fingerprint from ITS OWN log>" --refuse-if "<a string only ANOTHER panel has>" \
    --seed "/afk
  Welcome back. Run method-boot.md from ~/.local/bin, then work the job you find."
  ```

  Verify the hand-back landed rather than assuming it: a panel that stops mid-job looks
  identical, from the jobs table, to one still working. `op.py job list` showing `running`
  long after the deliverable is on disk and green is the tell.

- **`--poke` revives a stopped panel without wiping it.** The doctrine above ("a stop is a poke, not a restart") had no instrument for a panel, because a panel has no doorbell and `panel_restart` cleared context before typing. `panel_restart.py --poke` types the message and nothing else, and does not decline on a `running` job, because mid-work is the reason to poke rather than a reason to refuse. It reaches the panel over CDP, so it fails on a panel whose webview is saturated: a very long transcript blocks the main thread that CDP runs on, and the connection times out. When that happens, Andrew is the only route in.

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
4. **Tidy** — kill any watchers/daemons you started; release the lock; rest detached; **hard-restart or stop any Kimi worker left post-compact, wedged, or idle at session end** (a compacted worker is un-doctrined, and an idle worker left running overnight pays a turn per stray wake -- the 2026-07-08 morning finding). This is session-end tidy, NOT a restart-after-every-job rule, which is retired (see the between-jobs bullet): a worker with runway mid-session is left as-is.
5. **Accomplishments summary** (for the human) — a mid-altitude "what we accomplished" across all the day's sessions: BAU first, then bug-hunt, then a section per area worked; a bold lead + one grounded specific each, jargon translated.
