# Method: Boot

```text
boot
```

Run session startup checks.

## Scope

This method covers global, cross-project checks.

## Steps

1. Read all project documentation **in full, not as a reference**.

   - `AGENTS.md`
   - `AGENTS-LOCAL.md`
   - Any active plans that relate to this project

2. Read skills in full.

   - `~/.kimi/skills/user/SKILL.md`
   - `~/.kimi/skills/dev-coach/SKILL.md` (Bob)
   - `~/.kimi/skills/ai-coach/SKILL.md` (Clive)

3. Check for configured MCP servers.

   - Report which servers are installed.
   - Give a one-line summary of what each does.

4. Check stored credentials for external services.

   - On Windows: query the Windows Credential Manager via `git credential fill`.
   - Report what tokens are available (e.g. GitHub PAT for which user).

5. Check whether the workspace is a git repo.

   - Report repo name and current branch.

6. Report briefly.

   - Summarise findings in one or two sentences per check.
   - Expand only if something requires attention.

7. Check for your agent's handover file in `temp/`:
   Kimi → `temp/HANDOVER-KIMI.md`, Claude → `temp/HANDOVER-CLAUDE.md`,
   Copilot → `temp/HANDOVER-COPILOT.md`.

   - If it exists, read it to rebuild context from the previous session.
   - Delete it after reading. The new session will create a fresh handover file.
