# Method: Create Copilot Instructions

```text
create-copilot

Rewrite `~/.github/copilot-instructions.md` from the user skill.

## Scope

The user skill (`~/.kimi/skills/user/SKILL.md`) contains conventions for UK English, working practices, commands, system notes, and tooling guidance. Not all of it applies to Copilot. This method filters, adapts, and rewrites the skill into a single file that Copilot reads at the start of each conversation.

On the first run of this method, present the proposed changes to the user for confirmation before writing the file. On future runs, once the heuristics in this method are mature, the agent may apply them automatically.

## Steps

### 1. Read docs

- Read `~/.kimi/skills/user/SKILL.md`
- and `AGENTS.md`
- and `AGENTS-LOCAL.md`
- and `doc/CONTRIBUTING.md`
- Determine the grouping of instructions. Match the groupings in the user skill to the heuristics below.

### 1b. Structural adaptation

The user skill may have been reorganised since the last walkthrough. Before applying the numbered steps:

1. List the current h2 and h3 sections in the user skill.
2. For each section, determine if it matches a step below. If the structure has changed (sections added, removed, merged, or renamed), do not blindly follow step numbers.
3. Apply the heuristic from the most relevant step, or classify the section:
   - **Kimi-specific** (UI workarounds, session tools, boot methods, shell commands) → exclude or note
   - **Universal** (tone, style, markdown rules, code conventions, plan approval) → copy or adapt
   - **Uncertain** → present to user with rationale

Principles:

- Kimi UI workarounds (for example, thinking blocks) are Kimi-specific even in universal-sounding sections. Session recovery and wire.jsonl schema are cross-agent useful and should be copied.
- Do not assume Copilot lacks a Kimi feature (for example, plan mode). Verify before excluding.
- Command selection guidance is relevant to Copilot because it generates code that runs commands.

### 2. Communication

Copy the entire Communication section from the user skill. Drop the permission-logging line ("Before any WriteFile, StrReplaceFile, Shell, or Agent call that mutates state...") — it was excluded entirely.

### 3. Working Practices

Copy the entire Working Practices section. Where the user skill says "After every file write, run `get_all_diagnostics`", change it to: "After every file write, check the VS Code Problems tab before responding. If errors or warnings exist, fix them before proceeding." VS Code Copilot uses a different diagnostics call.

Exclude the Bob/dev-coach consultation protocol — this is Kimi CLI specific.

### 4. Step-by-step mode

Copy verbatim.

### 5. Commands

Copy all commands. Keep `boot`, `bye`, `delint`, `handover`, `walkthrough`, `remind`, `stop`/`wait`/`pause`, and `syn`.

### 6. Reminder Mechanism

Copy verbatim.

### 7. Sessions / Boot

Replace the Sessions section. Instead of referencing the Kimi CLI `boot` method, write inline lightweight boot instructions: "At the start of every session, before responding to the first message, perform these checks and report briefly: read project documentation, confirm skills, check MCP servers, present due reminders, check git repo and credentials." Omit the reporting, test running, and background tasks that the Kimi startup method performs.

### 8. System

Copy verbatim.

### 9. GitHub CLI JSON Schemas

Copy verbatim.

### 10. PowerShell Command Pitfalls

Copy verbatim.

### 11. Session Recovery

Copy verbatim. Despite being Kimi-specific, these files are readable by Copilot and useful for recovery.

### 12. Windows Encoding

Copy verbatim.

### 13. Present to user

Show the proposed copilot-instructions.md. List excluded sections and adapted lines with rationale. Wait for user confirmation or edits before proceeding.

### 14. Save copilot-instructions.md

Write `~/.github/copilot-instructions.md` using the confirmed list.

### 15. Decide how to handle AGENTS LOCAL

There is already a tools section in user skill but copilot will also be reading `AGENTS-LOCAL.md`, so we will need to work out what it shouldn't be allowed to do from that file. For those, we will make a list, in copilot-instructions, of overrides to `AGENTS-LOCAL.md`.
