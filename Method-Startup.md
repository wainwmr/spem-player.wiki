# Method: Startup

```text
startup
```text

Run project-specific startup checks for the Spem Player project.

## Steps

1. Run `python scripts/board_maintenance.py`.

   - If schema changes are detected, pause and offer to update scripts and documentation before proceeding.

2. Run `python scripts/sync_upstream.py`.

   - Fetch upstream and origin.
   - Report time elapsed since Mark's last commit on `upstream/dev`.
   - If the rebase produced conflicts, report them and stop.

3. Check git state concisely.

   - `git status --short` for uncommitted changes.
   - `git log --oneline main..upstream/dev` for upstream commits not yet rebased.
   - `git log --oneline origin/main..main` for local commits not yet pushed.
   - `gh pr list --repo wainwmr/spem-player --state open` for open PRs.

4. Delegate board intelligence to `tests-local/method-board.md`.

5. Do not auto-assess, auto-specify, or auto-work on tickets without explicit user instruction.
