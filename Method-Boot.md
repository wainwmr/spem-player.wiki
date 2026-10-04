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

For a Kimi Code panel, use `identify kimi-code "$(pwd -W)" --kind panel`
so the lookup selects the panel when a headless sibling shares the cwd.

(`pwd -W`, never bare `pwd`: Git Bash's plain form prints `/c/...`, which
matches nothing in the roster, and a false miss reads as unregistered.) If
the lookup prints a name, that is your `<AGENT>`. If it answers
`ambiguous: ...` (exit 2), two or more same-family agents share your cwd
(Attenuate runs KALI and QUINOA this way): re-run with `--kind` and your
launch kind — `panel` for an interactive panel session, `headless` for an
unattended worker, `terminal` for a terminal session, or `short-lived` for a
one-job run such as codex's. A short-lived run is told its address in its
boot prompt; a session in a VS Code panel is `panel` whatever its family, so a
Codex panel such as IRIS never picks `short-lived` (IRIS booted as the
short-lived address `codex` on 4 October 2026 by that mistake). Never accept the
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

**Stale-lock check.** Now that you know `<AGENT>`, confirm you are not still holding the workspace lock from a previous life. Run `python ~/.local/bin/lock.py status`. For an ordinary agent, if the holder is **you**, you almost certainly carried the lock across a compaction or crash: release it now with `python ~/.local/bin/lock.py release` and note the stale self-lock in the boot report. For a short-lived address shared by concurrent runs, a matching agent name does not establish this run's ownership: compare the displayed run with `SPEM_SHORT_RUN_NAME`, and release only your own lock or one whose run record proves its PID is dead; `lock.py release` enforces this check. Do **not** run `recover` yet, a just-starting agent does not have the context to audit safely. Finish boot first, then run `recover` to see what the interrupted work left behind. If the holder is another agent, or the lock is free, do nothing.

