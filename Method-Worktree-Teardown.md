# Method: Worktree Teardown

Safely remove a per-agent worktree without deleting shared junction targets.

## When to run

- An agent worktree is being retired or recreated.

## Safety

Junctions are the sharp edge. `rmdir` on a junction removes the link. `rmdir /s` on a junction can delete the target. Always use the two-step sequence below, and derive the link inventory first — the set has drifted before (the `spem-tools` junction and the `AGENTS-LOCAL.md` hardlink no longer exist, and a `.markdownlint-cli2.jsonc` symlink does), so a remembered list is not enough.

## Steps

This method is run by hand and rarely; it records no checkpoints (the
sub-doc-review pin, 2026-07-20).

### 1. Remove the shared-link junctions

From `~/Spem/`, list what is actually linked:

```text
dir /a:l spem-<agent>
```

Remove each `<JUNCTION>` entry (today: `probes`, `scripts`, `tests-local`,
`wiki`) with `rmdir`. Run these in **cmd.exe**, not Git Bash: `rmdir` works
in both, but `del` exists only in cmd.exe and backslashed paths mangle in
bash. The verified Git Bash equivalent is `rm spem-<agent>/probes` with no
`-r` (removes the link only, verified 2026-07-20).

```text
rmdir spem-<agent>\probes
rmdir spem-<agent>\scripts
rmdir spem-<agent>\tests-local
rmdir spem-<agent>\wiki
```

A `<SYMLINK>` file entry (today `.markdownlint-cli2.jsonc`) is safe to leave:
deleting a file symlink touches only the link, and `git worktree remove`
handles it.

### 2. Remove the worktree

```text
git worktree remove spem-<agent>
```

`git worktree remove` refuses on a dirty tree or untracked files. Check
`git -C spem-<agent> status --short` first; use `--force` only after
confirming nothing inside is wanted.

## Retiring an agent (vs recreating the worktree)

Recreation keeps every registered trace (the worktree returns with the same
identity). Retirement must clear the agent's live state first, or the estate
keeps reading a ghost as live (the mirror of
`runbook-add-worktree-agent.md`):

- stop its live processes (a headless worker's ACP adapter:
  `python ~/.local/bin/kimi_wake_launcher.py stop --agents <name>`)
- drain its jobs (`python scripts/op.py job list --to <NAME>` and `--from
  <NAME>`): cancel or fail in-flight rows — a `fresh` job for a dead agent
  blocks `job reset`
- clear its claims: `python scripts/op.py --agent <NAME> bughunt clear-stale`
  and `python scripts/op.py scrutinise clear-stale --agent <NAME>`; check
  `python ~/.local/bin/lock.py status`
- remove its capability-matrix entry
  (`~/.local/share/agents/capabilities.json`) — the roster, the dashboard,
  and wake routing all read it
- delete its wake markers: `~/.local/share/agents/wake/<NAME>*`
- for a panel agent: remove the extension clone
  (`~/.vscode/extensions/<name>.<name>-code-*`) and its `extensions.json`
  entry, the host settings overrides (`<name>.workDirOverride`,
  `<name>.executablePath`), and its `Refresh-Clone` line in
  `spem-launch.ps1` — or the next launch re-creates the clone
- check its open PRs and parked branches; retire or hand them off first

History (session logs, the step-log, the boot watermark, Matt's telemetry
history) is safe to keep: it is inert once the matrix entry is gone.

## Verification

```text
git worktree list
```

Confirm the worktree no longer appears.
