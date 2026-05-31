```text
ticket <title> [--type bug|feature|tech debt] [--area <area>] [--body <text>|--body-file <path>]
```

Create a new ticket on the Spem Player GitHub Project board.

## Meta-instruction

Follow these instructions step by step. Do not proceed to the next step until the current step is fully completed and its required output has been written to the handover document.

At the end of each checkpoint step, append a structured summary to the handover document. If context compaction occurs, read the handover document to determine the current step before continuing.

## Handover document structure for ticket sessions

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
- Verify the working tree is clean (`git status --short`). If dirty, note it in the handover document but do not wait on it.
- Record the current branch in the handover document under `## Starting Branch`.

### Step 1: Gather context

- Collect from the user: proposed title, symptom, affected files, desired outcome.
- If the user says "ticket that", "ticket this", or similar without a title, infer the title from the most recent context (Bob recommendation, bug report, discussion topic, or code anomaly). State the inferred title explicitly.
- If the user provides a body, accept it. If not, note that the body will be written during specification.
- Do **not** attempt to infer Type, Area, or Difficulty unless the user explicitly states them. Creation has insufficient context for reliable judgement.

**Verbatim preference rule:** When the ticket body includes a third-party recommendation, analysis, or quote (for example, a Bob recommendation, a linter error message, or a stack trace), prefer the verbatim source over a summary. Cite the source and preserve formatting. Summaries can be added in parentheses if context is needed, but the raw quote must be present.

### Step 2: Draft ticket

From the context in Step 1, produce a draft ticket:

- **Title:** Auto-generated from the user's intent. If the user supplied a title, use it. If the user said "ticket that", generate a concise title that captures the core topic. The title does not need to be perfect; specification will refine it.
- **Body:** Draft the body using the verbatim preference rule. If there is no body, note `(No description provided)`.
- **Type / Area:** Only include if the user explicitly requested them. Otherwise leave blank for specification time.

### Step 3: Interactive approval gate

Present the draft to the user in this exact format:

```text
Proposed ticket:
- Title: <title>
- Type: <type or blank>
- Area: <area or blank>
- Body preview: <first 200 characters or "(No description provided)">

Approve, edit, or cancel?
```

**If the user has already delegated a multi-step workflow** (for example, `bug-hunt next`, `specify all`, or `work <ticket>`), skip this gate and proceed to Step 4. The user reviews the ticket at specification time.

**If the user invoked `ticket` directly,** wait for explicit response. Do not proceed without it.

- **Approve** → proceed to Step 4.
- **Edit** → accept the user's change, update the draft, and present again. Repeat until approved or cancelled.
- **Cancel** → stop. Record in the handover document that creation was cancelled by user.

### Step 4: Consult Bob (lightweight sanity check)

The agent plays both roles.

Bob does a quick sanity check on the approved draft:

- Is the title a complete phrase, not a fragment?
- Is the body likely to be understood by someone reading it in two weeks?
- Is it obviously duplicative of a recent open ticket?

The agent translates Bob's recommendations into concrete actions:

- If Bob flags nothing significant → proceed.
- If Bob suggests a minor title tweak → apply it and note in the handover document. Do not re-present to the user; ticket quality rules will catch deviations at specification time.
- If Bob flags a likely duplicate → run Step 5 (duplicate scan) before creation, even for non-bug tickets.

The agent verifies that every topic Bob advised on has a corresponding concrete action. The user must never be asked to answer Bob's questions.

### Step 3: Finalise title and body

- Lock the title agreed with Bob.
- Prepare the body for submission.
  - Always write the body to a temporary file and use `--body-file`. `Get-Content` without `-Encoding UTF8` reads files as cp1252 on Windows, corrupting UTF-8 characters such as en-dashes into mojibake.
  - Never pass `--body` directly from PowerShell, even for short ASCII text. Backtick collision between PowerShell escape sequences and markdown fences produces mangled output.
- If no body is provided, `scripts/ticket.py` will insert `(No description provided)`. This is acceptable; the body will be expanded during specification.

