```text
recover
```

Recover from context compaction by auditing the current session for mistakes made post-compaction.

## When to Use

Type `recover` after an unexpected context compaction, once you have reloaded the user skill and completed the standard startup sequence (boot, board check, etc.).

## Timeline

A typical compaction recovery looks like this:

1. **Pre-compact:** Normal work occurs. Context fills up.
2. **Compact:** Kimi compresses context. Knowledge is lost.
3. **Post-compact:** One turn of work happens before the user notices. This is where mistakes occur.
4. **Reload:** User asks you to load user skill and run startup.
5. **Recover:** You now run this method.

The goal is to find errors in step 3 that were caused by lost knowledge from step 2.

## Steps

1. Locate the current session directory.

   - Find the most recent `wire.jsonl` under `~/.kimi/sessions/` by modification time.
   - The directory containing it is the current session.

2. Detect the compaction point.

   - Read `context.jsonl` from the session directory.
   - Look for a `_checkpoint` or `_system_prompt` message that indicates a fresh context load or compaction event.
   - Record the timestamp or line number of the compaction.

3. Scan post-compaction activity.

   - Read `wire.jsonl` from the same session.
   - Extract all tool calls (Shell, WriteFile, StrReplaceFile, Agent, etc.) that occurred after the compaction point.
   - Also extract any user messages after compaction.

4. Audit for errors.

   Using your full knowledge of skills, methods, and project state, check for problems such as:

   - **Misinterpretations:** Did you misunderstand a user request because you had lost prior context about their intent?
   - **Skipped instructions:** Did you violate user skill rules (e.g., used a Python one-liner in PowerShell, failed to run diagnostics after a file write)?
   - **Method violations:** Did you skip steps in the task you were doing when compacted?
   - **Corrupted files:** Did you write or edit a file with non-ASCII content without verifying bytes? Did you use `Out-File` or `>` and produce UTF-16-LE BOM?
   - **Stale plans:** Did you act on an outdated plan because you had lost the context that it had been superseded?
   - **False assumptions:** Did you assume a file existed, a branch was current, or a ticket was in a particular status without checking?
   - **Git mistakes:** Did you commit, merge, rebase, or push without following the git strategy in `AGENTS-LOCAL.md`?
   - **Lost branch context:** Did `method-work.md` or `method-redo-pr.md` record a starting branch in `temp/HANDOVER.md` that you failed to return to after compaction?

5. Report findings.

   - List each issue found with a one-line description and the evidence (tool call or user message).
   - Categorise by severity: `fix now`, `discuss`, or `note for next session`.

6. Fix what you can.

   - For `fix now` items: correct the mistake immediately (revert a bad edit, re-run a skipped check, update a stale reference).
   - For `discuss` items: present the issue to the user and ask how to proceed.

7. Write a recovery summary.

8. Capture learning.

   If the recovery revealed process gaps, tool misuse, or method failures, write a learning document to `scripts/learnings/YYYY-MM-DD-recover-<topic>.md`. Use the template in `tests-local/method-learning.md`. Set status to `unprocessed`. Append one line to `scripts/LEARNINGS.md`.

   Focus on local/process learnings (what went wrong in recovery, how to avoid it). Do not duplicate repo bug findings here.

## Output Format

Report findings like this:

```text
Recover found N issues:

[FIX NOW] <description>
  Evidence: <tool call or message>
  Action: <what you did to fix it>

[DISCUSS] <description>
  Evidence: <tool call or message>
  Question: <what you need from the user>
```

## Limitations

- You cannot recover knowledge that was in the compacted context. You can only detect and fix mistakes caused by its absence
and identify steps needed to refresh needed knowledge.
- If the user had given critical instructions in the compacted portion and you have no record of them, you must ask.
- `wire.jsonl` and `context.jsonl` are read-only. Do not modify them.
