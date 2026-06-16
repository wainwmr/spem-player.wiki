# Method: Sweep parked

```text
sweep-parked [--dry-run]
```

When Mark's merge queue (open PRs to `main`, dependabot's included) has room
below the WIP limit, pick one parked, non-stopped ticket, rebase it onto current
`origin/main`, and hand it to `publish`. This is the single-item counterpart to
`publish-queue`: run it when the queue drains, rather than planning a full sweep.

The script `scripts/sweep_parked.py` does the board read, candidate selection,
and rebase attempt. The method owns the lock, interprets the script's JSON
output, and chains `publish` on success.

## Steps

### 1. Pre-flight

- Check the workspace:

  ```console
  git status --short
  git rev-parse --abbrev-ref HEAD   # must print HEAD (detached at origin/main)
  git fetch origin
  ```

  If the tree is dirty or not at the detached rest point, stop and ask.

- Check the lock:

  ```console
  python ~/.local/bin/lock.py status
  ```

  If a peer holds the lock, wait.

```console
python ~/.local/bin/lock.py update <AGENT> --method sweep-parked --step "1 Pre-flight"
```

### 2. Verify Review is empty

Run the helper in report-only mode:

```console
python scripts/sweep_parked.py --dry-run
```

If the JSON output has `"action": "bail"`, bail quietly — either the merge queue
is already at the WIP limit, or nothing is parked to sweep. If it reports
`"action": "error"`, stop and report the reason.

**Turn the sweep off when the park has drained.** Every result carries
`parked_remaining` (all `pr park` tickets, stopped ones included). On a bail, if
`parked_remaining` is `0` the park is empty, so `rm ~/.tele-sweep-on` to switch
the sweep off (local, no lock). If it is above `0` (for example only a stopped
ticket is left), leave the switch on — its hold may be lifted later and the
ticket would then want actioning.

```console
python ~/.local/bin/lock.py update <AGENT> --method sweep-parked --from-step "1 Pre-flight" --to-step "2 Verify Review is empty"
```

### 3. Claim and rebase one candidate

Claim the workspace for the sweep. The exact branch is selected by the script,
so the lock branch is the method name:

```console
python ~/.local/bin/lock.py claim <AGENT> sweep-parked --method sweep-parked --step "3 Rebase candidate" --interval 1 --timeout 290
```

Run the helper for real:

```console
python scripts/sweep_parked.py
```

Exit codes:

- `0` with `"action": "rebased"` — the branch is current; proceed to step 4.
- `0` with `"action": "bail"` — no candidate or Review not empty; release the
  lock and bail.

- `1` with `"action": "stopped"` — the rebase conflicted; the script has
  already added the `stop!` label. Release the lock, report the ticket, and
  bail.

- `2` with `"action": "error"` — an unexpected problem. Release the lock,
  report, and ask.

Release the lock before chaining `publish`:

```console
python ~/.local/bin/lock.py release
```

```console
python ~/.local/bin/lock.py update <AGENT> --method sweep-parked --from-step "2 Verify Review is empty" --to-step "3 Rebase candidate"
```

### 4. Publish

Chain `publish` for the rebased branch:

```console
publish <branch>
```

`publish` manages its own lock claims, runs the Vera gate when warranted, and
pauses for UI sign-off if required.

```console
python ~/.local/bin/lock.py update <AGENT> --method sweep-parked --from-step "3 Rebase candidate" --to-step "4 Publish"
```

### 5. Report

Summarise to the user:

- Whether Review was empty.
- Which parked ticket was selected.
- Rebase outcome (clean or `stop!` added).
- `publish` outcome (PR opened, parked again, or handed off to Vera).

```console
python ~/.local/bin/lock.py update <AGENT> --method sweep-parked --from-step "4 Publish" --to-step "5 Report"
```

## Error handling

- **Dirty workspace or not at rest at step 1:** stop and ask.
- **Script exits 2:** release the lock and report the underlying error; do not
  add `stop!` yourself.

- **Rebase conflict:** the script adds `stop!` and exits 1. Treat this as a
  resolved outcome, not a method failure.

- **`publish` parks the branch again:** normal; the branch will be reconsidered
  on the next drain-to-zero event.

## Enabling autonomous mode (TELE)

`sweep-parked` can run unattended: a 1-minute Task Scheduler job (Argus,
`scripts/sweep_detect.py`, via `scripts/argus_tick.cmd`) checks the board and, on
a false->true edge (a drain that newly makes a sweep due), touches the trigger
file `~/.local/share/agents/sweep-trigger`. TELE wakes on that file rather than
polling. It is **off by default**, gated by one switch: the presence of
`~/.tele-sweep-on` (fail-safe off; see `tests-local/ARCH.md` § Background
components).

**Turn on.** Normally automatic: `publish-park` runs `touch ~/.tele-sweep-on`
whenever it parks a branch, so the switch comes on the moment there is parked
work. To arm it by hand (for example a one-off sweep):

```console
touch ~/.tele-sweep-on
```

Then, in TELE, arm a **Monitor** on the trigger file rather than a polling
`/loop` (the poll erodes context even on idle ticks; #562). It fires only on the
false->true edge, so idle cost is near zero:

```text
Arm a persistent Monitor watching ~/.local/share/agents/sweep-trigger for an
mtime change. On change: if ~/.tele-sweep-on is gone, stop; otherwise touch
~/.local/share/agents/sweep-heartbeat, then run the sweep-parked method
repeatedly until it bails (the merge queue at its WIP limit, or nothing parked),
posting a one-line "new PR for review #NNN" to the Telegram group after each PR
opens. Per step 2, when a bail reports `parked_remaining: 0` the loop removes the
switch (the park has drained) and stops on its own. Then re-arm. Keep a long
fallback cron (e.g. hourly) in case an edge is missed.
```

**Boot-arm (auto-resume).** On TELE boot, arm the Monitor as above AND
immediately read `~/.local/share/agents/sweep-due.json`: if `due` is true, sweep
now rather than waiting for the next edge (TELE may have been down when the edge
fired).

**Turn off.** Normally automatic: the sweep removes the switch (step 2) once
**no** parked tickets remain on the board. A *stopped* parked ticket still counts,
so the switch stays on while one waits (its hold may be lifted later, and the
ticket would then want actioning). To force it off by hand:

```console
rm ~/.tele-sweep-on
```

Argus stops touching the trigger and the next Monitor fire (or fallback cron)
exits; TELE keeps answering Telegram.

**Restart note:** the Monitor is session-bound, but the boot-arm above re-arms
it (and sweeps if already due) on every TELE boot, so no manual re-arming is
needed. The heartbeat file lets "switch on but heartbeat stale" be spotted as a
dropped wake.
