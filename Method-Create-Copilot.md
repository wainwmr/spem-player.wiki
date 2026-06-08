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

## Guard

If `~/.local/bin/lock.py` exists, check and report current state:

```console
python ~/.local/bin/lock.py status
```

Then claim the agent lock:

```console
python ~/.local/bin/lock.py claim <AGENT> <AGENT> --method create-copilot --step "1 Guard"
```

This blocks until the lock is free (~5-minute timeout, default 290s).
If it times out, stop and tell the user. If it succeeds, proceed.

After writing `~/.github/copilot-instructions.md` (step 6 of the interactive protocol):

```console
python ~/.local/bin/lock.py release
```

If `~/.local/bin/lock.py` does not exist, skip this guard entirely.

## Sources

If `~/.local/bin/lock.py` exists:

```console
python ~/.local/bin/lock.py update <AGENT> --step "2 Read sources" --from-step "1 Guard"
```

If `AGENTS.md` does not exist, bail — this method cannot run without it.

Read all of these before proceeding:

- `~/.kimi/skills/user/SKILL.md`
- `~/.kimi/skills/dev-coach/SKILL.md`
- `~/.kimi/skills/ai-coach/SKILL.md`
- `AGENTS.md`
- `AGENTS-LOCAL.md` (if it exists)
- `doc/CONTRIBUTING.md` (if it exists)

## Preparation

If `~/.local/bin/lock.py` exists:

```console
python ~/.local/bin/lock.py update <AGENT> --step "3 Map sections" --from-step "2 Read sources"
```

1. List the current h2 and h3 sections in each source file.
2. Map each section to the most relevant handler below.
3. If the structure of a source file has changed (sections added, removed, merged, or renamed), do not blindly follow the handler names. Apply the heuristic from the most relevant handler, or flag it as uncertain.

## Section handlers

Go through the sections in the order they appear below. For each section, apply the heuristic and obtain user confirmation before moving on.

### Communication

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim.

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

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim.

### Shell commands

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim. Covers the `Shell commands`, `Shell rules (any shell)`, and `If you must use PowerShell` sections (the former `Shell command reliability hierarchy` + `Forbidden in all contexts`, restructured 2026-06-08 when Kimi moved to a Git Bash backend; the PowerShell rules are now relegated into the fallback block).

### Session Recovery

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim. Despite being Kimi-specific, these files are readable by Copilot and useful for recovery.

After the verbatim Session Recovery content, append the following Copilot-specific compaction-detection block verbatim. The block lives only in `copilot-instructions.md` (not in any source skill or AGENTS-LOCAL.md), and must be re-added on every regeneration:

```markdown
### Copilot-Specific Compaction Detection Protocol

At the start of every user turn, before using any other tool, run python ~/.local/bin/compaction_check.py --check <SESSION_SECRET>
```

### Command Selection

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim.

### Windows Encoding

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim.

### Skills and Personas

**Source:** `dev-coach/SKILL.md` and `ai-coach/SKILL.md`
**Heuristic:** No separate section needed. Copilot reads skill files directly. References in Working Practices are sufficient. Bob protocol references the dev-coach skill directly — no inline needed.

### AGENTS-LOCAL Overrides

**Source:** `AGENTS-LOCAL.md`
**Heuristic:** Generate a list of commands and actions that Copilot should not perform without explicit user instruction. This prevents Copilot from mutating board state, publishing PRs, or running Kimi-specific workflows. Review the State Mutation Rules and Commands sections in `AGENTS-LOCAL.md` to build the list.

## Interactive protocol

All `python ~/.local/bin/lock.py` calls in this section are conditional on
`~/.local/bin/lock.py` existing. If it does not exist, skip those lines and
proceed.

```console
python ~/.local/bin/lock.py update <AGENT> --step "4 Walk through sections" --from-step "3 Map sections"
```

### Yield while waiting for user input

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
5. After all sections are confirmed, update the lock and assemble the file:

   ```console
   python ~/.local/bin/lock.py update <AGENT> --step "5 Write file" --from-step "4 Walk through sections"
   ```

   (If you yielded between sections via per-section reclaims,
   `--from-step` is `"4 Walk: <last-section-name>"` instead — whichever
   step label the lock currently holds.)

   Write `~/.github/copilot-instructions.md` in the order defined by the handlers.
6. Report: "`copilot-instructions.md` written. [N] sections unchanged, [M] sections adapted, [P] sections added."