Preferred pattern:

```console
python scripts/ticket.py "Title" --body-file temp/ticket-body.md
```

### Step 5: Duplicate scan

For **bug** tickets, scan open board items (status not Done, not Ready for Main), matching on file name, function name, and symptom keywords. Threshold is conservative; a shared file name alone is not enough.

- If an obvious duplicate is found, report it to the user and ask whether to add a comment to the existing ticket instead. Stop.
- If no duplicate is found, proceed.

For **feature** and **tech debt** tickets, skip this step unless Bob flagged a likely duplicate in Step 4.

Record the result in the handover document.

### Step 6: Create the ticket

Run `scripts/ticket.py` with the approved title and body.

- **Only** pass `--type` or `--area` if the user explicitly requested them at creation time. Do not infer them.
- Do not pass `--difficulty`. Difficulty is deferred to specification time.
- The script always sets **Status = Todo**.
- If step 1 identified a specific affected source file, pass `--target <file>`.
  The script will check `bughunt-queue.json` and bail if another agent is
  actively hunting that file — preventing duplicate tickets. If it bails, wait
  for the hunt to finish before filing.

Example (minimal):

```console
python scripts/ticket.py "Fix canvas click returning wrong bar on narrow viewports" --body-file temp/ticket-body.md
```

Example (with target guard):

```console
python scripts/ticket.py "Fix canvas click returning wrong bar on narrow viewports" --type bug --area Canvas --target src/ts/MusicScore.ts --body-file temp/ticket-body.md
```

### Step 7: Verification gate

Before proceeding, confirm:

- [ ] The issue URL resolves (`gh issue view <number>`).
- [ ] The board item exists (`gh project item-list 2 --owner wainwmr --limit 200 --format json`
  and grep for the issue number; verify `totalCount` matches item count before concluding).
- [ ] Status is **Todo**.

If any check fails, diagnose and recover:

- Issue created but not on board: run `gh project item-add 2 --owner wainwmr --url <issue-url>` manually, then verify Status.
- Status not Todo: run `gh project item-edit` with the project ID, item ID, and Status field to set Todo.
- Issue does not resolve: report the error and stop.

Record issue number and URL in the handover document.

### Step 8: Reference next steps

Inform the user:

- Type, Area, and Difficulty will be set during **specification**.
- If the ticket is thin, reference `method-specify.md` and `method-ensure-board-fields.md`.
- Do not move the ticket to In Progress or assign it. It stays in Todo until specification begins.

### Step 9: Tidy

Delete temporary files created during creation (draft bodies, scratch scripts).

Record in the handover document:

```markdown
### Tidy
- Temp files deleted: yes / no
```

### Step 10: Post-mortem and item capture

After the ticket is created and verified, review the session for process gaps before deciding whether any item is needed.

#### 10a. Consult Bob

The agent plays both roles.

Bob gives recommendations on:

- Whether anything went wrong during the session: tool failures, script errors, method ambiguities, or unexpected behaviour.
- Whether any errors were one-off glitches or indicate a repeatable process gap.
- Whether the ticket creation method itself has gaps: unclear steps, missing verification gates, or inadequate guidance.
- Whether any finding warrants retooling a script, method, or skill.

The agent translates Bob's recommendations into concrete actions:

- One-off glitches → record in the handover document only; no persistent item.
- Repeatable process gaps or method gaps → create a Workbench item via `python scripts/workbench.py add "<title>" --type Meta --source method-ticket`.

#### 10b. Decision gate

Create a Workbench item **only** if the session reveals a tool, script, or method that needs retooling. An item is a todo, not a historical record. The goal is zero open items.

If no retooling is needed, write session continuity notes to the handover document only and skip the persistent item.

If a persistent item is needed:

1. Run `python scripts/workbench.py add "<title>" --type Meta --source method-ticket --body <body>`. See `tests-local/method-item.md` for the procedure.
2. Also write session continuity notes to the handover document.

#### 10c. Session continuity notes

Write to the handover document:

```markdown
### Lesson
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
