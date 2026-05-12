```text
investigation
investigation show <file-or-slug>
investigation add <file> <slug> [--source <method>]
investigation process <file-or-slug>
```

Manage local investigations — suspicious but unconfirmed anomalies discovered during bug hunts, code review, or testing. Not for repo bugs or tech debt (those use tickets and refactor reports).

## investigation

Show all unprocessed investigations.

1. Read `scripts/INVESTIGATIONS.md`.
2. Filter entries with status `unprocessed`.
3. Print:

   ```text
   Investigations: N unprocessed
   - YYYY-MM-DD | file | slug | one-line summary
   ```

## investigation show <file-or-slug>

Display the detailed investigation document.

1. Match `<file-or-slug>` against `scripts/investigations/` filenames.
2. If exactly one match, read and display the file.
3. If multiple matches, list them and ask for clarification.

## investigation add <file> <slug> [--source <method>]

Create a new investigation document from template.

1. Generate filename: `scripts/investigations/<file>-<slug>.md`.
2. Check for duplicates:
   - Search `scripts/investigations/<file>-*.md` for existing items.
   - Read titles and suspicion sections. Use fuzzy matching on the symptom description, function, and behavioural anomaly.
   - If a candidate matches, present it and ask: "This investigation already exists: <title>. Update it, skip, or create a new one?"
3. Populate template with known data:
   - Date: today (get from system: `[System.DateTime]::Now.ToString("yyyy-MM-dd")`)
   - Source: `--source` flag or inferred from context
   - Status: `unprocessed`
4. Append one line to `scripts/INVESTIGATIONS.md` under `## Unprocessed`.
5. Open the file for editing (agent fills in Suspicion, Confirmation Steps).

## investigation process <file-or-slug>

Conclude an investigation after action has been taken.

1. **Present the full investigation.**

   Read the investigation document (`scripts/investigations/<file>-<slug>.md`). Present to the user:

   - **Suspicion:** what was noticed and why
   - **Confirmation steps:** what experiment or probe was run
   - **Result:** what was discovered

   Do not summarise. Quote the document directly so the user can confirm or correct the scope before work begins.

2. **Run confirmation steps.**

   Execute the probe, experiment, or inspection described in the Confirmation Steps section. Record the outcome.

3. **Consult Bob.**

   Ask Bob (dev-coach) whether the finding needs a ticket, a refactor, or is a false positive. Provide the full context: what file is involved, what the anomaly is, and what the probe revealed.

   - If Bob recommends a ticket: create it via `tests-local/method-ticket.md`.
   - If Bob recommends a refactor: add it to the file's refactor report.
   - If Bob says false positive: document why.
   - Record Bob's recommendation in `temp/HANDOVER.md`.

4. **Update the investigation record.**

   - Update status from `unprocessed` to `processed` in the investigation document.
   - Populate the `Result` field (`confirmed-bug`, `confirmed-refactor`, `confirmed-false-positive`, or `stale`).
   - If a ticket was created, record the number in the `Ticket` field.
   - Append the concrete outcome under the `## Result` heading.

5. **Update the refactor report** (mandatory).

   Update `wiki/refactor-<File>.md` to state the conclusion. Update the `Updated:` date to the current local time. Get the datetime from the system; do not use cached or assumed times. Preserve LF line endings (`newline="\n"` when writing); the wiki has `*.md text eol=lf` in `.gitattributes` and CRLF causes spurious diffs. Example:

   ```markdown
   ### A. touchmove bound to handleCanvasClick
   **Concluded 2026-05-10.** Confirmed false positive. The shimmer loop redraws
   the canvas continuously, so rapid touchmove events do not leave stale state.
   No action taken.
   ```

   If the result is a confirmed bug, cross-reference the ticket. If a refactor, cross-reference the refactor item.

6. **Update the index.**

   Move the index line from `## Unprocessed` to `## Processed` in `scripts/INVESTIGATIONS.md`.

7. **Optional adjustment.**

   Only if the user explicitly asks: run `adjustment add` to create an adjustment document. Do not auto-create.

## Template

```markdown
# <Short title>

- **Date:** YYYY-MM-DD
- **Source file:** `src/ts/File.ts`
- **Status:** unprocessed / in-progress / processed
- **Result:** confirmed-bug / confirmed-refactor / confirmed-false-positive / stale
- **Ticket:** #NNN or blank

## Suspicion

What the code looks like and why it is suspicious. Include the function name,
the relevant lines, and any context the bug hunt agent discovered. This section
must contain enough clues that a future investigator can locate the code without
re-running the bug hunt.

## Confirmation steps

Exact experiment, probe, or inspection needed to confirm or rule out. Include
specific commands, test cases, or browser steps.

## Result

What was discovered after investigation.

## Process note

What method, script, or process change is needed to prevent similar items from
stalling.
```

## When to Use

- After a bug hunt discovers a suspicious pattern that cannot be confirmed without a probe or experiment.
- After code review reveals an anomaly whose impact is unclear.
- When a test fails with an ambiguous root cause that needs isolation before fixing.
- When a user reports intermittent behaviour that needs reproduction before ticketing.

## When Not to Use

- For confirmed repo bugs in Spem Player source code — use `ticket` and `specify` instead.
- For per-file tech debt with clear impact — use refactor reports (`wiki/refactor-*.md`) instead.
- For one-off observations with no recurrence risk — add a note to the session handover instead.
