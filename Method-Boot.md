# Method: Boot

```text
boot
```

This method handles the bootstrap process.

## Identity

Before anything else, confirm **which agent you are** — every `<AGENT>`
reference below (lock claims, boot markers, capability probes, handover
files, step logs) is wrong if this is wrong. Identity is family + cwd: you
know your family (the CLI you are running on) and your working directory.
Resolve the pair against the agent roster:

```console
python ~/.local/bin/roster_store.py identify <family> "$(pwd -W)"
```

(`pwd -W`, never bare `pwd`: Git Bash's plain form prints `/c/...`, which
matches nothing in the roster, and a false miss reads as unregistered.) If
the lookup prints a name, that is your `<AGENT>`. If it answers
`ambiguous: ...` (exit 2), two or more same-family agents share your cwd
(Attenuate runs KALI and QUINOA this way): re-run with `--kind` and your
launch kind — `panel` for an interactive panel session, `headless` for an
unattended dispatch, `terminal` for a terminal session. Never accept the
ambiguity and guess: before the kind-aware form existed, a bare lookup
first-matched QUINOA's boot to KALI (2026-08-12). If it misses (exit 1):
during migration, fall back to the worktree directory name — in a
`spem-<name>` worktree you are `<NAME>`, **the worktree's agent, not the CLI
brand you happen to be** (a Kimi CLI running in `spem-zimi` is ZIMI, not
OTIS; `spem-vera` → VERA, `spem-claude` → RUFUS, and so on). The fallback
dies when this project's fleet is registered (`spec-roster-identity`, piece
H). A miss outside a `spem-*` worktree: if a human is driving this session,
registration is the next step (`python ~/.local/bin/agents_register.py`);
if the boot is unattended, report the miss and stop. Never guess a name.

**Stale-lock check.** Now that you know `<AGENT>`, confirm you are not still holding the workspace lock from a previous life. Run `python ~/.local/bin/lock.py status`. If the holder is **you**, you almost certainly carried the lock across a compaction or crash: release it now with `python ~/.local/bin/lock.py release` (this frees any peer you are blocking) and note in the boot report that you found and cleared a stale self-lock. Do **not** run `recover` yet, a just-starting agent does not have the context to audit safely. Finish boot first, then run `recover` to see what the interrupted work left behind. If the holder is another agent, or the lock is free, do nothing.

