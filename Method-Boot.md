# Method: Boot

```text
boot
```text

Run session startup checks.

## Scope

This method covers global, cross-project checks. Project-specific startup is delegated to the project's own method file (typically `tests-local/method-startup.md`).

## Steps

1. Check for your agent's handover file in `temp/`:
   Kimi → `temp/HANDOVER-KIMI.md`, Claude Code → `temp/HANDOVER-CLAUDE.md`,
   Copilot → `temp/HANDOVER-COPILOT.md`.

   - If it exists, read it to rebuild context from the previous session.
   - Delete it after reading. The new session will create a fresh handover file.

2. Read all project documentation **in full, not as a reference**.

   - `AGENTS.md`
   - `AGENTS-LOCAL.md`
   - Any active plans that relate to this project

3. Confirm which skills are loaded.

   - Report that user, dev-coach (Bob), and ai-coach (Clive) are loaded.
   - If any are missing, report this as a problem.

4. Check for configured MCP servers.

   - Report which servers are installed.
   - Give a one-line summary of what each does.

5. Check stored credentials for external services.

   - On Windows: query the Windows Credential Manager via `git credential fill`.
   - Report what tokens are available (e.g. GitHub PAT for which user).

6. Check whether the workspace is a git repo.

   - Report repo name and current branch.

7. Training check.

   - Read `~/.kimi/skills/training/active_theme`.
   - Read that theme's `progress.md`.
   - Identify the next `not_started` or `introduced` topic.
   - Offer a 3--5 minute micro-lesson.
   - If the user says "skip", "not today", or similar, respect that.
   - If all topics are `practised` or `mastered`, suggest switching theme or a review.

8. Delegate project-specific startup.

   - If you are Kimi, then run the startup method defined in the project's `AGENTS-LOCAL.md` (typically `tests-local/method-startup.md`). If you are Copilot, then skip this step. If you are something else, please introduce yourself!

9. Report briefly.

   - Summarise findings in one or two sentences per check.
   - Expand only if something requires attention.
