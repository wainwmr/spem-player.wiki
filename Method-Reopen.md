```text
reopen <NNN>
```

Return to a feature branch that was paused mid-session (typically after a Vera
assessment in `method-work.md` or `method-redo-pr.md`). Claims the workspace
lock, checks out the branch, and reports state so the user or agent can proceed
directly to `publish NNN`.

## Steps

1. Preflight.

   ```console
   git status --short
   ```

   If dirty, stop. Ask the user whether to stash, commit, or abort before
   claiming the lock.

2. Claim the workspace lock.

   ```console
   python scripts/lock.py claim <AGENT> andrew/<NNN>-* reopen
   ```

   Replace `<AGENT>` with your agent name (CLAUDE, KIMI, or COPILOT). If the
   glob matches more than one branch, ask the user which one before claiming.
   If the claim fails (exit 1): run `workspace status`, report who holds it,
   and do not proceed.

3. Check out the branch.

   Expand the glob `andrew/<NNN>-*` to the exact branch name, or read it from
   `VERA-NNN.md` if present on the branch. Then:

   ```console
   git checkout <branch-name>
   ```

   If the checkout fails (branch not found): release the lock and report to the
   user.

   ```console
   python scripts/lock.py release

4. Report state.

   - Run `git log --oneline -3` and show the top commits.
   - Run `git status --short` to confirm the working tree is clean.
   - Confirm: branch checked out, lock held by this agent.
   - If the top commit message starts with `WIP:`: flag it to the user. It
     must be amended or replaced with a proper commit message before calling
     publish.
   - Remind: call `publish NNN` to proceed, or make manual changes first.