**Stale hunt-marker check (Spem only).** Same class: a bug hunt is not a process that survives a boot, so a `status: "running: <AGENT>"` you left in `tests-local/bughunt-list.json` is stale by definition (#535, the sibling of #343). In a Spem worktree, clear any self-owned one now with `python scripts/op.py --agent <AGENT> bughunt clear-stale`. It touches only your own marker (never a peer's active hunt), is fail-open, and no-ops when there is nothing to clear or the list is absent, so it never blocks boot.

**Stale scrutinise-marker check (Spem only).** In a Spem worktree, run
`python scripts/op.py --agent <AGENT> scrutinise clear-stale` after identity
resolution. It clears only this agent's marker, no-ops on a missing list,
and leaves a peer's active pass alone.

**Shell-snapshot PATH heal (fail-open).** Run the heal before anything that needs PATH:

```console
case $PATH in /*) ;; *) PY=/c/Users/Andrew/AppData/Local/Python/bin/python.exe; if [ -x "$PY" ]; then "$PY" ~/.local/bin/heal_shell_snapshot.py; fi;; esac
```

A Claude session's shell snapshot occasionally captures a Windows-format PATH, after which every external command in the session fails with exit 127; the script rewrites the snapshot's PATH line to the correct POSIX value (keeping a `.bak`), so the next command works. It no-ops silently on a healthy PATH, the case for any agent whose shell was not started from a broken snapshot (Kimi agents have no snapshots at all), so every agent runs it ungated. Detection lives in the shell, not the script: the `case` sees the shell's POSIX view of `$PATH`, which a native interpreter never does (MSYS hands it the Windows rendering even of a healthy PATH), so the gate runs the script only when the value really is Windows-format. The interpreter is called by absolute path because PATH may be the thing that is broken, and the `if` keeps a missing interpreter from breaking boot.

### Short-lived runs take the streamlined path

A short-lived run is started for one job and ends with it. A named agent boots in full once and then carries many jobs, so the full boot pays for itself; a short-lived run would pay it on every job (about six minutes and 12 per cent of a Codex window, HUGO's job 140). So a short-lived run takes only these parts of this method, in order (Andrew's [RS], 4 October 2026):

1. **Identity**, using the address its run prompt gives (`--kind short-lived`), then the stale-lock check and the PATH heal above.
2. **Step 2's user skill and Andrea**, read in full unless already in your system prompt.
3. **The brief's `Read first:` list**, every file in full: the project documents, the method and the parts of the code the job depends on.
4. **Step 17, for its one job**: read it with `job show`, claim it, and work the brief.

It skips steps 1 and 3 to 16: the tree refresh, the project documents not on the list, the precis, the gather, the session history, the handover, the coordinator, the search index and the wakes. Record a checkpoint only for the parts you run, under your run name. A streamlined run has not read the project, so it does not assume it knows it: before writing anything new, look for an existing tool or subsystem that already does it (the scripts catalogue and ARCH.md for fleet tools), and where the brief leaves a design question open, ask in the handback rather than choose.

A brief can ask for the full boot with a line `Boot: full` at the start of a line; the run then takes every step, as a named agent does. A session in a VS Code panel is never a short-lived run, whatever its family.

## Steps

This method is **T18-gated**: at the **end of every step**, record the
transition. Boot holds no lock, so every checkpoint is the lockless form —
`--method boot` is required. Short-lived checkpoints use `SPEM_SHORT_RUN_NAME`
for their step-log file; the shared address remains the jobs identity. Substitute
only `<AGENT>`:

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
- An empty list means your current project carries no boot documents only when the gather's `roster_error` is null. If `roster_error` is set, report its reason: the list could not be trusted. Record the checkpoint and continue boot. A listed file that is missing is a roster defect, not a boot failure: name it in the boot report and continue. Spem's project precis is deliberately held until product work resumes: its absent file is reported as "no project precis (held)", not as a roster defect.

Read `~/.local/share/agents/precis/fleet.md` in full on every boot, whatever the current project. The project's precis is listed in `layer2_boot` for Attenuate, Refit and mstp. Each file begins with its state, coordinator, last reconciled time and source cursor. Read the gather's `precis_read` block and report each file's age; flag an age over three days, and any missing or unreadable file or roster. A closed project's precis is a read-only historical record. Verify full line counts as for the other boot documents.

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

### 4. Eric boot nuggets (retired)

Retired on 2 October 2026 by Andrew's [PU]: the fleet does not use Eric. What every
agent must know lives in the user skill, Andrea, Clive and each project's boot
documents (step 3), which boot already loads by the agent's project. Eric's six live
rules at retirement were four Spem-only symptoms, one already in the user skill and
one moved into it, and one boot rule already in Attenuate's CLAUDE.md; its hooks ran
Python before and after every tool call fleet-wide to deliver them. Eric's code and
store stay on disk for Spem to take up if Spem work resumes.

Do not run the load. Record the checkpoint so the step numbers stay as they are:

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
  steps 9 and 11). Report either block's `error` if present; a failed read
  is not an absent file or a zero-depth stack.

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
JSON; do not re-probe `capability.py` per step.** If `capabilities.source-error` is set, report that the matrix could not
be read. Otherwise, if `missing-row` is true, report that registration
is incomplete. Also report `missing-keys` or `invalid-keys`; their false
gates are not measured lack of capability. The project block
(`project`, `home_project`, `allocated_to`, `layer2_boot`,
`is_project_coordinator`, `coordinates`, `fleet_coordinator`) drives steps 3 and 13. The `precis_read` block gives project and fleet file paths, status and age. Report `roster_error` when set, a missing listed precis, and any age over three days; `held` for Spem is deliberate.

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
handoff or recovery, never as your own state. Read
`temp/HANDOVER-<AGENT>.md` in this session's cwd when the gather reports it
present. `<AGENT>` is the roster identity resolved above; another agent or
run's handover is not yours. The reconcile in step 11 needs its content.
Do not skip subsequent steps.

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
run `python ~/.local/bin/channel_read.py` so its window reflects the pre-boot
last-active point. Keep its "Recent channel context" block to fold in below.
False: skip it.

Then, every agent, one call reads the per-agent watermark and renders the
window. It advances the watermark only when every configured session source
was readable and each in-window log has resolved project attribution. A missing
source or unresolved attribution is named; any visible lines are a partial
window, and the watermark stays put so the next boot re-shows it. A complete
read with no entries is the only case reported as no activity:

```console
python ~/.local/bin/session_summary.py --boot <AGENT> --readable
```

The window starts at your own last-boot watermark, floored at 05:00 the previous
day, so a first boot or a long gap still shows the familiar window and never
dumps weeks. Read the summary to orient yourself; do not reproduce it in your
reply. Then say, in a sentence or so, what happened in that period — **TELE**
folds the channel block into the same one or two sentences (open threads,
decisions, any unkept "I'll file X" promise), not as a separate report. Search
the full channel log on demand with `python ~/.local/bin/channel_search.py "<query>"`.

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
1: pass `--kind panel`, `--kind headless`, `--kind terminal`, or
`--kind short-lived` as resolved there. A short-lived codex run sharing a cwd
passes `--kind short-lived`. Without a kind, the read can fall back to the
path-derived identity and return your live session.

Read it, and let it sharpen the same one or two sentences you are already
writing above; it is not a separate report and is not reproduced in your reply.
Where it contradicts the handover, the session log wins, and step 11 is where
you say so. If it prints `No previous session to read`, that is the honest
answer for a first-ever session, not a failure.

