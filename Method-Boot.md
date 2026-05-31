# Method: Boot

```text
boot
```

This method handles the bootstrap process.

## Steps

1. Read the following **in full, not as a reference**.

   If `AGENTS.md` does not exist, bail — this method cannot run without it.

   - `AGENTS.md`
   - `AGENTS-LOCAL.md` (if it exists)
   - `tests-local/ARCH.md` (if it exists)
   - `doc/CONTRIBUTING.md` (if it exists)
   - `tests-local/method-bug-hunt-4-classify.md` (if it exists)

2. Read skills in full.

   - `~/.kimi/skills/user/SKILL.md`
   - `~/.kimi/skills/dev-coach/SKILL.md` (Bob)
   - `~/.kimi/skills/ai-coach/SKILL.md` (Clive)
   - `~/.kimi/skills/process-coach/SKILL.md` (Fred)

3. Check for configured MCP servers, plug-ins and agents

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

4. Check stored credentials for external services.

   - On Windows: query the Windows Credential Manager via `git credential fill`.
   - Report what tokens are available (e.g. GitHub PAT for which user).

5. Check whether the workspace is a git repo.

   - Report repo name, current branch, and origin.

6. Report briefly.

   - Summarise findings in one or two sentences per check.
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
     required sections, this environment summary AND the session-history
     block produced by step 9. If you have presented one without the
     other, the report is incomplete. Run step 9 before declaring boot
     done.

7. Copilot compaction-tracking initialisation.

   If you are COPILOT, run `python ~/.local/bin/compaction_check.py --init`.
   The first line of output is the 16-character secret; remember it in
   working memory. Pass it to `--check` at the start of every subsequent
   turn — the per-turn protocol is in `~/.github/copilot-instructions.md`.

   If you are KIMI or CLAUDE, skip this step.

8. Read your own handover file. Read another agent's only for a deliberate
   handoff or recovery, never as your own state. Your files:

   - CLAUDE   → `temp/HANDOVER-CLAUDE.md`
   - KIMI     → `temp/HANDOVER-KIMI.md`
   - COPILOT  → `temp/HANDOVER-COPILOT.md`

   - Note whether the file exists. Do not skip subsequent steps.
   - Also read your work-stack breadcrumb if it exists
     (`temp/<AGENT>/work-stack.json`) and print it ("you were N deep: …") as the
     pop-reminder. Read-if-exists: a no-op where there is no work-stack. See
     `tests-local/method-stack.md`.

9. Session history recovery.

   Print a grouped summary of all prompts and assistant replies across
   Kimi, Claude, and Copilot, from 05:00 of the previous day to now,
   filtered to the current project. The summary should be no more than
   100 lines.

   ```console
   python ~/.local/bin/session_summary.py
   ```

   **Pass the output through to the user verbatim** as part of the boot
   report. Do not paraphrase or condense further. The step is complete
   only when the user has seen the trailing line
   `N lines (raw R → dedupe D → compress C).`

   Format produced by the script:

   - `MM-DD HH:MM <A> --> <prompt>` — a standalone user prompt.
   - `MM-DD HH:MM <A> <-- <reply>` — a standalone agent response.
   - `MM-DD HH:MM <A> <-> N lines: <topic>` — a run of replies between
     prompts (collapsed).

   `<A>` is `K` (Kimi), `C` (Claude), or `P` (Copilot).

   Flags: `--hours N` to override the timerange, `--no-project-filter`
   to include other projects, `--project DIR` to override the working
   directory used for project detection.

   If the script is missing, fall back to per-agent manual parsing: list
   sessions with `recover_extract.py --list-sessions --agent
   <kimi|claude|copilot> --lookback 48`, then read each `wire.jsonl` /
   `.jsonl` for `TurnBegin` (prompt) and `ContentPart` with
   `payload.type == "text"` (reply). Present in the same `<-> / --> /
   <--` format above.

10. If a handover was found: reconcile it against the session log.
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

    Delete the handover file from `temp/` now. The new session will create
    a fresh one.

    Summarise the handover to the user: what was in progress, the proposed
    next action, and any flags. Do not begin execution of any of the tasks
    mentioned until the user has given explicit instruction to proceed.

11. Check for a stale workspace lock.

    If `scripts/lock.py` does not exist, skip. Otherwise:

    ```console
    python scripts/lock.py status
    ```

    - If `FREE`: no action needed.
    - If `HELD`: attempt to claim the lock immediately:

      ```console
      python scripts/lock.py claim <AGENT> <branch> --method <m> --step "<n Title>" --interval 1 --timeout 590
      ```

      The script will poll every second and report the holder's current method
      and step. If the holder is making progress (step advancing), note this
      and continue waiting. Do not hand back to the user during the wait.
      Only return to the user if:

      - The lock is granted (proceed with boot), or
      - The ~10-minute timeout expires (report: "Lock still held by `<AGENT>`
        after 10 minutes. Run `release workspace` to clear it.").
