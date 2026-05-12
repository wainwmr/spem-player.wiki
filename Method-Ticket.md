```text
ticket <title> [--type bug|feature|tech debt] [--area <area>] [--body <text>|--body-file <path>]
```

Create a new ticket on the Spem Player GitHub Project board.

## Meta-instruction

Follow these instructions step by step. Do not proceed to the next step until the current step is fully completed and its required output has been written to `temp/HANDOVER.md`.

At the end of each checkpoint step, append a structured summary to `temp/HANDOVER.md`. If context compaction occurs, read `temp/HANDOVER.md` to determine the current step before continuing.

## HANDOVER.md structure for ticket sessions

```markdown
## Ticket Session — YYYY-MM-DD

Get the current date from the system: `[System.DateTime]::Now.ToString("yyyy-MM-dd")`. Do not use cached or assumed times.

### Ticket
- Title: <proposed title>
- Bob consulted: yes / no
- Title changed: yes / no

### Creation
- Issue: #NNN
- URL: <url>
- Board item: yes / no
- Status: Todo

### Error
- <if any>

### Tidy
- Temp files deleted: yes / no
```

## Steps

### Step 0: Pre-flight

- Verify `gh` CLI is authenticated for `github.com`.
- Verify the working tree is clean (`git status --short`). If dirty, note it in `temp/HANDOVER.md` but do not block.
- Record the current branch in `temp/HANDOVER.md` under `## Starting Branch`.

### Step 1: Gather context

- Collect from the user: proposed title, symptom, affected files, desired outcome.
- If the user provides a body, accept it. If not, note that the body will be written during specification.
- Do **not** attempt to infer Type, Area, or Difficulty. Creation has insufficient context for reliable judgement.

### Step 2: Consult Bob (title quality)

The agent plays both roles.

Bob reviews the proposed title against the context gathered in Step 1 and recommends:

- **Clarity:** does the title describe the problem or the desired outcome?
- **Completeness:** does it mention affected files, components, or areas?
- **Distinctiveness:** is it easily confused with an existing open ticket?
- **Grammar:** does it read as a complete sentence or phrase, not a fragment?

Kimi translates Bob's recommendations into concrete actions mapped to subsequent steps:

- Title accepted as-is, or
- Title revised to `<new title>` with rationale recorded in `temp/HANDOVER.md` under `## Step 2 — Consult Bob`.

Kimi verifies that every topic Bob advised on has a corresponding concrete action. The user must never be asked to answer Bob's questions.

### Step 3: Finalise title and body

- Lock the title agreed with Bob.
- Prepare the body for submission.
  - For short ASCII bodies, pass directly to `--body`.
  - For bodies containing code snippets, non-ASCII characters, or markdown formatting, write to a temporary file and use `--body-file`. `Get-Content` without `-Encoding UTF8` reads files as cp1252 on Windows, corrupting UTF-8 characters such as en-dashes into mojibake.
- If no body is provided, `scripts/ticket.py` will insert `(No description provided)`. This is acceptable; the body will be expanded during specification.

Preferred pattern:

```console
python scripts/ticket.py "Title" --body-file temp/ticket-body.md
```

Deprecated pattern (short ASCII bodies only):

```console
python scripts/ticket.py "Title" --body "$(Get-Content temp/file.md -Encoding UTF8 -Raw)"
```

### Step 4: Duplicate scan (bugs only)

For **bug** tickets, scan open board items (status not Done, not Ready for Main), matching on file name, function name, and symptom keywords. Threshold is conservative; a shared file name alone is not enough.

- If an obvious duplicate is found, report it to the user and ask whether to add a comment to the existing ticket instead. Stop.
- If no duplicate is found, proceed.

For **feature** and **tech debt** tickets, skip this step.

Record the result in `temp/HANDOVER.md`.

### Step 5: Create the ticket

Run `scripts/ticket.py` with the agreed title and body.

