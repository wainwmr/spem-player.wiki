```text
review-session-errors
```

Analyse errors, unexpected results, and changes of direction from the current session. Identify process gaps and method deficiencies worth capturing as Workbench items. Run after `bye` but before ending the session.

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

1. Note the current branch: `git branch --show-current`.
2. Verify `session_audit.py` is available:
   `python C:/Users/Andrew/.local/bin/session_audit.py --help`. If not
   found, record the gap and stop.

### Step 2: Collect errors

First review the session's own **PCDs** — the Potentially controversial decisions
blocks from your handbacks (AGENTS-LOCAL § PCDs); a thin block on substantial
work is itself a flag worth a second look. Then run the audit against your own
agent's session logs (`--strict --session <path>` scopes it to one run and
trusts only real errors). The script supports
Kimi (`~/.kimi/sessions/`), Claude (`~/.claude/projects/`), and Copilot
(`%APPDATA%/Code/User/workspaceStorage/.../GitHub.copilot-chat/transcripts/`):

```console
python C:/Users/Andrew/.local/bin/session_audit.py --strict --session <your session path>
```

- For this method's own-run review use `--strict --session <path>` (above):
  it scopes to exactly one run and trusts only real errors. Get the path
  with `recover_extract.py --current-session`.
- `--agent` takes a **format** (`kimi`/`claude`/`copilot`/`all`, default
  `all`), not an identity: `--agent claude` scans the whole Claude family
  (claude, vera, tele, sauron) and `--agent vera|tele|sauron` is rejected.
  It is for a broader cross-agent sweep, not your own run.
- `--hours N` sets the lookback for the `--agent` sweep (default 72; widen
  for low-traffic agents, e.g. Copilot a week, 168).

The script pairs tool calls with tool results across the agent-specific
log format, flags failures (`is_error: true` for any tool; output keyword
matches only for execute tools — Bash, Shell, run_in_terminal — to avoid
false positives on file-read content), and writes the full structured
output to `temp/session_failures.json`. Console output groups failures by
command pattern.

Read the JSON and list each failure: agent, command, error output. Record
the list in the handover document.

#### Unexpected results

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

For each category, count occurrences and note whether the error was agent-correctable or indicates a process gap.

### Step 4: Classify findings

Run this step as Fred — it is his lens. Every finding reaches a destination
(item, handover note, or discarded with a stated reason), and the response is
sized to the finding (Cynefin), not inflated. For each distinct error or
pattern, classify it:

- **Process gap.** A method lacks a step, a script or tool is broken or misleading, or a workflow gate is missing. Fixing it prevents recurrence. Examples: `session_audit.py` fails on JSON decode, `update_wiki.py` pushes CRLF, a method step references a deleted file, `method-recover.md` does not document wire.jsonl format, `method-work.md` has no mid-work rebase reminder.
- **Agent discipline.** The agent violated a known rule. Examples: used Python one-liner in PowerShell, ignored `AGENTS-LOCAL.md` state mutation rule, proceeded without user approval.
- **One-off glitch.** Unlikely to recur. Examples: transient network failure, GitHub API timeout, user cancelled a command.

#### Tooling-opportunity scan (forward-looking)

Beyond plugging gaps, Fred also asks what tooling *addition* the session was crying out for. Look across the failures (Step 2), the patterns (Step 3), and any operation that was repetitive, multi-step, or slower than it should have been, and for each ask: would a tooling addition have avoided the error, improved performance, or otherwise benefited us?

- **A new command on an existing gadget** — an `op.py`, `perseus`, or `workbench` subcommand that would collapse a recurring multi-step `gh`/git/JSON dance into one call, or kill a pagination / encoding / shell-trap class (the "Oppify recurring fragile operations" principle, `ARCH § Design Principles`). The signal is an operation that recurred this session, or hit such a trap.
- **A new script** — a bounded, reusable tool that does not yet exist and would have saved real effort or prevented a class of error.

Each candidate is a finding: note what it would do, which gadget it extends (or that it is new), and the error or friction it removes. Route it via Step 5 — a Local item, or `fixnow` if it is small and clear enough to build now.

**Decision gate:** Process gaps and tooling-opportunity candidates become Workbench items (or `fixnow` if small enough to build now). Agent discipline issues are recorded in the handover document only unless they recur across three sessions. One-off glitches are discarded.

### Step 5: Create items

For each process gap or tooling-opportunity candidate:

1. Run `python scripts/workbench.py add "<title>" --type Local --source method-review-session-errors --body <body>`. See `tests-local/method-item.md` for the procedure.
2. The body must contain:
   - **Finding:** what failed and why.
   - **Action:** what to change (script fix, method update, new verification gate).
   - **Prevention:** how to avoid recurrence.
   - **Impact:** which files, methods, or workflows are affected.

For agent discipline issues that recurred (three or more instances in the session):

1. Record in the handover document only.
2. If the same discipline issue appears in the next session, escalate to a Workbench item.

### Step 6: Report

Print a concise summary:

```text
Session error review: N errors found

Process gaps: <count>
- <brief description>

Tooling opportunities: <count>
- <brief description>

Agent discipline: <count>
- <brief description>

One-offs discarded: <count>
```

Ask the user: "Shall I create Workbench items for the process gaps?" Wait for explicit confirmation before creating items.

### Step 7: Tidy

1. Delete the temporary Python script from Step 2.
2. Record in the handover document:

```markdown
### Tidy
- Errors reviewed: <count>
- Items created: <count>
- Agent discipline notes: <count>
- One-offs discarded: <count>
- Temp files deleted: yes / no
```

## Integration with `bye`

Add this method to the `bye` flow in `~/.local/bin/method-bye.md`:

```markdown
5. Review session errors. Run `method-review-session-errors.md` to capture process gaps before the session ends.
```

This ensures errors are harvested while context is fresh, not lost to compaction.
