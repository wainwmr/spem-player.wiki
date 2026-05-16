```text
review-session-errors
```

Analyse errors, unexpected results, and changes of direction from the current session. Identify tooling bugs, process gaps, and method deficiencies worth capturing as adjustments. Run after `bye` but before ending the session.

## When to Run

Run this method when:

- The `bye` command is issued and you want to capture lessons from the session before closing.
- You suspect a session contained recurring errors or tool misuse.
- You want to check whether a new method, script, or workflow behaved as intended.

Do not run after sessions with zero mutating tool calls (pure research or reading). If nothing was attempted, nothing can fail.

## Meta-instruction

Follow these instructions step by step. Do not proceed until the current step is fully completed.

Record progress in the handover document under `## Session Error Review`.

## Steps

### Step 1: Pre-flight

Check the session had activity worth reviewing:

1. Read `temp/PERMISSIONS.md`. Count how many mutating tool calls (WriteFile, StrReplaceFile, Shell, Agent) were recorded. If zero, record "No activity to review" in the handover document and stop.
2. Note the current branch: `git branch --show-current`.
3. Verify `session_audit.py` is available: `python ~/.local/bin/session_audit.py --help`. If not found, record the gap and proceed with manual scanning in Step 2.

### Step 2: Collect errors

Gather all failures from the session. The canonical source is the wire.jsonl files in `~/.kimi/sessions/`.

**Shell failures:**

```console
python ~/.local/bin/session_audit.py --hours 1
```

This scans `~/.kimi/sessions/` and outputs a JSON file with Shell failures. Read it and list each failure: command, error output, line number in wire.jsonl if available.

**Other tool failures:**

Write a temporary Python script to scan the current session's wire.jsonl in `~/.kimi/sessions/` for non-Shell tool failures:

```python
import json, os, glob

session_dir = os.path.expanduser("~/.kimi/sessions")
files = []
for root, dirs, filenames in os.walk(session_dir):
    for f in filenames:
        if f == "wire.jsonl":
            path = os.path.join(root, f)
            files.append((path, os.path.getmtime(path)))

files.sort(key=lambda x: x[1], reverse=True)
current = files[0][0]

errors = []
with open(current, "r", encoding="utf-8") as f:
    for line_num, line in enumerate(f):
        try:
            obj = json.loads(line)
            msg = obj.get("message", {})
            if msg.get("type") == "ToolResult":
                payload = msg.get("payload", {})
                if payload.get("return_value", {}).get("is_error", False):
                    tool_id = payload.get("tool_call_id", "?")
                    output = payload.get("return_value", {}).get("output", "")[:200]
                    errors.append((line_num, tool_id, output))
        except:
            continue

print(f"Found {len(errors)} tool failures in {current}")
for e in errors[:20]:
    print(f"  line {e[0]}: {e[1]}: {e[2]}")
```

Run this script. Record the failures in the handover document.

**Unexpected results:**

Scan the session for tool calls that succeeded but produced unexpected output. Indicators:

- A Shell command returned success but the output contained "warning", "deprecated", "not found", or "fallback".
- A WriteFile overwrote an existing file without the user explicitly requesting it.
- An Agent call produced no actionable output or returned early.

Read the handover document for any notes the agent made about surprises or deviations.

### Step 3: Analyse patterns

Group the collected errors into categories:

1. **Path issues.** Wrong file paths, missing files, tilde expansion failures, path separator mix-ups.
2. **Quote escaping.** PowerShell parsing Python, JSON, or regex strings incorrectly.
3. **API/schema drift.** GitHub CLI field names changed, GraphQL shape different from expectation, JSON keys missing.
4. **Permission/denial.** Write access denied, git push rejected, API rate limited.
5. **Tool misuse.** Wrong parameter name, wrong flag, wrong subcommand order.
6. **Environment.** Missing binary, wrong Python version, missing environment variable.
7. **Agent discipline.** Violated user skill rule, skipped method step, ignored instruction.

For each category, count occurrences and note whether the error was agent-correctable or indicates a tooling bug.

### Step 4: Classify findings

For each distinct error or pattern, classify it:

- **Tooling bug.** A script, method, or tool is broken or misleading. Fixing it prevents recurrence. Examples: `session_audit.py` fails on JSON decode, `update_wiki.py` pushes CRLF, a method step references a deleted file.
- **Process gap.** A method lacks a step, check, or verification gate. Examples: `method-recover.md` does not document wire.jsonl format, `method-work.md` has no mid-work rebase reminder.
- **Agent discipline.** The agent violated a known rule. Examples: used Python one-liner in PowerShell, ignored `AGENTS-LOCAL.md` state mutation rule, proceeded without user approval.
- **One-off glitch.** Unlikely to recur. Examples: transient network failure, GitHub API timeout, user cancelled a command.

**Decision gate:** Only tooling bugs and process gaps become adjustments. Agent discipline issues are recorded in the handover document only unless they recur across three sessions. One-off glitches are discarded.

### Step 5: Create adjustments

For each tooling bug or process gap:

1. Write an adjustment document to `scripts/adjustments/YYYY-MM-DD-<topic>.md`. Use the template in `tests-local/method-adjustment.md`. Set status to `unprocessed`. Append one line to `scripts/ADJUSTMENTS.md`.
2. The adjustment must contain:
   - **Finding:** what failed and why.
   - **Action:** what to change (script fix, method update, new verification gate).
   - **Prevention:** how to avoid recurrence.
   - **Impact:** which files, methods, or workflows are affected.

For agent discipline issues that recurred (three or more instances in the session):

1. Record in the handover document only.
2. If the same discipline issue appears in the next session, escalate to an adjustment.

### Step 6: Report

Print a concise summary:

```text
Session error review: N errors found

Tooling bugs: <count>
- <brief description>

Process gaps: <count>
- <brief description>

Agent discipline: <count>
- <brief description>

One-offs discarded: <count>
```

Ask the user: "Shall I create adjustment documents for the tooling bugs and process gaps?" Wait for explicit confirmation before writing adjustments.

### Step 7: Tidy

1. Delete the temporary Python script from Step 2.
2. Record in the handover document:

```markdown
### Tidy
- Errors reviewed: <count>
- Adjustments created: <count>
- Agent discipline notes: <count>
- One-offs discarded: <count>
- Temp files deleted: yes / no
```

## Integration with `bye`

Add this method to the `bye` flow in `~/.local/bin/method-bye.md`:

```markdown
5. Review session errors. Run `method-review-session-errors.md` to capture tooling bugs and process gaps before the session ends.
```

This ensures errors are harvested while context is fresh, not lost to compaction.
