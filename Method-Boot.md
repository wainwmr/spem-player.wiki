# Method: Boot

```text
boot
```

This method handles the bootstrap process.

## Identity

Before anything else, confirm **which agent you are** from your working
directory — every `<AGENT>` reference below (lock claims, boot markers,
capability probes, handover files, step logs) is wrong if this is wrong. In this
project each agent runs from its own `spem-<agent>` worktree, so your `<AGENT>`
is **the worktree's agent, not the CLI brand you happen to be**: a Kimi CLI
running in `spem-zimi` is **ZIMI**, not KIMI (`spem-vera` → VERA, `spem-claude`
→ CLAUDE, and so on). Check `pwd`; outside a `spem-*` worktree, use your usual
agent name.

**Stale-lock check.** Now that you know `<AGENT>`, confirm you are not still holding the workspace lock from a previous life. Run `python ~/.local/bin/lock.py status`. If the holder is **you**, you almost certainly carried the lock across a compaction or crash: release it now with `python ~/.local/bin/lock.py release` (this frees any peer you are blocking) and note in the boot report that you found and cleared a stale self-lock. Do **not** run `recover` yet, a just-starting agent does not have the context to audit safely. Finish boot first, then run `recover` to see what the interrupted work left behind. If the holder is another agent, or the lock is free, do nothing.

