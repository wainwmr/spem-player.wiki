# Method: Create Copilot Instructions

```text
create-copilot
```

Rewrite `~/.github/copilot-instructions.md` from the source skills and project docs.

## Outputs

This method produces two outputs on every run:

1. **`~/.github/copilot-instructions.md`** — the regenerated copilot instructions file.
2. **This file (`method-create-copilot.md`)** — updated section handlers to reflect any
   structural changes discovered in the source files (renamed sections, new sections,
   removed sections). If a handler name or source reference becomes stale during the
   run, update it here before finishing.

## Important: regeneration, not patching

This method regenerates `~/.github/copilot-instructions.md` from the source files every time it runs. It does not read or edit the existing copilot-instructions.md. The output is produced by applying heuristics to the source material. If a heuristic is removed, the corresponding content from the source naturally appears in the output. There is no "add back" step.

## Principle

The copilot instructions should stay as close to the source material as possible. Only omit or alter when there is a specific, justified reason. Default to verbatim copy.

## End-of-step checkpoints (T18)

Every numbered step ends with a checkpoint — its last action is

```console
python ~/.local/bin/lock.py update <AGENT> --method create-copilot --from-step "<n-1 Title>" --to-step "<n Title>"
```

Run entry uses the re-init form (`--step "<1 Title>"`, no `--from-step`/`--to-step`).

**Lock discipline.** This method claims the workspace lock in step 1 and holds it
through step 4 (the interactive walkthrough). The lock is yielded between
walkthrough rounds — released before each user-input pause and reclaimed before
presenting the next section — so peers are not blocked for the duration of the
conversation. Step 5 writes the shared output file and releases the lock.
Step 6 is lockless.

**On failure, do not checkpoint.** If a step fails part-way, do **not** run its
checkpoint. Fix and re-run.

All `python ~/.local/bin/lock.py` calls are conditional on `~/.local/bin/lock.py`
existing. If it does not exist, skip those lines and proceed.

## Steps

### 1. Guard

Check and report current lock state:

```console
python ~/.local/bin/lock.py status
```

Then claim the workspace:

```console
python ~/.local/bin/lock.py claim <AGENT> <AGENT> --method create-copilot --step "1 Guard" --interval 1 --timeout 290
```

This blocks until the lock is free (~5-minute timeout, default 290s).
If it times out, stop and tell the user. If it succeeds, proceed.

```console
python ~/.local/bin/lock.py update <AGENT> --method create-copilot --step "1 Guard"
```

### 2. Read sources

If `AGENTS.md` does not exist, bail — this method cannot run without it.

Read all of these before proceeding:

- `~/.kimi/skills/user/SKILL.md`
- `~/.kimi/skills/dev-coach/SKILL.md`
- `~/.kimi/skills/ai-coach/SKILL.md`
- `AGENTS.md`
- `AGENTS-LOCAL.md` (if it exists)
- `doc/CONTRIBUTING.md` (if it exists)

```console
python ~/.local/bin/lock.py update <AGENT> --method create-copilot --from-step "1 Guard" --to-step "2 Read sources"
```

### 3. Map sections

1. List the current h2 and h3 sections in each source file.
2. Map each section to the most relevant handler below.
3. If the structure of a source file has changed (sections added, removed, merged, or renamed), do not blindly follow the handler names. Apply the heuristic from the most relevant handler, or flag it as uncertain.

```console
python ~/.local/bin/lock.py update <AGENT> --method create-copilot --from-step "2 Read sources" --to-step "3 Map sections"
```

### 4. Walk through sections

All `python ~/.local/bin/lock.py` calls in this step are conditional on
`~/.local/bin/lock.py` existing.

#### Yield while waiting for user input

The walkthrough is the long part of this method, and each round of
section confirmation is interactive — the agent presents, waits for the
user, presents the next. The wait is real work-blocking time for any
peer agent. Apply the "claim late, release early, hold briefly"
principle:

- **Release the lock immediately before pausing for user input.**
- **Reclaim** (with `claim <AGENT> <AGENT> --method create-copilot --step "4 Walk: <section>"`)
  **before presenting the next round.** Use the section name in the step
  label so the lock's state reflects the live position.
- A peer agent that wants the workspace during a user-input wait gets it
  for the seconds-to-minutes between rounds. The reclaim adds a few
  seconds of lag per round, which is acceptable.

Skip the yield only if the session is observably the only agent active
(no parallel work in flight). The default is yield.

#### Walkthrough protocol

1. Ask the user: "Are there any specific sections you want to revisit, or shall I walk through all of them?"
2. If the user names specific sections, jump to those. For all other sections, state "Fast-forward: [section name] — applying previous heuristic" and move on without asking.
3. If the user says "all", "walk through all", or gives no guidance, visit every section in order.
4. For each section being visited:
   - State the source file and section name.
   - State the heuristic.
   - If the heuristic says "copy verbatim", state that and ask "Confirm?"
   - If the heuristic says "adapt", show the adapted text and ask "Confirm or amend?"
   - If the heuristic says "exclude", state what is excluded and why, and ask "Confirm?"
   - If the heuristic says "include new content", show the proposed content and ask "Confirm or amend?"

After all sections are confirmed, checkpoint. If you yielded between
sections via per-section reclaims, the lock is held from the last
reclaim; if the walkthrough was skipped, the lock from step 1 is still
held.