(The `--boot` call advances the watermark after a complete read; there is no
separate bump step. `session_summary.py` attempts the project family across
registered identities through `session_parse.py` and its
`actual-agent` identity→format map (Workbench Item #341). A source it could
not read is named, and ownership or project attribution that cannot be
established is labelled unresolved rather than guessed.)

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "9 Handover read" --to-step "10 Session history"
```

### 11. Reconcile the handover

If a handover was found: reconcile it against the session log.

**First, test whether the previous session compacted** (Andrew's [PR], 2 October
2026). Memory cannot answer this, because a compaction is what wipes it, and the
audit's default target is the newest log, which at boot is this session. The
header of step 10's `--previous-session` read names the previous session's log
file; point the audit at that file:

```console
python ~/.local/bin/recover_extract.py --agent <AGENT> --session "<previous session's log file>"
```

If it prints `No compaction markers found`, or its last compaction falls before
the previous session began (a log file can hold several sessions), record "no
compaction" in the boot report and skip the audit below. Otherwise run the audit
on that file: find the last compaction boundary, go back a few prompts until you
have a clear idea of what was going on and the goals at the time, and verify what
was actually in progress and what needs to happen next.

```console
python ~/.local/bin/recover_extract.py --agent <AGENT> --session "<previous session's log file>" --responses 5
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

Gate this step on the gather JSON's `coordinates` and `fleet_coordinator` (the roster, captured at step 5). If both are empty or name another agent, skip and record the checkpoint. The `is-coordinator` capability stays as it is; the roster is what boot reads.

For each project in `coordinates`, read its precis and `python ~/.local/bin/roster_store.py team <project>`. A coordinator's own layer2 list still follows allocation. TELE also coordinates the fleet precis, recorded as `fleet_coordinator` in the roster. Spem has no project precis while held; report that state and defer its creation until Spem work resumes.

Reconcile each precis from its `Through:` cursor, with no one-day floor: search Andrew's channel messages from the recorded time using `python ~/.local/bin/channel_search.py "" --sender Andrew --since <ISO-time>`; inspect job records and handbacks with IDs beyond the recorded job ID, reading `job show <id>` for relevant work; and read the coordinator's intervening sessions through the search index. Check current project documents (for Attenuate, the RUN PLAN) and the jobs table before updating Open threads. Add only consequential new or superseded rulings with dates and source anchors, at most one Timeline line per day, and mark closed threads with their date and source rather than deleting dated history. Write every precis line as concisely as it can be written, and delete nothing that still holds; a precis is not pruned to a size (Andrew's [PS], 2 October 2026: pruning would lose rulings over time). Instead, the coordinator's boot report states the total size of the precis it read, in words and as a share of its context, so growth is watched. Update `Last reconciled:` and `Through:` only in the same successful write as the content. Use `op.py apply-shared` with the exact old text as the anchor: on a changed baseline, re-read and reconcile, then retry. A repeat at the same cursor adds nothing. Closed project files remain read-only.

Read the coordinator's method **in full** (`~/.local/bin/method-coordinate.md`). Name each team and its state alongside the boot report. Where the coordinator method carries a Startup section, it runs **after** this boot method completes, and after `project-startup` where that was requested in the same prompt.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "12 Report" --to-step "13 Coordinator launch note"
```

### 14. Park-sweep boot-arm (TELE only)

The autonomous park-sweep wakes TELE through a **session-bound** Monitor, so
while the switch `~/.tele-sweep-on` is present a fresh TELE must re-arm it on
boot, or it will never wake on a sweep edge. Gate on
the gather JSON's `capabilities.owns-telegram-channel`.

False: skip silently, then record the checkpoint as usual.

True: kick off the boot-arm as a **deferred, non-blocking** mini-process: sleep
~300s, then run it. Backgrounding it lets boot finish immediately, and the delay
guarantees a catch-up sweep can never fire before TELE has settled (it is the
simple guard against the arm triggering before boot is ready). The boot-arm
itself is the **Boot-arm** paragraph of `tests-local/method-sweep-parked.md`
§ Enabling autonomous mode (its single home). In short, it first checks
`~/.tele-sweep-on`:

- **Absent**: skip the park-sweep arm (no Monitor, no passes). Still arm the
  pulse wake below. With the switch off, Argus never writes the trigger file,
  so the Monitor could not fire.
- **Present**: arm the Monitor watching `~/.local/share/agents/sweep-trigger`;
  run the review-PR rebase (`rebase_review_prs.py --execute`) and the unblock
  scan (`publish_hold_actions.py unblock-scan`); then run the catch-up: a
  `rebase_all_parked.py` pass, then read `~/.local/share/agents/sweep-due.json`
  and sweep if `due` is true (an edge may have fired while TELE was down).

**This step never changes the switch**; it only reads it. The pulse wake below
does not read the switch; its "same gate" is `owns-telegram-channel`.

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
S=$(python ~/.local/bin/pulse_wake.py arm --reuse-stored --seconds-only); if [ -z "$S" ]; then echo "pulse wake NOT armed: no due time could be computed"; exit 0; fi; sleep "$S"; echo "pulse due: run python ~/.local/bin/run_pulse.py and send THE PULSE"
```

Run that with the **`Monitor` tool**, not with a backgrounded `Bash` call: the
Bash tool caps any call, backgrounded or not, at ten minutes, so a four-hour
sleep in it is killed before it fires (TELE, 2026-09-03 13:07, the first arm
died that way). **Arm it with the maximum deadline (`timeout_ms: 1800000`,
thirty minutes) and arm it again when the expiry notification arrives.** Since
Claude Code 2.1.271 a Monitor ends at its deadline and `persistent: true`
does nothing, so a due time further out than thirty minutes is reached by
re-arming rather than by one long sleep. A re-arm is the same command again:
`pulse_wake.py arm --reuse-stored --seconds-only` reads the stored due time, so each arm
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

Report its one line. A populated index checks discovered sessions, skips
unchanged file signatures, and re-ingests new or changed logs; cost depends on
which logs changed. A never-built index is skipped (a one-off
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
`capabilities.wake-via-monitor`. Claude panels no longer arm it (their
`wake-via-monitor` reads false): a job recorded for one is pushed a typed wake
over its debugging port at record (Andrew's [OX], 3 October 2026). TELE and
any agent whose capability says so still arm.

False: skip silently (a headless Kimi Code worker wakes via ACP, a Kimi Code
panel through its CDP wake, and a short-lived Codex address through an external
doorbell watcher; none uses this Monitor), then record the checkpoint as usual.

True: arm an **always-on Monitor** (the `Monitor` tool, armed with the maximum
deadline and armed again on each expiry) watching your own doorbell `~/.local/share/agents/wake/<AGENT>` by its **content**
(the counter, not mtime; the Argus pattern, #562 / #602). It emits a line when the
counter increases; on that wake, run `op.py job check <AGENT>` (a fresh job dispatched to you) **and** `op.py job handbacks <AGENT>` (a job you dispatched that has been handed back) -- a wake can mean either -- and work the
surfaced job. Run the watch command below with the **`Monitor` tool** (it turns each stdout line into a wake notification), **not** a **`Bash`** call with `run_in_background`. A backgrounded `while true` loop notifies only on *completion*, so it would fill its output file but never wake you. The watch command:

```console
GF=~/.local/share/agents/wake/<AGENT>.monitor.gen; DB=~/.local/share/agents/wake/<AGENT>; HB=$DB.monitor.heartbeat; GEN=$(python ~/.local/bin/wake_marker.py bump-gen "$GF"); prev=""; read -r prev < "$DB" 2>/dev/null; case $prev in ""|*[!0-9]*) prev="" ;; esac; while true; do g=""; read -r g < "$GF" 2>/dev/null; if [ -n "$g" ] && [ "$g" != "$GEN" ]; then exit 0; fi; printf '%(%s)T' -1 > "$HB" 2>/dev/null; cur=""; read -r cur < "$DB" 2>/dev/null; case $cur in ""|*[!0-9]*) ;; *) if [ -z "$prev" ]; then prev=$cur; elif [ "$cur" != "$prev" ]; then echo "wake <AGENT>: doorbell $prev -> $cur; run op.py job check <AGENT> + op.py job handbacks <AGENT>"; prev=$cur; fi ;; esac; sleep 5; done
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
comes back empty or contains anything but decimal digits is skipped rather
than compared. A transient read failure or malformed value can fire a
false wake and corrupt the baseline; the next good read then fires again. TELE's sweep Monitor did exactly that on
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
python C:/Users/Andrew/Spem/scripts/op.py --agent <AGENT> job check <AGENT>
python C:/Users/Andrew/Spem/scripts/op.py --agent <AGENT> job handbacks <AGENT>
python C:/Users/Andrew/Spem/scripts/op.py --agent <AGENT> job list --to <AGENT> --status running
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
less, to an agent with no live wake mechanism: TELE's Monitor (the only one left)
and a headless Kimi Code worker's ACP adapter each wake on the *next* ring,
while a Claude panel has no watcher at all and is pushed its typed wake at
record ([OX], 3 October 2026). Current
Kimi Code panels such as JACKIE use `kimi-code-cdp`; a legacy Kimi panel can
use Butler, while a short-lived Codex address uses an external doorbell watcher.
A push lost while a panel was shut is caught here at boot. While the check sat inside step 16's `True`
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