**Stale hunt-marker check (Spem only).** Same class: a bug hunt is not a process that survives a boot, so a `status: "running: <AGENT>"` you left in `tests-local/bughunt-list.json` is stale by definition (#535, the sibling of #343). In a Spem worktree, clear any self-owned one now with `python scripts/op.py --agent <AGENT> bughunt clear-stale`. It touches only your own marker (never a peer's active hunt), is fail-open, and no-ops when there is nothing to clear or the list is absent, so it never blocks boot.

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
detached at `origin/main`. If a feature branch is checked out, the tree is
dirty, or HEAD is ahead, **do NOT repoint** — that worktree is mid-work and
`resume`/`work` owns its HEAD.

The helper enforces the predicate (and degrades gracefully if the fetch
fails, so being offline never blocks boot):

```console
python ~/.local/bin/boot_refresh.py
```

Report its one line: `repointed` means you booted onto detached `origin/main`;
`mid-work` means HEAD was left as-is for `resume`. Continue boot regardless of
the outcome — a refresh problem never aborts boot.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --step "1 Refresh tree"
```

### 2. Read the core documents

Read the following **in full, not as a reference**. Partial reads miss constraints that later steps assume; verify by confirming the lines-read count matches the file's total line count before advancing.

If `./AGENTS.md` does not exist, bail — this method cannot run without it.

- `./AGENTS.md`
- `~/.kimi/skills/user/SKILL.md`
- `~/.kimi/skills/ai-coach/SKILL.md` (Clive)

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "1 Refresh tree" --to-step "2 Core docs"
```

### 3. Read the project documents

If the current working directory contains `spem`, read the following
Spem-specific documents **in full**. Partial reads miss constraints that later steps assume; verify by confirming the lines-read count matches the file's total line count before advancing.

- If a file is longer than your default read size, continue reading until the line count matches; do not rely on a single read call.
- `~/Spem/AGENTS-LOCAL.md`
- `tests-local/ARCH.md`
- `doc/CONTRIBUTING.md`
- `tests-local/what-is-a-bug.md`
- `~/.kimi/skills/dev-coach/SKILL.md` (Bob)
- `~/.kimi/skills/process-coach/SKILL.md` (Fred)
- `~/.kimi/skills/arch-coach/SKILL.md` (Archie)
- `~/.kimi/skills/agents-coach/SKILL.md` (Aggie)

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "2 Core docs" --to-step "3 Project docs"
```

### 4. Check MCP servers, plug-ins and agents

- Report which are installed and available.
- Give a one-line summary of what each does.
- **TELE only:** re-apply the Telegram channel's disconnect logging.
  Only TELE enables the telegram plugin, so only TELE's launch updates
  and wipes the patch; the other agents share the cache but never
  disturb it, so running this on their boots is a no-op. Gate the
  probe via the capability matrix:

  ```console
  python ~/.local/bin/capability.py <AGENT> owns-telegram-channel
  ```

  Exit 0: run `python ~/.local/bin/reinject_telegram_diaglog.py --quiet`.
  Exit non-zero (or no matrix): skip silently.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "3 Project docs" --to-step "4 MCP check"
```

### 5. Load the Telegram comms skill (TELE only)

The Telegram-hosting agent has operating rules — channel etiquette, the
typing cue, the context-usage marker, reticence with Mark in the group —
that the other agents must not carry. Gate on the same capability as the
reinject above:

```console
python ~/.local/bin/capability.py <AGENT> owns-telegram-channel
```

Exit 0: read `.claude/skills/telegram-comms/SKILL.md` **in full** (as with
the skills in step 3) and follow it for the session. Exit non-zero (or no
matrix): skip silently — then record the checkpoint as usual.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "4 MCP check" --to-step "5 Telegram gate"
```

### 6. Check stored credentials

Check stored credentials for external services.

- On Windows: query the Windows Credential Manager via `git credential fill`.
- Report what tokens are available (e.g. GitHub PAT for which user).

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "5 Telegram gate" --to-step "6 Credentials"
```

### 7. Check git state

Check whether the workspace is a git repo.

- Report repo name and origin.
- Report the HEAD state explicitly: `detached@<sha> (origin/main)` when at
  rest, or the feature-branch name when mid-work. Keep **detached** visible —
  it reads as "a snapshot of `origin/main`, verify me", which is the point of
  the resting state.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "6 Credentials" --to-step "7 Git state"
```

### 8. Copilot compaction-tracking initialisation

If you are COPILOT, run `python ~/.local/bin/compaction_check.py --init`.
The first line of output is the 16-character secret; remember it in
working memory. Pass it to `--check` at the start of every subsequent
turn — the per-turn protocol is in `~/.github/copilot-instructions.md`.

If you are not COPILOT, skip this step — then record the checkpoint as usual.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "7 Git state" --to-step "8 Copilot init"
```

### 9. Read your handover and work-stack

Read your own handover file. Read another agent's only for a deliberate
handoff or recovery, never as your own state. Your files:

- CLAUDE   → `temp/HANDOVER-CLAUDE.md`
- KIMI     → `temp/HANDOVER-KIMI.md`
- COPILOT  → `temp/HANDOVER-COPILOT.md`
- VERA     → `temp/HANDOVER-VERA.md`
- TELE     → `temp/HANDOVER-TELE.md`
- ZIMI     → `temp/HANDOVER-ZIMI.md`

- Note whether the file exists. Do not skip subsequent steps.
- Also read your work-stack breadcrumb if it exists
  (`temp/work-stack.json`) and print it ("you were N deep: …") as the
  pop-reminder. Read-if-exists: a no-op where there is no work-stack. See
  `tests-local/method-stack.md`.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "8 Copilot init" --to-step "9 Handover read"
```

### 10. Session history awareness

Orient yourself on what has happened across the agents working in this
project **since your last boot**. Read the prompts and responses (not
thinking, not tool calls) from all agents, filtered to the current project.

The window starts at your own last-boot watermark, floored at 05:00 the
previous day — so a first boot or a long gap still shows the familiar
window and never dumps weeks. `boot_marker.py` holds the per-agent
watermark; `session_summary.py` does the read:

```console
# Bash
marker=$(python ~/.local/bin/boot_marker.py read <AGENT>)
python ~/.local/bin/session_summary.py --start "$marker"

# PowerShell
$marker = python $env:USERPROFILE/.local/bin/boot_marker.py read <AGENT>
python $env:USERPROFILE/.local/bin/session_summary.py --start $marker
```

Read the summary to orient yourself; do not reproduce it in your reply.
Then say, in a sentence or so, what happened in that period. What is
worth mentioning, and how you put it, is your call.

**TELE only: also absorb the channel (Item #1002).** The session summary
covers what *agents* did, not what was said on the Telegram *channel*. Gate
on the same capability as steps 4-5:

```console
python ~/.local/bin/capability.py <AGENT> owns-telegram-channel
```

Exit 0: run `python scripts/channel_read.py` **before the bump below**, so
its window reflects the pre-boot last-active point. Read its "Recent channel
context" block and **fold it into the same one or two sentences** as the
session summary (open threads, decisions, any unkept "I'll file X" promise),
rather than reporting channel and session activity separately. Exit non-zero
(or no matrix): skip silently. Search the full log on demand with
`python scripts/channel_search.py "<query>"`.

Only **after** you have produced the summary, advance your watermark so the
next boot starts from here. Advance-last is deliberate: if boot fails before
this point the watermark is untouched and the window simply re-shows.

```console
python ~/.local/bin/boot_marker.py bump <AGENT>
```

(The watermark above fixes the *window*; *coverage* — gathering the whole
project family across all agent identities — is now handled by
`session_summary.py` via `session_parse.py`'s family helpers and the
`actual-agent` identity→format map (Workbench Item #341).)

Do **not** record this checkpoint until the bump has run — the checkpoint
asserts the watermark advanced.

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
python ~/.local/bin/recover_extract.py
python ~/.local/bin/recover_extract.py --responses 5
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

- Summarise findings from steps 4–7 and 10–11 in one or two sentences per
  check.

- Expand only if something requires attention.
- **Surface the agent's reasoning/effort setting prominently** if
  this agent can read its own effort setting. Gate the probe via
  the capability matrix (`~/.local/share/agents/capabilities.json`,
  accessed through `~/.local/bin/capability.py`):

  ```console
  python ~/.local/bin/capability.py <AGENT> can-see-effort-level
  ```

  Exit 0: probe the candidate config locations the running agent
  knows about (e.g. `~/.claude/settings.json` with field
  `effortLevel` and/or `fastMode`, or any equivalent the agent is
  aware of). Report what you find. The UI indicator is often hidden
  behind a flap and easy to leave in an unintended state, so
  showing it on every boot is valuable.

  Exit non-zero: skip silently. Exit 2 indicates the matrix file
  is missing — also skip silently in that case (bootstrap path on
  a fresh setup that has not yet populated the matrix).

- **Surface current conversation context usage** if this agent can
  read its own context usage. Gate the probe the same way:

  ```console
  python ~/.local/bin/capability.py <AGENT> can-see-context-usage
  ```

  Exit 0: invoke `python ~/.local/bin/context.py --agent <AGENT>` and
  surface its output. The agent runs in a finite token window and has
  no intrinsic introspection of where it is in that window, so this is
  useful at boot to know how much room is left before handover or
  compaction.

  Exit non-zero (or no matrix): skip silently.

- **Self-check before handing back:** the boot report has two
  required sections — the environment summary (steps 4–7) and the
  session-history block (step 10). Verify both are present before
  declaring boot done.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "11 Reconcile handover" --to-step "12 Report"
```

### 13. Coordinator launch note

Gate this step on the coordinator capability. Use the pinned key `is-coordinator`:

```console
python ~/.local/bin/capability.py <AGENT> is-coordinator
```

Exit non-zero (or no matrix): skip silently — then record the checkpoint as usual.

Exit 0: you are the coordinator. Remember: the session-opening sequence concludes
with `tests-local/method-coordinate.md` § **Startup**, run **after** this boot
method completes. If `project-startup` was requested in the same prompt, run
project-startup first, then run § Startup. Set this intent now; do not run §
Startup until boot has finished.

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "12 Report" --to-step "13 Coordinator launch note"
```

### 14. Park-sweep boot-arm (TELE only)

The autonomous park-sweep wakes TELE through a **session-bound** Monitor, so a
fresh TELE must re-arm it on boot or it will never wake on a sweep edge. Gate on
the telegram-channel capability, the same as steps 4-5:

```console
python ~/.local/bin/capability.py <AGENT> owns-telegram-channel
```

Exit non-zero (or no matrix): skip silently, then record the checkpoint as
usual.

Exit 0: kick off the boot-arm as a **deferred, non-blocking** mini-process: sleep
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

```console
python ~/.local/bin/lock.py update <AGENT> --method boot --from-step "13 Coordinator launch note" --to-step "14 Park-sweep boot-arm"
```