```console
python ~/.local/bin/lock.py update <AGENT> --method create-copilot --from-step "3 Map sections" --to-step "4 Walk through sections"
```

(If you yielded between sections, `--from-step` is `"4 Walk: <last-section-name>"`
instead — whichever step label the lock currently holds.)

### 5. Write file

Write `~/.github/copilot-instructions.md` in the order defined by the handlers.

After writing, release the workspace:

```console
python ~/.local/bin/lock.py release
```

```console
python ~/.local/bin/lock.py update <AGENT> --method create-copilot --from-step "4 Walk through sections" --to-step "5 Write file"
```

(If you yielded between sections in step 4, `--from-step` is `"4 Walk: <last-section-name>"`.)

### 6. Report

Report: "`copilot-instructions.md` written. [N] sections unchanged, [M] sections adapted, [P] sections added."

```console
python ~/.local/bin/lock.py update <AGENT> --method create-copilot --from-step "5 Write file" --to-step "6 Report"
```

## Section handlers

Go through the sections in the order they appear below. For each section, apply the heuristic and obtain user confirmation before moving on.

### Communication

**Source:** `andrea/SKILL.md`: the writing and interaction rules (moved there from `user/SKILL.md`, 2026-07-11).
**Heuristic:** Copy Andrea's trigger, charter, six questions, writing rules and interaction rules verbatim. Leave out her Pointers and Maintenance sections; they instruct her maintainers, not Copilot.

### Working Practices

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim. Adapt the diagnostics line: change "After every file write, run `get_all_diagnostics`" to "After every file write, check the VS Code Problems tab before responding. If errors or warnings exist, fix them before proceeding."

Include or exclude the Bob/Clive consultation protocol depending on whether Copilot is known to be able to invoke those personas. If Copilot can read skill files directly (`~/.kimi/skills/`), keep the reference verbatim. Only inline the protocol if Copilot cannot read the external file.

### Commands

**Source:** `user/SKILL.md`
**Heuristic:** Copy all commands from `user/SKILL.md` and `AGENTS-LOCAL.md`. Exclude none unless Copilot demonstrably cannot execute them. The AGENTS-LOCAL Overrides section handles restrictions on mutating commands.

### Reminder Mechanism

**Source:** Copilot-specific — maintained directly in `copilot-instructions.md`, not sourced from `user/SKILL.md`. Consider moving to `user/SKILL.md` in a future revise-user-skill pass.
**Heuristic:** Preserve verbatim.

### Sessions / Boot

**Source:** `user/SKILL.md`
**Heuristic:** Replace the Sessions section with lightweight inline boot instructions: "At the start of every session, and whenever the user says 'boot', perform these checks and report briefly: read project documentation and then find the `C:/Users/Andrew/.local/bin/method-boot.md` file and follow its instructions." Omit the reporting, test running, and background tasks that the Kimi project startup method performs.

### System

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim.

### GitHub CLI JSON Schemas

**Source:** `AGENTS-LOCAL.md` (the JSON Schema Notes and pagination-guard sections; this content left `user/SKILL.md` before 2026-07-12). The GitHub CLI section was deleted on 2026-08-03: its only claim was `gh project item-edit`'s flag names, which are homed in `scripts/perseus.py` and `scripts/op.py` beside the code that makes the call, and hand-rolling that command is forbidden elsewhere in `AGENTS-LOCAL.md`.
**Heuristic:** Compact into one bullet list, keeping each rule's wording.

### Shell commands

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim. Covers the `Shell commands`, `Shell rules (any shell)`, and `If you must use PowerShell` sections (the former `Shell command reliability hierarchy` + `Forbidden in all contexts`, restructured 2026-06-08 when Kimi moved to a Git Bash backend; the PowerShell rules are now relegated into the fallback block).

### Session Recovery

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim, and keep the Claude and Copilot session-store paths beside the Kimi one; Copilot recovers from its own transcripts. Despite being Kimi-specific, these files are readable by Copilot and useful for recovery.

After the verbatim Session Recovery content, append the following Copilot-specific compaction-detection block verbatim. The block lives only in `copilot-instructions.md` (not in any source skill or AGENTS-LOCAL.md), and must be re-added on every regeneration:

```markdown
### Copilot-Specific Compaction Detection Protocol

At the start of every user turn, before using any other tool, run python ~/.local/bin/compaction_check.py --check <SESSION_SECRET>
```

### Command Selection

**Source:** Copilot-specific guidance in `copilot-instructions.md`, checked
against `user/SKILL.md` § Shell.
**Heuristic:** Preserve the section only while its command choices agree with
the current user skill's shell rules; update the examples when those rules move.

### Windows Encoding

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim, then keep the two Copilot-only bullets (the subprocess encoding mapping and the utf-8-sig gloss) ahead of the source text; they predate the user skill's slimmer section and remain true (kept 2026-07-12).

### Skills and Personas

**Source:** `dev-coach/SKILL.md` and `ai-coach/SKILL.md`
**Heuristic:** No separate section needed. Copilot reads skill files directly. References in Working Practices are sufficient. Bob protocol references the dev-coach skill directly — no inline needed.

### AGENTS-LOCAL Overrides

**Source:** `AGENTS-LOCAL.md`
**Heuristic:** Generate a list of commands and actions that Copilot should not perform without explicit user instruction. This prevents Copilot from mutating board state, publishing PRs, or running Kimi-specific workflows. Review the State Mutation Rules and Commands sections in `AGENTS-LOCAL.md` to build the list.