- **Only** pass `--type` or `--area` if the user explicitly requested them at creation time. Do not infer them.
- Do not pass `--difficulty`. Difficulty is deferred to specification time.
- The script always sets **Status = Todo**.

Example (minimal):

```console
python scripts/ticket.py "Fix canvas click returning wrong bar on narrow viewports" --body-file temp/ticket-body.md
```

Example (user requested fields):

```console
python scripts/ticket.py "Fix canvas click returning wrong bar on narrow viewports" --type bug --area Canvas --body-file temp/ticket-body.md
```

### Step 6: Verification gate

Before proceeding, confirm:

- [ ] The issue URL resolves (`gh issue view <number>`).
- [ ] The board item exists (`gh project item-list 2 --owner wainwmr --format json` and grep for the issue number).
- [ ] Status is **Todo**.

If any check fails, diagnose and recover:

- Issue created but not on board: run `gh project item-add 2 --owner wainwmr --url <issue-url>` manually, then verify Status.
- Status not Todo: run `gh project item-edit` with the project ID, item ID, and Status field to set Todo.
- Issue does not resolve: report the error and stop.

Record issue number and URL in `temp/HANDOVER.md`.

### Step 7: Reference next steps

Inform the user:

- Type, Area, and Difficulty will be set during **specification**.
- If the ticket is thin, reference `method-specify.md` and `method-ensure-board-fields.md`.
- Do not move the ticket to In Progress or assign it. It stays in Todo until specification begins.

### Step 8: Tidy

Delete temporary files created during creation (draft bodies, scratch scripts).

Record in `temp/HANDOVER.md`:

```markdown
### Tidy
- Temp files deleted: yes / no
```

### Step 9: Post-mortem and adjustment capture

After the ticket is created and verified, review the session for process gaps before deciding whether any adjustment is needed.

#### 9a. Consult Bob

The agent plays both roles.

Bob gives recommendations on:

- Whether anything went wrong during the session: tool failures, script errors, method ambiguities, or unexpected behaviour.
- Whether any errors were one-off glitches or indicate a repeatable process gap.
- Whether the ticket creation method itself has gaps: unclear steps, missing verification gates, or inadequate guidance.
- Whether any finding warrants retooling a script, method, or skill.

Kimi translates Bob's recommendations into concrete actions:

- One-off glitches → record in `temp/HANDOVER.md` only; no persistent adjustment.
- Repeatable process gaps → create an adjustment document in `scripts/adjustments/` and append to `scripts/ADJUSTMENTS.md`.
- Method gaps → fix directly if low-risk, or add a reminder to `AGENTS-LOCAL.md` if discussion is needed.

#### 9b. Decision gate

Create an adjustment **only** if the session reveals a tool, script, or method that needs retooling. An adjustment is a todo, not a historical record. The goal is zero open adjustments.

If no retooling is needed, write session continuity notes to `temp/HANDOVER.md` only and skip the persistent adjustment.

If a persistent adjustment is needed:

1. Write the adjustment document to `scripts/adjustments/YYYY-MM-DD-ticket-<topic>.md`. Use the template in `tests-local/method-adjustment.md`. Set status to `unprocessed`. Append one line to `scripts/ADJUSTMENTS.md`.
2. Also write session continuity notes to `temp/HANDOVER.md`.

#### 9c. Session continuity notes

Write to `temp/HANDOVER.md`:

```markdown
### Adjustment
- **Tool/script insight:** <what was learned>
- **Prevention:** <what would have avoided the issue>
- **Retooling needed:** yes / no
```

## Error handling

### `scripts/ticket.py` exits 1 (issue created, not on board)

Run `gh project item-add 2 --owner wainwmr --url <issue-url>` manually, then verify Status = Todo.

### `gh issue create` fails (no issue created)

Report error. Do not retry blindly; diagnose auth or network first.

### Board item exists but Status is not Todo

Set Status to Todo via `gh project item-edit`.

### User requests an invalid Area

The script prints available options; select the correct one and retry.
