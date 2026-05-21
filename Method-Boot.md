# Method: Boot

```text
boot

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

   - If it exists: read it, then delete it. The new session will create a fresh one.
   - If it does not exist: check spem-tools git for a committed version:
     - `git -C C:/Users/Andrew/spem-tools log --oneline -1 -- spem/temp/HANDOVER-<AGENT>.md`
     - If a commit is found, read it with:
       `git -C C:/Users/Andrew/spem-tools show HEAD:spem/temp/HANDOVER-<AGENT>.md`
     - Read the timestamp from the file header. If it is more than 3 days old,
       note: "Handover is X days old — context may be stale." Then proceed.
     - Do not delete (it lives in git, not as a local file).
   - If no committed version exists either, proceed without handover context.

8. Check for a stale workspace lock.

   Run `python scripts/lock.py status` from the Spem project root.

   - If the script does not exist (not in a Spem session): skip.
   - If `FREE`: no action needed.
   - If `HELD`: report who holds it, on which branch, and since when. Do **not**
     auto-release. Tell the user: "Workspace held by `<AGENT>` (`<op>` on
     `<branch>`) since `<timestamp>`. If no agent is actively working, run
     `release workspace` to clear it."
