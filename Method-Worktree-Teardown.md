# Method: Worktree Teardown

Safely remove a per-agent worktree without deleting shared junction targets.

## When to run

- An agent worktree is being retired or recreated.
- A home branch is being discarded.

## Safety

Junctions are the sharp edge. `rmdir` on a junction removes the link. `rmdir /s` on a junction can delete the target. Always use the two-step sequence below.

## Steps

### 1. Remove junctions and hardlink

From `~/Spem/`:

```text
rmdir spem-<agent>\tests-local
rmdir spem-<agent>\scripts
rmdir spem-<agent>\wiki
rmdir spem-<agent>\probes
rmdir spem-<agent>\spem-tools
del spem-<agent>\AGENTS-LOCAL.md
```

### 2. Remove the worktree

```text
git worktree remove spem-<agent>
```

### 3. Discard the home branch (optional)

```text
git branch -D <agent>
```

## Verification

```text
git worktree list
```

Confirm the worktree no longer appears.