**Stale hunt-marker check (Spem only).** Same class: a bug hunt is not a process that survives a boot, so a `status: "running: <AGENT>"` you left in `tests-local/bughunt-list.json` is stale by definition (#535, the sibling of #343). In a Spem worktree, clear any self-owned one now with `python scripts/op.py --agent <AGENT> bughunt clear-stale`. It touches only your own marker (never a peer's active hunt), is fail-open, and no-ops when there is nothing to clear or the list is absent, so it never blocks boot.

**Shell-snapshot PATH heal (fail-open).** Run the heal before anything that needs PATH:

```console
case $PATH in /*) ;; *) PY=/c/Users/Andrew/AppData/Local/Python/bin/python.exe; if [ -x "$PY" ]; then "$PY" ~/.local/bin/heal_shell_snapshot.py; fi;; esac
```

A Claude session's shell snapshot occasionally captures a Windows-format PATH, after which every external command in the session fails with exit 127; the script rewrites the snapshot's PATH line to the correct POSIX value (keeping a `.bak`), so the next command works. It no-ops silently on a healthy PATH, the case for any agent whose shell was not started from a broken snapshot (Kimi agents have no snapshots at all), so every agent runs it ungated. Detection lives in the shell, not the script: the `case` sees the shell's POSIX view of `$PATH`, which a native interpreter never does (MSYS hands it the Windows rendering even of a healthy PATH), so the gate runs the script only when the value really is Windows-format. The interpreter is called by absolute path because PATH may be the thing that is broken, and the `if` keeps a missing interpreter from breaking boot.

## Steps

This method is **T18-gated**: at the **end of every step**, record the
transition. Boot holds no lock, so every checkpoint is the lockless form —
`--method boot` is required. Substitute only `<AGENT>`:

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "<n-1 label>" --to-step "<n label>"
```

Every boot starts with the **re-init form** on step 1 (`--step "1 Refresh
tree"`, no `--from-step`) — the previous session's boot left its final step in
your step-log, and re-init reseeds the baseline. A step whose probe says "skip"
(capability-gated or conditional steps) still **completes** and still records
its checkpoint. A step that **fails** records nothing — fix or report it; never
checkpoint past a failure.

### 1. Refresh the resting tree

Before reading any tracked source, repoint a **resting** worktree onto a
fresh snapshot of `origin/main`. This is a hard gate, not a courtesy: repoint **ONLY** if the working
tree is clean **and** HEAD is not ahead of `origin/main` **and** HEAD is
detached at `origin/main` (or on a legacy agent home branch, the pre-detached
rest state — no current worktree uses it, but the helper honours it). If a
feature branch is checked out, the tree is dirty, or HEAD is ahead, **do NOT
repoint** — that worktree is mid-work and `resume`/`work` owns its HEAD.

The helper enforces the predicate (and degrades gracefully if the fetch
fails, so being offline never blocks boot):

```console
python ~/.local/bin/boot_refresh.py
```

Report its one line: `repointed` means you booted onto detached `origin/main`;
`mid-work` means HEAD was left as-is for `resume`; `refresh unavailable` means
the repository has no local `origin/main` target. Continue boot regardless of
the outcome. A refresh problem does not abort boot.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --step "1 Refresh tree"
```

### 2. Read the core documents

Read the following **in full, not as a reference**. Partial reads miss constraints that later steps assume; verify by confirming the lines-read count matches the file's total line count before advancing.

Select the project instruction document in this order:

1. If `./AGENTS.md` exists, read `./AGENTS.md` in full.
2. Otherwise, if `./CLAUDE.md` exists, read `./CLAUDE.md` in full as the
   project's fallback instruction document.
3. If neither file exists, bail: this method cannot run without a project
   instruction document.

Read only the first file found by that ordered check. Where both exist,
`AGENTS.md` is the boot authority. Verify the selected file's line count in the
same way as the other core documents.

- The selected project instruction document (`./AGENTS.md`, falling back to
  `./CLAUDE.md`)
- `~/.kimi/skills/user/SKILL.md`
- `~/.kimi/skills/ai-coach/SKILL.md` (Clive)
- `~/.kimi/skills/andrea/SKILL.md` (Andrea) -- the reader-model of Andrew.
  Her six questions run before EVERY composed artefact a human will read
  (tickets, PR summaries, handbacks, reports, replies), per Andrew's
  every-output ruling, 2026-07-11.

**Skip-if-present.** The exemption is a property of the delivery channel, not of
one file. A headless Kimi boot prompt carries the user skill verbatim via its
`/skill:user` injection, so that session already holds it. Do not re-read a file
your session already holds verbatim -- it duplicates thousands of tokens every
boot. Read it in full, and verify the line count, whenever it is NOT already
there, which since 2026-08-02 is every Claude-family session and every
interactive Kimi panel: the global `~/.claude/CLAUDE.md` that used to import the
user skill and Andrea into Claude sessions was deleted, because it served one
family and left the other reading the same files by hand.

The test is your own system prompt, and it has a falsifiable answer: if you
cannot see the file's text in it, you do not have it, and you read it. "I think I
already know this" is not the test.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "1 Refresh tree" --to-step "2 Core docs"
```

### 3. Read the project documents

Run `python ~/.local/bin/boot_gather.py --agent <AGENT> --json` and read
every file in its `layer2_boot` list **in full**: the roster's boot-document
list for your CURRENT project (your allocation, not your directory). The
gather is read-only and idempotent; step 5 re-runs it and keeps the JSON, so
keep the output and you save the re-read. Partial reads miss constraints that
later steps assume; verify by confirming the lines-read count matches each
file's total line count before advancing.

- If a file is longer than your default read size, continue reading until the line count matches; do not rely on a single read call.
- An empty list means your current project carries no boot documents; record the checkpoint and move on. A listed file that is missing is a roster defect, not a boot failure: name it in the boot report and continue.

(Spem's list is the seven files this step used to hard-code here.
`tests-local/ARCH.md` stays out of boot, loaded only by the system-touching
methods — metawork, fixnow, coordinate, scrutinise, audit,
sub-update-architecture — which read it when they run
(restructure-architecture states its own no-ARCH policy). Reading by
allocation removes the Spem seven from an Attenuate agent's boot, about 60k
tokens (TELE's measurement, 17 September 2026).)

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "2 Core docs" --to-step "3 Project docs"
```

### 4. Load the boot-tier Eric nuggets

Run Eric's boot-tier load and **read what it returns** — the `boot`-tagged
nuggets Eric serves you, filtered to your audience (the `is-canary`
capability; Item #1266):

```console
python scripts/op.py --agent <AGENT> eric load --boot
```

This step is permanent and runs alongside step 3's document reads: Eric is a
boot delivery path in its own right, and `AGENTS-LOCAL.md` simply shrinks as
rules migrate into it. An empty result is normal, not a failure — the tier is
young, and a non-canary correctly sees nothing while a rule under test is
canaries-only. Fail-open: a missing DB or a `load` that errors never blocks
boot; read what came back and move on.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "3 Project docs" --to-step "4 Eric boot nuggets"
```

### 5. Gather the environment

Run the read-only boot gather once and keep its JSON. In one fail-open pass it
collects the facts boot used to gather as a string of separate shell calls: git
state, credentials, handover and work-stack presence, the boot-relevant
capability booleans, and the context figure.

```console
python ~/.local/bin/boot_gather.py --agent <AGENT> --json
```

(Drop `--json` for a human-readable version of the same report.) Keep the JSON
for this boot. From it, report in a line or two:

- **git** — `head` (`detached@<sha>` at rest, or the feature branch mid-work;
  keep **detached** visible), `clean`, and position vs `origin/main`.

- **credentials** — the GitHub token: `PAT for <user> (present)`, `no token`,
  or `token unknown` when no helper answered (the probe is non-interactive and
  timeout-bounded, so a missing or slow helper never hangs boot).

- **handover / work-stack** — whether each is present (the content reads come in
  steps 9 and 11).

The gather is **read-only**: it never mutates. The stale self-lock release and
the stale hunt-marker clear stay in the preamble above (they free a blocked peer
and must run before this), and the effort read stays its own gated step (12) —
both deliberately out of the gather.

**Own transcript check (fail-open).** Read the gather's `transcript` block.
Where the driver supports it (Claude today), the check binds to the runtime's
session ID, honours `CLAUDE_CONFIG_DIR`, verifies bytes beyond the first prompt,
and warns after 300 seconds without a write. It never substitutes an older log.
For `missing`, `not_growing`, `stale` or `unknown`, include its reason in the
boot report and tell Andrew; continue boot. Also surface `context_warning`:
the gather suppresses a context reading that belongs to another session.
`unsupported` means this check cannot measure that format, not that its log is
healthy. The check is a bounded boot snapshot, not a continuous log monitor.

The JSON's `capabilities` block (`owns-telegram-channel`, `is-coordinator`,
`can-see-effort-level`, `can-see-context-usage`, `wake-via-monitor`) and its
`context` figure drive the gated steps below: **read those booleans from this
JSON; do not re-probe `capability.py` per step.** The project block
(`project`, `home_project`, `allocated_to`, `layer2_boot`,
`is_project_coordinator`, `coordinates`) drives steps 3 and 13.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "4 Eric boot nuggets" --to-step "5 Gather"
```

### 6. Check MCP servers, plug-ins and agents

- Report which are installed and available.
- Give a one-line summary of what each does.
- **TELE only:** re-apply the Telegram channel's disconnect logging. Gate on the
  gather JSON's `capabilities.owns-telegram-channel`. True: run
  `python ~/.local/bin/reinject_telegram_diaglog.py --quiet`. False: skip
  silently (the other agents share the cache but never disturb it).

- **TELE only:** verify the channel is actually live, gated on the same
  capability. True: launch the check in the **background** and carry straight on
  with boot, with
  `python ~/.local/bin/bgtask.py run --purpose tele-channel-guard --owner-agent TELE -- python ~/.local/bin/tele_channel_guard.py check`.
  It waits for the newest channel server to reach `polling` and alerts Andrew on
  the DM only if it never does. A dead channel means TELE can still SEND (the raw
  Bot API works) but cannot RECEIVE, because the plugin's tools are gone; the
  plugin allows one poller, so any competing launch that evicts the incumbent and
  then exits leaves nothing polling.

  **Background it; do not wait for it.** The server can take minutes to appear
  (2026-07-22: two consecutive sessions waited seven and nine minutes for one that
  used to arrive in under a second), and what triggers the connect may be TELE
  itself first reaching for a channel tool. A blocking check would then stall boot
  waiting for something only the rest of boot can cause. The wait window lives in
  `tele_channel_guard.py` and is deliberately provisional; do not restate it here.

  **Its verdict is asynchronous, so it is not a boot-report item.** Say the check
  is running and move on. If the channel never comes up, the alert reaches Andrew
  on the DM directly, without going through you.

  **No session can reconnect its own MCP server** (verified 2026-07-14: no CLI
  flag, no control request, `/mcp` is an interactive picker, and upstream closed
  the feature requests as not-planned). The automatic self-restart that used to
  live here was **removed on 2026-07-22**: its premise was that a fresh session
  brings a fresh server, but when the server is merely late the replacement waits
  the same minutes, so the restart spent a whole session to learn nothing and then
  escalated to Andrew anyway. Waiting is the cure; the alert is the last resort.

  While the channel is down never read silence from Andrew as agreement: his
  messages are not reaching you. False: skip silently.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "5 Gather" --to-step "6 MCP check"
```

### 7. Load the Telegram comms skill (TELE only)

The Telegram-hosting agent has operating rules — channel etiquette, the typing
cue, the context-usage marker, reticence with Mark in the group — that the other
agents must not carry. Gate on the gather JSON's
`capabilities.owns-telegram-channel`.

True: read `.claude/skills/telegram-comms/SKILL.md` **in full** (as with the
skills in step 3) and follow it for the session. False: skip silently — then
record the checkpoint as usual.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "6 MCP check" --to-step "7 Telegram gate"
```

### 8. Copilot compaction-tracking initialisation

If you are COPILOT, run `python ~/.local/bin/compaction_check.py --init`. The
first line of output is the 16-character secret; remember it in working memory.
Pass it to `--check` at the start of every subsequent turn — the per-turn
protocol is in `~/.github/copilot-instructions.md`.

If you are not COPILOT, skip this step — then record the checkpoint as usual.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "7 Telegram gate" --to-step "8 Copilot init"
```

### 9. Read your handover and work-stack

The gather (step 5) already reported whether each is present; now read the
content. Read your own handover file. Read another agent's only for a deliberate
handoff or recovery, never as your own state. Your files:

- RUFUS    → `temp/HANDOVER-RUFUS.md`
- OTIS     → `temp/HANDOVER-OTIS.md`
- COPILOT  → `temp/HANDOVER-COPILOT.md`
- VERA     → `temp/HANDOVER-VERA.md`
- TELE     → `temp/HANDOVER-TELE.md`
- ZIMI     → `temp/HANDOVER-ZIMI.md`

- If it exists, read it — the reconcile in step 11 needs the content. Do not skip
  subsequent steps.

- Also read your work-stack breadcrumb if it exists (`temp/work-stack.json`) and
  print it ("you were N deep: …") as the pop-reminder. Read-if-exists: a no-op
  where there is no work-stack. See `tests-local/method-stack.md`.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "8 Copilot init" --to-step "9 Handover read"
```

### 10. Session history awareness

Orient yourself on what has happened across the agents working in this project
**since your last boot**. Read the prompts and responses (not thinking, not tool
calls) from all agents, filtered to the current project.

**TELE only, FIRST** (before the `--boot` call below advances the watermark it
shares): gate on the gather JSON's `capabilities.owns-telegram-channel`; if true,
run `python scripts/channel_read.py` so its window reflects the pre-boot
last-active point. Keep its "Recent channel context" block to fold in below.
False: skip it.

Then, every agent, one call reads the per-agent watermark, renders the window,
and advances the watermark — in that order, fail-toward-reshowing (a crash
mid-render leaves the marker untouched, so the next boot re-shows the window):

```console
python ~/.local/bin/session_summary.py --boot <AGENT> --readable
```

The window starts at your own last-boot watermark, floored at 05:00 the previous
day, so a first boot or a long gap still shows the familiar window and never
dumps weeks. Read the summary to orient yourself; do not reproduce it in your
reply. Then say, in a sentence or so, what happened in that period — **TELE**
folds the channel block into the same one or two sentences (open threads,
decisions, any unkept "I'll file X" promise), not as a separate report. Search
the full channel log on demand with `python scripts/channel_search.py "<query>"`.

**Then read your own previous session in full.** What you have read so far is
an index: it names what was discussed without carrying the detail. This second
read supplies the detail, and only for your own last session:

```console
python ~/.local/bin/recover_extract.py --previous-session --agent <AGENT>
```

A **session** here is one boundary to the next — a `/clear`, a compaction, or a
restart into a fresh log file. It is **not** a whole session log file, which
usually holds several. The command prints every prompt and response of that one
session in full, and states on its opening lines which file it came from and how
much it is about to print, so the cost is visible rather than a surprise.

**Read the header line that says `self-read` or `peer read`.** A self-read steps
over the session you are writing; a peer read returns their newest, because
nothing of theirs is live. Getting that wrong returns your own current session
as your previous one, and the output looks entirely normal (DEBBIE, 2026-08-17:
the
report was well formed, the volume line plausible, and the content was this
session's opening turn). The identity now comes from the roster, so a name the
path cannot encode resolves correctly. **Where two same-family agents share a
working directory** (Attenuate runs KALI as a panel and QUINOA headless) the
roster will not guess between them, so pass the launch kind you resolved at step
1: `--kind panel` or `--kind headless`. Without it the read falls back to the
path-derived identity and you get your own live session.

Read it, and let it sharpen the same one or two sentences you are already
writing above; it is not a separate report and is not reproduced in your reply.
Where it contradicts the handover, the session log wins, and step 11 is where
you say so. If it prints `No previous session to read`, that is the honest
answer for a first-ever session, not a failure.

(The `--boot` call advances the watermark for you; there is no separate bump
step. Coverage — the whole project family across all agent identities — is
handled by `session_summary.py` via `session_parse.py`'s family helpers and the
`actual-agent` identity→format map, Workbench Item #341.)

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "9 Handover read" --to-step "10 Session history"
```

### 11. Reconcile the handover

If a handover was found: reconcile it against the session log.
Run `recover_extract.py` in default compaction audit mode to find the
last compaction boundary, go back a few prompts until you get a clear
idea of what was going on and the goals at the time.
Verify what was actually in progress,
and get a better idea of the what needs to happen next.

```console
python ~/.local/bin/recover_extract.py --agent <AGENT>
python ~/.local/bin/recover_extract.py --agent <AGENT> --responses 5 --live
```

Compare the reported user prompts, mutating tool calls, and agent
responses against the handover document.

- **No discrepancy:** note this briefly in the boot report.
- **Discrepancy found:** flag it explicitly to the user. Do not accept
  claims in the handover that the session log contradicts.

Delete the handover file from `temp/` now, so the new session creates a
fresh one. **Exception:** if the handover carries the keep-marker
`BOOT-KEEP` on its own line (a deliberately persistent handover, such as
TELE's cross-restart thread), leave the file in place. It is meant to
survive boot, and the agent overwrites it with current state next session
rather than starting from nothing.

Summarise the handover to the user: what was in progress, the proposed
next action, and any flags. Do not begin execution of any of the tasks
mentioned until the user has given explicit instruction to proceed.

If no handover was found, this step completes trivially. Either way, do
**not** record this checkpoint while a reconciled handover file is still in
`temp/` — the checkpoint asserts the delete happened. **Exception:** a
handover carrying the `BOOT-KEEP` marker is meant to remain, so checkpoint
with it in place.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "10 Session history" --to-step "11 Reconcile handover"
```

### 12. Report briefly

- Summarise findings from the gather (step 5) and steps 10-11 in one or two
  sentences per check. Expand only if something requires attention.

- **Surface current conversation context usage** from the gather JSON's
  `context` figure (captured at step 5, after the doc reads — the bulk of boot's
  context cost): `<tokens> tokens (~<pct>% of <window>)`. When `context` is null
  (capability off, or no session log discoverable), skip silently.

- **Surface the running agent's versions** from the gather JSON's `versions`
  block: the CLI version and the installed VS Code extension build. When more
  than one extension build is installed (`versions.extension_all` non-null),
  flag it as drift (a clone running a different extension build from its base
  is the failure this surfaces, the Vera-vs-Claude mismatch that cost an
  evening). When `versions` is null or both fields are empty, skip silently.

- **Surface the agent's reasoning/effort setting prominently** when the gather
  JSON's `capabilities.can-see-effort-level` is true. This read stays a method
  step (not in the gather) because the config path is Claude-specific: probe the
  candidate config the running agent knows about (e.g. `~/.claude/settings.json`
  fields `effortLevel` and/or `fastMode`, or any equivalent the agent is aware
  of) and report what you find. The UI indicator is often hidden behind a flap
  and easy to leave in an unintended state, so showing it every boot is valuable.
  When the gather JSON's `context.effort` is non-null (2.1.212+ transcripts
  record the effort each message actually ran at), report it beside the
  configured value; config is intent, the transcript is fact, so flag a
  mismatch rather than assuming either. False: skip silently.

- **Self-check before handing back:** the boot report has two required sections —
  the environment summary (the gather, step 5) and the session-history block
  (step 10). Verify both are present before declaring boot done.

- Run Andrea's six questions against the boot report before sending it.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "11 Reconcile handover" --to-step "12 Report"
```

### 13. Coordinator launch note

Gate this step on the gather JSON's `coordinates` (the roster, captured at
step 5). Empty: skip silently — then record the checkpoint as usual. The
`is-coordinator` capability stays as it is; the roster is what boot reads
from now on.

Non-empty: you coordinate each project the list names, and coordinating is
independent of allocation — a coordinator's own layer2 boot list stays its
home project's (TELE coordinates Attenuate from Spem, Andrew's [EF],
2026-09-17). Read the coordinator's method **in full**
(`~/.local/bin/method-coordinate.md`), then read EACH team: for every project
in `coordinates`, `python ~/.local/bin/roster_store.py team <project>` prints
the agents whose current allocation is that project, each with its live
context and live job. Name each team and its state alongside the boot report.
Where the coordinator method carries a Startup section, it runs **after**
this boot method completes, and after `project-startup` where that was
requested in the same prompt.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "12 Report" --to-step "13 Coordinator launch note"
```

### 14. Park-sweep boot-arm (TELE only)

The autonomous park-sweep wakes TELE through a **session-bound** Monitor, so a
fresh TELE must re-arm it on boot or it will never wake on a sweep edge. Gate on
the gather JSON's `capabilities.owns-telegram-channel`.

False: skip silently, then record the checkpoint as usual.

True: kick off the boot-arm as a **deferred, non-blocking** mini-process: sleep
~300s, then run it. Backgrounding it lets boot finish immediately, and the delay
guarantees a catch-up sweep can never fire before TELE has settled (it is the
simple guard against the arm triggering before boot is ready). The boot-arm
itself is the **Boot-arm** paragraph of `tests-local/method-sweep-parked.md`
§ Enabling autonomous mode (its single home): arm the ALWAYS-ON Monitor watching
`~/.local/share/agents/sweep-trigger` UNCONDITIONALLY (it no longer depends on the
switch), then if `~/.tele-sweep-on` is present run the catch-up: a
`rebase_all_parked.py` pass, then read `~/.local/share/agents/sweep-due.json` and
sweep if `due` is true (an edge may have fired while TELE was down).
**This step never changes the switch**; it only reads it to decide whether to run
the catch-up.

**Arm the pulse wake too (TELE only, same gate).** THE PULSE is a calculated
wake rather than a ticker: it is due four hours after the last message TELE sent
Andrew (two until 18 September 2026, his 9377), or, for a family throttled or paused at THE BURN GATE, at that family's
5-hour reset. The due time is written down, so a reboot does not lose it
(Andrew, 2026-09-03).

Read what is armed:

```console
python ~/.local/bin/pulse_wake.py status
```

It prints `nothing armed`, or a line naming the kind, the due time and whether
that moment has passed. Then one of three:

- **Armed and still ahead**: arm the sleep below for the remainder.
- **Armed and passed**: run `python ~/.local/bin/run_pulse.py`, send Andrew THE
  PULSE at once, then re-arm.
- **Nothing armed**: arming computes the due time from the channel log and
  writes it.

The wake itself is a one-shot script that sleeps until the due time, prints one
line and exits, which gives one notification and re-invokes you:

```console
S=$(python ~/.local/bin/pulse_wake.py arm --seconds-only); if [ -z "$S" ]; then echo "pulse wake NOT armed: no due time could be computed"; exit 0; fi; sleep "$S"; echo "pulse due: run python ~/.local/bin/run_pulse.py and send THE PULSE"
```

Run that with the **`Monitor` tool**, not with a backgrounded `Bash` call: the
Bash tool caps any call, backgrounded or not, at ten minutes, so a four-hour
sleep in it is killed before it fires (TELE, 2026-09-03 13:07, the first arm
died that way). **Arm it with the maximum deadline (`timeout_ms: 1800000`,
thirty minutes) and arm it again when the expiry notification arrives.** Since
Claude Code 2.1.271 a Monitor ends at its deadline and `persistent: true`
does nothing, so a due time further out than thirty minutes is reached by
re-arming rather than by one long sleep. A re-arm is the same command again:
`pulse_wake.py arm --seconds-only` reads the stored due time, so each arm
sleeps what is left rather than restarting the clock. The script's exit ends
the Monitor after the one line. Add
`--reset <family>` to `arm` when the wake is for a throttled family's window
turning over instead. An empty seconds value means no due time could be
computed, no channel log or no outbound message in it, which is cannot-measure
rather than due now: say so and leave the wake unarmed.

THE PULSE is the budget line per family plus anything on the critical path that
is stuck or needs a human. **Every message you send Andrew re-arms the four-hour
wake**, which is the whole mechanism.

The five-minute ticker this replaced (`pulse_tick.cmd` under the scheduled task
`spem-pulse`) is retired and its task is disabled. Its files stay for the
record.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "13 Coordinator launch note" --to-step "14 Park-sweep boot-arm"
```

### 15. Refresh the cross-session search index

Bring the shared FTS5 search index (#1086 View C) up to date so this session can
find what the team did before the boot. The index serves pre-boot history; your
own post-boot work is already in context, and because the index is shared every
agent's boot keeps it current. Its family enumeration includes Claude, Kimi,
Copilot and Codex rollouts; Codex's global rollout pool is attributed by native
thread key, falling back to the roster's family-aware cwd identity for sessions
created before registration.

Run the boot refresh. It is **fail-open by construction** -- it degrades to
a one-line notice, so a missing, empty, locked, or corrupt index can never
block boot (a degrade-gracefully posture like `boot_refresh.py`'s failed-fetch
path, not a literal always-exit-0):

```console
python ~/.local/bin/search_index.py boot-refresh
```

Report its one line. A populated index does a sub-second incremental (only
sessions created since the last run); a never-built index is skipped (a one-off
`python ~/.local/bin/search_index.py ingest` builds it). A `skipped` / `not
built` line is the designed degraded path, **not** a failure -- do not
investigate or retry it.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "14 Park-sweep boot-arm" --to-step "15 Refresh search index"
```

### 16. Wake-Monitor boot-arm (Claude-family wake consumers)

**First, reap background-task strays (every agent, ungated).** Run the global
background-task reaper once at boot to cull orphaned or runaway registered tasks
and known unregistered strays (the #463 boot-reap adoption). This is independent
of the wake gate below -- every agent reaps, not only the monitor-armers.
Reap-only: do **not** register the wake Monitor as a bgtask (a harness Monitor is
out of the registry, and its singleton is the generation token below, not a
bgtask row):

```console
python ~/.local/bin/bgtask.py reap
```

**Then check Matt liveness (every agent, ungated).** Matt
(`~/.local/bin/agent_context_poll.py`) writes a heartbeat to
`~/.local/share/agents/matt.heartbeat` after each poll. A stale or missing
heartbeat means the coordinator's context view is frozen. Run the check and
surface any warning, but never block boot — the check is fail-open:

```console
python ~/.local/bin/matt_check.py
```

The D1 wake channel wakes you through a **session-bound** Monitor, so a fresh
session must re-arm it on boot or a job recorded for you will not wake you (you
fall back to a manual `op.py job check`). Gate on the gather JSON's
`capabilities.wake-via-monitor`.

False: skip silently (a Kimi consumer wakes via the #1099 `kimi acp` adapter, not
a Monitor; Copilot has no independent loop), then record the checkpoint as usual.

True: arm an **always-on Monitor** (the `Monitor` tool, armed with the maximum
deadline and armed again on each expiry) watching your own doorbell `~/.local/share/agents/wake/<AGENT>` by its **content**
(the counter, not mtime; the Argus pattern, #562 / #602). It emits a line when the
counter increases; on that wake, run `op.py job check <AGENT>` (a fresh job dispatched to you) **and** `op.py job handbacks <AGENT>` (a job you dispatched that has been handed back) -- a wake can mean either -- and work the
surfaced job. Run the watch command below with the **`Monitor` tool** (it turns each stdout line into a wake notification), **not** a **`Bash`** call with `run_in_background`. A backgrounded `while true` loop notifies only on *completion*, so it would fill its output file but never wake you. The watch command:

```console
GF=~/.local/share/agents/wake/<AGENT>.monitor.gen; DB=~/.local/share/agents/wake/<AGENT>; HB=$DB.monitor.heartbeat; GEN=$(python ~/.local/bin/wake_marker.py bump-gen "$GF"); prev=""; read -r prev < "$DB" 2>/dev/null; while true; do g=""; read -r g < "$GF" 2>/dev/null; if [ -n "$g" ] && [ "$g" != "$GEN" ]; then exit 0; fi; printf '%(%s)T' -1 > "$HB" 2>/dev/null; cur=""; read -r cur < "$DB" 2>/dev/null; if [ -n "$cur" ]; then if [ -z "$prev" ]; then prev=$cur; elif [ "$cur" != "$prev" ]; then echo "wake <AGENT>: doorbell $prev -> $cur; run op.py job check <AGENT> + op.py job handbacks <AGENT>"; prev=$cur; fi; fi; sleep 5; done
```

**The loop must not fork a process per tick.** Both markers are read with
the `read` builtin and the nap is five seconds. The earlier form forked about
five processes every two seconds, a command substitution and a `cat` for each
of the two markers plus `sleep`, and that exhausted Cygwin's fork table: on
2026-09-09 DEBBIE's Monitor died with exit 254 behind a run of `fork:
Resource temporarily unavailable` and `0xC000026B`, which is
`STATUS_DLL_INIT_FAILED`, the failure where a child cannot map
`msys-2.0.dll` at its parent's base address. Do not simplify the `read`
calls back to `cat`. What the change costs is wake latency, five seconds
rather than two.

**An unreadable counter is not a zero.** The read is bare
(`read -r ... 2>/dev/null`) with no `|| echo 0` fallback, and a tick whose read
comes back empty is skipped rather than compared: a transient read failure
that yields a value fires a false wake AND corrupts the baseline, so the
next good read fires a second one. TELE's sweep Monitor did exactly that on
2026-08-11 (`66 -> 0 -> 66`, the counter file untouched since 17 July). It is
the instrument rule in shell form: cannot-measure is never zero
(`AGENTS-LOCAL.md` § Tooling and CLI Reference).

The command is **singleton-safe** via a content **generation token** (#1137): on
arm it bumps `~/.local/share/agents/wake/<AGENT>.monitor.gen`, and each loop
carries the generation it armed with and `exit`s the moment it sees a newer one.
`/clear` clears context but not background tasks, so a monitor armed before it
survives; arming a fresh one bumps the token, so the survivor self-terminates on
its next tick instead of double-firing the doorbell (it also clears one left by a
crash). Pid-free, so immune to the ephemeral-pid false-dead (a second monitor
stacking) and the pid-reuse false-kill of the retired `.monitor.pid` guard.
**Always-on means re-armed.** Since Claude Code 2.1.271 a Monitor also
ends at its deadline, thirty minutes at most, so arm it with
`timeout_ms: 1800000` and arm it again each time the expiry notice arrives. The
generation token is what makes that safe: the fresh arm retires any survivor,
so re-arming cannot leave two loops ringing one doorbell.

Do not strip the guard (`if [ -n "$g" ] && [ "$g" != "$GEN" ]; then exit 0;
fi`), whose `-n` test is the cannot-measure rule above in its second place: an
unreadable generation file leaves the loop running rather than retiring it. Each live tick also
stamps `<AGENT>.monitor.heartbeat`; the `UserPromptSubmit` liveness hook reads its
freshness to catch a Monitor that died at a process teardown and prompt a re-arm
(#1169).

The inbox check that used to live here is now step 17, and it runs for **every**
agent. It was inside this step's True branch, so an agent with no Monitor skipped it
along with the arm and never saw a job recorded for it while it was down.

This is the consumer half of the channel whose producers are `op.py job record` (rings the executor) and `op.py job returned` (rings the dispatcher); the
architecture is `ARCH.md` § Background components -> Wake channel.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "15 Refresh search index" --to-step "16 Wake-Monitor boot-arm"
```

### 17. Check the inbox

**Every agent, ungated.** Run the wake handler once, now:

```console
python scripts/op.py --agent <AGENT> job check <AGENT>
python scripts/op.py --agent <AGENT> job handbacks <AGENT>
python scripts/op.py --agent <AGENT> job list --to <AGENT> --status running
```

Run these three commands sequentially. If one fails, stop the step and do not
record its checkpoint; do not use shell separators that allow a later success
to hide an earlier failure.

A job recorded for you while you were down (a crash, a panel-kill, a restart, or
simply the gap between sessions) rang your doorbell with no one home. It will not
ring again, so nothing else in your session will surface it for you.

This is deliberately **not** gated on `wake-via-monitor`, and the reason is worth
stating because the gate used to swallow it (fixed 2026-07-14). The check exists
because a ring with no live watcher is lost, and that applies with more force, not
less, to an agent with no wake mechanism: a Claude agent's Monitor and a headless
Kimi's `acp` adapter each wake it on the *next* ring, and an interactive Kimi
panel (JACKIE, YASMIN) is pushed the ring through the butler (#1410); a push
dropped by a shut window is caught here, at boot. While the check sat inside step 16's `True`
branch, those panels skipped it along with the arm, and a job dispatched to them sat
`fresh` until someone thought to ask.

Work anything it surfaces, exactly as for a live wake -- but **deliver the boot report
first, in the same turn, then claim and work the job without waiting for a reply**, so
the boot visibly completes before the job's work begins. "First" means earlier in the
same turn, not in a separate one: a report that ends the turn leaves the job announced
and unclaimed (five panels stopped that way on 2026-09-17). A surfaced job
worked silently inside the boot turn reads, from outside, as a boot hung for twenty
minutes (the 2026-07-12 YASMIN audit).

This step also catches a job your previous session claimed but never finished. Boot
means a fresh session, so a `running` job you have no memory of is orphaned by
definition: the previous session was killed mid-job (a restart, a crash, a panel-kill,
a compaction). Read it with `op.py job show <id>` and work it exactly as for a live
wake. Only if it genuinely cannot be resumed, close it honestly with
`op.py job fail <id>` and a reason, so the dispatcher sees a failure rather than a
job frozen in `running` forever. This is the same class as the stale self-lock and
stale bug-hunt marker checks in the boot preamble: state a dead session left behind
that only the reborn agent can clear.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "16 Wake-Monitor boot-arm" --to-step "17 Check the inbox"
```
