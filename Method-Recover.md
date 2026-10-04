```text
recover
```

Navigate session logs to locate past events, reconstruct what was said or decided, and (when invoked after an unnoticed compaction) audit for post-compaction mistakes.

## When to Use

Two distinct modes:

**Session log search** — when the user asks you to find content from a prior
session ("find what we said yesterday about X", "when did we decide Y"), use
`method-recover-search.md` instead. It runs keyword searches inside a subagent
so iteration cost stays out of the parent context window.

**Compaction audit** — use after an unexpected context compaction, once you have
reloaded the user skill and completed the standard startup sequence. All steps
apply. The goal is to find errors made in the first post-compaction turn, caused
by lost knowledge.

## Timeline (compaction audit mode)

1. **Pre-compact:** Normal work occurs. Context fills up.
2. **Compact:** Agent compresses context. Knowledge is lost.
3. **Post-compact:** One turn of work happens before the user notices. This is where mistakes occur.
4. **Reload:** User asks you to load user skill and run startup.
5. **Recover:** You now run this method.

The goal is to find errors in step 3 that were caused by lost knowledge from step 2.

## Steps

1. Locate the current session file.

   All agents can read all session logs — cross-agent monitoring is normal and
   expected. Prefer `recover_extract.py --list-sessions --agent <roster identity>`
   over a hard-coded directory. Current Kimi Code sessions live under the
   registered Kimi Code home; Codex rollouts live under `.codex/sessions`.
   Legacy Kimi CLI logs remain readable. The paths below explain older formats.

   - **Kimi:** most recent `wire.jsonl` under `~/.kimi/sessions/` by modification
     time. Run `python C:/Users/Andrew/.local/bin/recover_extract.py --list-sessions --agent kimi`
     to get a sorted list with full paths, start/end times, and durations. This
     list is sufficient — do not also use `ls` or `find` to enumerate sessions.

   - **Claude Code:** most recent `.jsonl` in `~/.claude/projects/<slug>/` where
     `<slug>` is derived from the working directory by replacing non-alphanumeric
     characters with dashes (e.g. `C:\Users\Andrew\Spem` → `C--Users-Andrew-Spem`).
     Run `python C:/Users/Andrew/.local/bin/recover_extract.py --list-sessions --agent claude`
     to get a sorted list of recent session files with full paths, start/end
     times, and durations. This list is sufficient — do not also use `ls` or
     `find` to enumerate sessions.

   - **Copilot:** `recover_extract.py` reads the rich `chatSessions` snapshot-replay
     log under `%APPDATA%\Code\User\workspaceStorage\<workspace-hash>\chatSessions\`
     (directly under the hash; the sibling `GitHub.copilot-chat\` dir holds only
     the thin transcripts and tool-output sidecars).
     For the `spem-copilot` worktree the current hash is
     `82d121a7285a832a3e25fa22306ef28b`; older sessions from the pre-restructure
     `Spem.code-workspace` live under hash `df4023500fa3f75a28701365415513ec`.
     The thin `transcripts\` event stream and `debug-logs\` are not the source
     `recover_extract.py` uses.
     Run `python C:/Users/Andrew/.local/bin/recover_extract.py --list-sessions --agent copilot`
     to get a sorted list with full paths, start/end times, and durations. This
     list is sufficient — do not also use `ls` or `find` to enumerate sessions.

   - **Vera / Tele / Sauron:** Claude-format sessions under their own worktree
     slugs; pass `--agent vera`, `--agent tele`, or `--agent sauron` and the
     `actual-agent` map resolves the format.

   Use `C:/Users/Andrew/.local/bin/session_parse.py` for all parsing. Do not hand-roll logic.
   Do not use `tail`, `cat`, or `grep` directly on `wire.jsonl` or `.jsonl` session files —
   the raw output is unreadable JSON blobs. The extractor is the only correct tool.

   **Reading agent thinking.** Use `recover_extract.py --thinking N
   --agent <identity>`. Kimi logs carry full think text; a Claude session
   carries summaries only if it requested them at start
   (`showThinkingSummaries` / `--thinking-display summarized`), else
   present-but-empty blocks, which the tool names explicitly. For ad-hoc
   raw parsing of Kimi `wire.jsonl`, the field is `payload.think`, NOT
   `payload.text` (which holds what the agent says out loud): a grep for
   `payload.text` on think entries returns empty strings and yields the
   false conclusion that the agent runs silent. Each `think` entry carries
   the full accumulated text to that point, cumulative rather than a delta,
   and one entry is one visual bubble between tool calls.

2. Detect the context-loss event.

   - Run `python C:/Users/Andrew/.local/bin/recover_extract.py --session <path> --agent <identity>` against
     the most recent session. The output reports the last compaction boundary if one exists.
     If no boundary appears, repeat against the next session in the list from step 1.

   - **Kimi only:** if `context.jsonl` exists in the session directory, read it
     and search for `_system_prompt` or `_checkpoint` entries as a fallback.

   - Record the timestamp of the most recent compaction marker.
     For Kimi the marker type is `CompactionEnd` (prefer over `CompactionBegin`
     if both are present). For Claude the marker type is `compact_boundary`.
     For Copilot the reliable marker lives in the rich `chatSessions` log: a request
     whose response-result metadata carries `command == "compact"` (alongside
     `agentId: "github.copilot.editsAgent"`). The thin-transcript `turnId`-reset
     heuristic is unreliable and must not be used. The log freezes during compaction
     (no events written) and resumes in the same file afterwards — no new file is created.

   - For Kimi Code, use the driver's `context.apply_compaction` or
     `context.clear` boundary. For Codex, use the top-level `compacted`
     boundary; its trigger may be resolved from native telemetry or remain
     unknown. The extractor is authoritative for both.

   - If no compaction marker is found in the current session, repeat the search
     in the next most recent session file. Compaction may have terminated the
     previous session.

   - **If still no marker is found, keep searching backwards through older
     sessions.** The user invokes `recover` only when there is something to
     recover. Continue until you find either a compaction marker or significant
     work (mutating tool calls, detailed research, architecture discussions,
     ticket work).

   - Once you have found the compaction or significant work, read backwards
     through the session transcript to build context. Stop at whichever of
     these comes first:

     1. **A handover write** — a tool call that writes to your agent's handover
        file (`temp/HANDOVER-<AGENT>.md`). If found,
        read the content that was written; it is a pre-compaction state
        snapshot and you need not look further back.

     2. **The beginning of the session file** — no more history to read.
     3. **One hour before the compaction timestamp** — or one hour before the
        earliest activity found if no compaction marker was located.

     Do not read further back than these bounds.

   - If you exhaust all sessions without finding any compaction marker or
     significant work, report what you searched and stop.

3. Reconstruct the interrupted operation.

   Run `C:/Users/Andrew/.local/bin/recover_extract.py` (compaction audit mode) against the
   session file located in step 1. The script does a single streaming pass and
   produces a compact report (typically 1–2 KB) covering:

   - The last compaction boundary (timestamp and line number).
   - User prompts in the hour before compaction.
   - Mutating tool calls (Bash, Edit, Write, Agent) before and after compaction.
   - Any handover file write detected before compaction.

   ```console
   python C:/Users/Andrew/.local/bin/recover_extract.py --session <path> --agent <identity> --hours 1
   ```

   Increase `--hours` if the last prompt before compaction is ambiguous
   ("continue", "next", "do it") and more context is needed.

   Read the script output. From it, state clearly: what task was in progress,
   what the user's intent was, and what state the task had reached when
   compaction struck. Record this reconstruction for use in step 5.

   **Python scripts only.** Do not use `python -c` one-liners in PowerShell
   for session parsing. This is a hard rule, not a preference.

4. Scan post-compaction activity.

   The `recover_extract.py` output from step 3 already includes post-compaction
   mutating tool calls and prompts. Use that output as the primary source.

   If the session containing the compaction was followed by additional sessions,
   run `recover_extract.py` against each subsequent session file with `--hours`
   set to cover the full post-compaction window.

   Cross-reference against the reconstruction from step 3. Flag any
   post-compaction activity that touches files, commands, or topics related
   to the interrupted task for priority review in step 5.

5. Audit for errors.

   Check the post-compaction activity from step 4 against the interrupted task
   from step 3. Look for:

   - **Abandoned task:** Was the interrupted task resumed, or was it abandoned
     without acknowledgement? If abandoned and not explicitly cancelled by the
     user, flag it.

   - **Misinterpretations:** Did you misunderstand a user request because you
     had lost prior context about their intent?

   - **Skipped instructions:** Did you violate user skill rules?
   - **Method violations:** Did you skip steps in the task you were doing when
     compacted? If it was a T18-gated method (boot, metawork, branch-tidy, ...),
     answer objectively, not from memory: run
     `python ~/.local/bin/session_audit.py --check-checkpoints <method> --session <path>`.
     It lists any of the method's `### N. Title` steps whose checkpoint never
     fired in the session. Advisory and read-only: treat a missing checkpoint as
     a flag to verify, not proof the step's work was skipped.

   - **Corrupted files:** Did you write or edit a file with non-ASCII content
     without verifying bytes? Did you use `Out-File` or `>` and produce
     UTF-16-LE BOM?

   - **Stale plans:** Did you act on an outdated plan because you had lost the
     context that it had been superseded?

   - **False assumptions:** Did you assume a file existed, a branch was current,
     or a ticket was in a particular status without checking?

   - **Git mistakes:** Did you commit, merge, rebase, or push without following
     the git strategy in `AGENTS-LOCAL.md`?

   - **Lost branch context:** Did `method-work.md` or `method-redo-pr.md` record
     a starting branch in the agent handover file that you failed to return to
     after compaction?

