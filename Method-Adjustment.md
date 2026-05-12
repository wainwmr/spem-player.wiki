```text
adjustment
adjustment show <topic-or-date>
adjustment add <topic> [--source <method>]
adjustment process <topic-or-date>
```

Manage local adjustments — actionable insights about tooling, process, method gaps, and Kimi session patterns. Not for repo bugs or tech debt (those use tickets and refactor reports).

An adjustment is a todo, not a historical record. Create one only when retooling is required. The goal is zero open adjustments.

## adjustment

Show all unprocessed local adjustments.

1. Read `scripts/ADJUSTMENTS.md`.
2. Filter entries with status `unprocessed`.
3. Print:

   ```text
   Adjustments: N unprocessed
   - YYYY-MM-DD | topic | source | one-line summary
   ```

## adjustment show <topic-or-date>

Display the detailed adjustment document for a topic.

1. Match `<topic-or-date>` against `scripts/adjustments/` filenames (kebab-case topic or date prefix).
2. If exactly one match, read and display the file.
3. If multiple matches, list them and ask for clarification.

## adjustment add <topic> [--source <method>]

Create a new adjustment document from template.

1. Generate filename: `scripts/adjustments/YYYY-MM-DD-<topic>.md`.
2. Populate template with known data:
   - Date: today (get from system: `[System.DateTime]::Now.ToString("yyyy-MM-dd")`)
   - Source: `--source` flag or inferred from context
   - Status: `unprocessed`
3. Append one line to `scripts/ADJUSTMENTS.md`.
4. Open the file for editing (agent fills in Finding, Action, Prevention, Process Note).

## adjustment process <topic-or-date>

Mark an adjustment as processed after action has been taken.

**Principle:** Adjustments are findings, not instructions. They exist to support a two-way dialog with the user about how best to address the underlying issue. Do not treat an adjustment as a self-executing mandate. Explicit user agreement is required before implementing any change.

1. **Present the full adjustment.**

   Read the adjustment document (`scripts/adjustments/YYYY-MM-DD-<topic>.md`). Present to the user:

   - **Finding:** what was wrong or discovered
   - **Action:** what the adjustment recommends changing
   - **Prevention:** how to avoid recurrence
   - **Process Note:** what method, script, or process change is needed

   Do not summarise. Quote the document directly so the user can confirm or correct the scope before work begins.

2. **Wait for explicit agreement.**

   Stop and ask the user whether to proceed. Acceptable confirmations include direct instructions such as "do it", "proceed", "yes", or any message that explicitly approves the proposed action. Do not proceed based on silence or inferred intent.

3. **Consult Bob.**

   Ask Bob (dev-coach) whether the proposed change needs tests. Provide the full context: what file or script is being modified, what the change does, and what could regress if the change is wrong.

   - If Bob recommends tests: write the failing test first, watch it fail, then write the minimal code to pass. Follow red-green-refactor.
   - If Bob says tests are unnecessary: record his rationale in `temp/HANDOVER.md` under the adjustment step, then proceed.

4. **Implement the change.**

   Make the minimal change that satisfies the adjustment's Action and Prevention sections. Run any relevant linters, type checkers, or script tests before declaring done.

5. **Update the adjustment record.**

   - Update status from `unprocessed` to `processed` in the adjustment document.
   - Append the concrete action taken under a new "Processed" heading.
   - Move the index line from "Unprocessed" to "Processed" in `scripts/ADJUSTMENTS.md`.

## Template

```markdown
# Topic

- **Date:** YYYY-MM-DD
- **Source:** method name, file, or activity
- **Status:** unprocessed / in-progress / processed
- **Upstream needed:** yes / no

## Finding

What was wrong or discovered.

## Action

What was changed.

## Prevention

How to avoid recurrence.

## Process Note

What method, script, or process change is needed to action this adjustment.

## When to Use

- After a method post-mortem reveals a checklist gap, tool misuse, or process breakdown.
- After a Kimi session failure (compaction recovery, tool misuse, instruction drift).
- After a script run reveals a recurring pattern (mock shape mismatch, platform-specific path issue).
- When you notice a local pattern that does not belong in a ticket (no user-facing impact).

## When Not to Use

- For repo bugs in Spem Player source code — use `ticket` and `specify` instead.
- For per-file tech debt — use refactor reports (`wiki/refactor-*.md`) instead.
- For one-off observations with no recurrence risk — add a note to the session handover instead.
```
