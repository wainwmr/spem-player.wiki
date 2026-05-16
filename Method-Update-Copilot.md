# Method: Update Copilot Instructions

## Purpose

Synchronise the user skill (`~/.kimi/skills/user/SKILL.md`) with the GitHub Copilot instructions file (`~/.github/copilot-instructions.md`). One is the authoritative source for Kimi CLI; the other governs GitHub Copilot Chat. They should contain the same baseline interaction rules.

## Trigger

Run this method when:

- The user edits `SKILL.md` and wants the same rules in `copilot-instructions.md`
- The user edits `copilot-instructions.md` and wants the same rules in `SKILL.md`
- A scheduled reminder fires (see `AGENTS-LOCAL.md`)
- Either file drifts from the other (detected by this method)

## Prerequisites

- Both files exist and are readable
- `markdownlint-cli2` and `fix_markdown.py` are available if the files need linting

## Steps

### 1. Read both files

Read the full contents of:

- `~/.kimi/skills/user/SKILL.md`
- `~/.github/copilot-instructions.md`

### 2. Compare line by line

For each content unit (heading, bullet point, paragraph, or code block) in the user skill, determine if it exists in copilot-instructions:

- **(a) Identical:** Present in both, word-for-word (modulo markdown formatting)
- **(b) Present but different:** Present in both, but text differs meaningfully
- **(c) Not in copilot-instructions:** Present in user skill, absent from copilot-instructions

Then find content units present in copilot-instructions but absent from the user skill:

- **(d) Not in user skill:** Present in copilot-instructions, absent from user skill

### 3. Produce a numbered report

Count totals for each category. List every (b), (c), and (d) item with a unique identifier (B1, B2... C1, C2... D1, D2...). Include the exact text from both files for (b) items.

Save the report to `temp/copilot-sync-report.md`.

### 4. Review with the user

Present the report. For each (b), (c), and (d), ask the user which file is authoritative and whether to:

- Copy from skill to copilot-instructions
- Copy from copilot-instructions to skill
- Edit both to a new common text
- Leave as-is (intentional divergence)

### 5. Apply changes

For each item the user approves:

1. Edit the target file using the exact text from the source file (or the newly agreed text)
2. After each edit, run `get_errors` to check for problems
3. Run `markdownlint-cli2 --fix` on any `.md` file changed
4. Run `fix_markdown.py` on the file
5. Re-run `markdownlint-cli2` to confirm no errors remain

### 6. Verify convergence

Re-run Steps 2-3. Confirm that all approved items have moved to category (a). Any remaining (b), (c), or (d) items should be ones the user explicitly chose to keep divergent.

### 7. Commit

If the user requests a commit:

1. Stage the changed files
2. Write a commit message: `docs: sync copilot-instructions with user skill` or `docs: sync user skill with copilot-instructions`
3. Check the commit follows good practice

### 8. Record adjustment

If any surprises occurred (e.g., one file had a rule the other should have had, or a divergence was intentional but not documented), append a note to the handover document under `## Adjustments`.
