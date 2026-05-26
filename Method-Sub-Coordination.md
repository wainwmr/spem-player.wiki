# Sub-method: Coordination preamble

Canonical reference for the coordination conventions every method file uses:
agent identity, capability probing, workspace-lock claim, live-step updates,
release on exit. Calling methods reference this file rather than repeating
the explanations inline.

This is a reference, not a runnable step. Methods invoke its mechanisms at
the points their own step list specifies.

## AGENT placeholder

Throughout method files, `<AGENT>` is a literal placeholder. Replace it with
the name of the agent running the method:

- `CLAUDE`
- `KIMI`
- `COPILOT`

The placeholder appears in lock-claim, lock-update, capability-probe, and
similar invocations. Agents that do not know their own name should stop and
ask before proceeding.

## Capability probe

To branch on agent capability rather than agent identity, use:

```console
python scripts/capability.py <AGENT> <key>
```

Exit codes:

- `0` — capability is true.
- `1` — capability is false. Unknown agents and unknown keys also exit 1;
  the matrix fails closed.
- `2` — matrix file is missing or unparseable.

Capability keys live in `tests-local/agent-capabilities.json`. Examples:
`has-vera`, `can-see-effort-level`, `can-see-context-usage`. Flip a value
in the JSON when a new capability becomes available; the calling method
picks it up on next probe.

Capability gating survives renames and the arrival of new agents. Methods
should prefer capability checks over agent-name checks wherever the
behaviour depends on what the agent can do, not who it is.

## Workspace lock claim

Methods that mutate workspace state claim the lock before the mutation and
release it after:

```console
python scripts/lock.py claim <AGENT> <branch> --method <method-name> --step "<n Title>" --interval 1 --timeout 590
```

Argument notes:

- `<branch>` — the branch the lock should be tied to. For methods that
  operate on `main` (sync, branch-tidy, rebase-parked) use `main`. For
  ticket work, the feature branch.
- `--method <method-name>` — the lock's `method` field; identifies what is
  holding the lock when another agent checks status.
- `--step "<n Title>"` — the lock's `step` field; quoted, prefixed with the
  step number. Drives the live-step display and the auto-yield logic.
- `--interval 1` — poll every 1s when contended.
- `--timeout 590` — wait up to 590s. The shell wrapping this call should be
  set to at least 600s so `lock.py` can print its clean timeout message
  before the shell kills the process.

On success the claim reports two deltas: the global delta since the last
release across all agents (the workspace-FREE-on-main invariant check) and
the agent's personal delta since its own last release (resume-point
check).

On timeout the claim removes its own queue entry rather than leaving a
ghost. Report to the user and ask before retrying.

### After an `err=True` on claim

If `lock.py claim` returns a non-zero exit with little or no output, you
cannot tell whether the claim was granted (and the message was lost to a
shell kill) or never granted at all. Always run:

```console
python scripts/lock.py status
```

If the holder is yourself, you have the lock; proceed and release normally.
If the holder is anyone else (or nothing), you do NOT have the lock; do
not mutate the workspace; re-claim cleanly first.

## Update step inside long lock windows

Inside long lock windows (work, redo-pr, publish, sync, sub-vera-gate,
rebase-parked, rebase-pr, create-copilot, revise-user-skill), the
**first action of every numbered step** is:

```console
python scripts/lock.py update <AGENT> --step "<n Title>"
```

Skipping this on a step that runs a long test or build (for example, a
3-minute `npm run ci`) stalls any queued peer for the entire build,
because the auto-yield only fires inside `update --step`. The peer
feels your skip as a multi-minute wait.

The call does three things at once:

- Updates the lock's `step` field so peer agents can read your live
  position.
- Triggers the auto-yield to queued peers when the queue is non-empty:
  stash-and-restore of tracked changes, release, re-claim under the same
  agent at the tail of the queue. From the holder's perspective the
  yield is transparent.
- Provides an audit-trail entry pairing the step label to the work that
  follows it.

With an empty queue this is an in-place rewrite — no observable yield,
but the step label still updates and the audit trail still gains an
entry, so the call is never wasted.

Only the lock-holder may call `update`; the script exits 1 if the lock
is not held by this agent.

## Release on exit

```console
python scripts/lock.py release
```

Idempotent. Safe to call even if this agent does not currently hold the
lock. Records the git state into `last_release` (most recent across all
agents) and `releases_by_agent[<AGENT>]` (per-agent resume reference).

The queue is not touched on release; queued peers detect the free lock on
their next poll.

## Lock-FREE-on-main between methods

At the end of each method: release the lock, checkout `main`. The next
method claims fresh. Two rules follow:

- **Release before chaining.** Skipping deadlocks the next method's
  claim — same agent on both sides, the new claim queues behind the
  holder, the holder waits forever for the new claim.
- **Claim before mutating.** Do not inherit the previous method's lock.
  Auto-yield covers step boundaries; methods handoff via release-then-claim.

`method-work.md` step 12 is the canonical example. The invariant is
convention-enforced; no script gates each write.

## Helper for scripts called under a caller-held lock

Scripts that may run either standalone or while their invoking agent
already holds the workspace lock (for example `scripts/update_wiki.py`,
`~/spem-tools/sync_tools.py`) should not call `claim` unconditionally —
that path deadlocks when the caller and the script are the same agent.
Use `lock.claim_or_reuse` from inside Python:

```python
from lock import claim_or_reuse

ok, should_release = claim_or_reuse(
    agent="CLAUDE", branch="main",
    path=Path("tests-local/agent-locks.json"),
    method="update_wiki.py", step="run",
)
if not ok:
    sys.exit(1)
try:
    do_work()
finally:
    if should_release:
        release(path)
```

If the caller is already the holder, `claim_or_reuse` returns
`(True, False)` immediately and the script must NOT release (the outer
holder owns the release). If the lock was free or held by a different
agent, the helper blocks via `claim` as normal and returns
`(True, True)` on success — the script is then responsible for the
release.

## Conventions methods are expected to follow

- **Claim late, release early, hold briefly.** Claim immediately before a
  workspace mutation; release immediately after. No method stops, pauses,
  or hands off while holding the lock.
- **One step, one topic.** Every step has a short title quoted in the
  lock's `step` field. A step that resists a one-line title is doing too
  much and should be split.
- **State lives in the world.** Methods re-derive position from git, the
  ticket, the PR, the lock file. Do not trust remembered state across
  compaction.
- **Capability over identity.** Prefer capability probes to agent-name
  branching wherever the behaviour depends on what the agent can do.

These are restatements of the Design Principles in `tests-local/ARCH.md`;
listed here for proximity to the coordination machinery they govern.
