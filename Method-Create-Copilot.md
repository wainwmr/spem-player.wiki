# Method: Create Copilot Instructions

```text
create-copilot
```

Rewrite `~/.github/copilot-instructions.md` from the source skills and project docs.

## Important: regeneration, not patching

This method regenerates `~/.github/copilot-instructions.md` from the source files every time it runs. It does not read or edit the existing copilot-instructions.md. The output is produced by applying heuristics to the source material. If a heuristic is removed, the corresponding content from the source naturally appears in the output. There is no "add back" step.

## Principle

The copilot instructions should stay as close to the source material as possible. Only omit or alter when there is a specific, justified reason. Default to verbatim copy.

## Sources

Read all of these before proceeding:

- `~/.kimi/skills/user/SKILL.md`
- `~/.kimi/skills/dev-coach/SKILL.md`
- `~/.kimi/skills/ai-coach/SKILL.md`
- `AGENTS.md`
- `AGENTS-LOCAL.md`
- `doc/CONTRIBUTING.md`

## Preparation

1. List the current h2 and h3 sections in each source file.
2. Map each section to the most relevant handler below.
3. If the structure of a source file has changed (sections added, removed, merged, or renamed), do not blindly follow the handler names. Apply the heuristic from the most relevant handler, or flag it as uncertain.

## Section handlers

Go through the sections in the order they appear below. For each section, apply the heuristic and obtain user confirmation before moving on.

### Communication

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim. Drop the permission-logging line ("Before any WriteFile, StrReplaceFile, Shell, or Agent call that mutates state...").

### Working Practices

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim. Adapt the diagnostics line: change "After every file write, run `get_all_diagnostics`" to "After every file write, check the VS Code Problems tab before responding. If errors or warnings exist, fix them before proceeding."

Include or exclude the Bob/Clive consultation protocol depending on whether Copilot is known to be able to invoke those personas. If Copilot can read skill files directly (`~/.kimi/skills/`), keep the reference verbatim. Only inline the protocol if Copilot cannot read the external file.

### Step-by-step mode

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim.

### Commands

**Source:** `user/SKILL.md`
**Heuristic:** Copy all commands that are relevant to Copilot. The full list from the user skill is: `syn`, `boot`, `delint`, `walkthrough`, `handover`, `remind`, `stop`/`wait`/`pause`, `bye`, `create-copilot`, `report`, `sync`, `board`, `assigned`, `mark`, `specify`, `work`, `bug-hunt`, `bug-hunt-group`, `adjustment`, `investigation`, `summarise activity`, `recover`, `redo-pr`. Filter to those that Copilot can meaningfully execute. The AGENTS-LOCAL Overrides section will handle restrictions on mutating commands.

### Reminder Mechanism

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim.

### Sessions / Boot

**Source:** `user/SKILL.md`
**Heuristic:** Replace the Sessions section with lightweight inline boot instructions: "At the start of every session, and whenever the user says 'boot', perform these checks and report briefly: read project documentation and then find the `C:/Users/Andrew/.local/bin/method-boot.md` file and follow its instructions." Omit the reporting, test running, and background tasks that the Kimi startup method performs.

### System

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim.

### GitHub CLI JSON Schemas

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim.

### PowerShell Command Pitfalls

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim.

### Session Recovery

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim. Despite being Kimi-specific, these files are readable by Copilot and useful for recovery.

### Command Selection

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim.

### Windows Encoding

**Source:** `user/SKILL.md`
**Heuristic:** Copy verbatim.

### Skills and Personas

**Source:** `dev-coach/SKILL.md` and `ai-coach/SKILL.md`
**Heuristic:** If Copilot can read skill files directly, keep references to these skills verbatim in Working Practices and do not create a separate section. Only inline skill content if Copilot cannot read the external files. If Copilot cannot invoke Bob and Clive at all, exclude all references to them.

### AGENTS-LOCAL Overrides

**Source:** `AGENTS-LOCAL.md`
**Heuristic:** Generate a list of commands and actions that Copilot should not perform without explicit user instruction. This prevents Copilot from mutating board state, publishing PRs, or running Kimi-specific workflows. Review the State Mutation Rules and Commands sections in `AGENTS-LOCAL.md` to build the list.

## Interactive protocol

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
5. After all sections are confirmed, assemble the file in the order defined by the handlers and write `~/.github/copilot-instructions.md`.
6. Report: "`copilot-instructions.md` written. [N] sections unchanged, [M] sections adapted, [P] sections added."