6. Fix or capture.

   For each finding from step 5:

   - **If the finding corrupted a repo file, produced a bad edit, or made an
     incorrect git mutation:** Revert or fix the mistake immediately.

   Then consult Fred on whether the finding indicates a repeatable process gap
   or a one-off glitch (Bob defers to Fred on recurrence; bring Bob in when the
   fix is an engineering or testing call).

   Fred gives recommendations on:

   - Whether the error was caused by context loss (no item needed) or a
     process gap (item needed).

   - Whether any finding warrants retooling a script, method, or skill.

   **Decision gate:** For each finding that warrants retooling, call
   `fixnow` (`tests-local/method-fixnow.md`) with the target file,
   summary, and recover audit pointer. `fixnow` routes the finding to
   apply-now, file, or nothing-matched. Record the
   outcome line in the handover.

   - **One-off glitches or context-loss errors:** Record a brief note in the
     agent handover file only; no persistent item.

   - **Repeatable process gaps:** `fixnow` handles filing. Do not file
     directly from recover.

7. Report completion.

   Print a brief confirmation of what the recover method has done: which
   sessions were scanned, whether a compaction was found, how many issues were
   found, which were fixed immediately, and which were captured as items.

8. Decide on the abandoned task.

   If step 5 identified an abandoned task that was not explicitly cancelled by
   the user, offer two options:

   - **Retry:** Resume the interrupted task from the state recorded in step 3.
     Explain what remains to be done and which files would be touched. If the
     worktree was another session's, `method-resume.md` step 1 lists the state
     `git status` does not cover (`dist/`, `node_modules/`, running processes).

   - **Back out:** Revert any partial changes made to repo files before
     compaction struck. Explain which changes would be reverted and what the
     repo state would be afterwards.

   Ask the user which option they prefer. The method ends here.

## Output Format

Report findings like this:

```text
Recover found N issues:

- <description>
  Evidence: <tool call or message>
```

## Limitations

- You cannot recover knowledge that was in the compacted context. You can only
  detect and fix mistakes caused by its absence and identify steps needed to
  refresh needed knowledge.
- If the user had given critical instructions in the compacted portion and you
  have no record of them, you must ask.
- Session files are read-only. Do not modify them.
