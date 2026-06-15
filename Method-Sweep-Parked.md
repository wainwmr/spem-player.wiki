# Method: Sweep parked

```text
sweep-parked [--dry-run]
```

When Mark's Review column is empty, pick one parked, non-stopped ticket, rebase
it onto current `origin/main`, and hand it to `publish`. This is the
single-item counterpart to `publish-queue`: run it when the queue drains,
rather than planning a full sweep.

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

If the JSON output has `"action": "bail"` because Review is not empty, bail
quietly. If it reports `"action": "error"`, stop and report the reason.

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

## Enabling autonomous mode (TELE loop)

`sweep-parked` can run unattended: a 60s Task Scheduler job (Argus,
`scripts/sweep_detect.py`, via `scripts/argus_tick.cmd`) raises the flag, and
TELE polls it. It is **off by default**, gated by one switch: the presence of
`~/.tele-sweep-on` (fail-safe off; see `tests-local/ARCH.md` § Background
components).

**Turn on** (create the switch, then arm TELE's loop):

```console
touch ~/.tele-sweep-on
```

Then, in TELE, start the loop (one pasteable instruction):

```text
/loop 60s If ~/.tele-sweep-on is gone, stop the loop. Otherwise touch
~/.local/share/agents/sweep-heartbeat, then read
~/.local/share/agents/sweep-due.json: if "due" is false do nothing; if true,
run the sweep-parked method repeatedly until it bails (Review at its WIP limit
or nothing parked), and after each PR opens post a one-line
"new PR for review #NNN" to the Telegram group.
```

**Turn off:**

```console
rm ~/.tele-sweep-on
```

Argus stops detecting and TELE's loop exits within one tick; TELE keeps
answering Telegram.

**Restart note:** the `/loop` is session-bound and does not survive a TELE
restart, so re-arm it after a restart (auto-resume on boot is deferred to
Item #444). The heartbeat file lets "switch on but heartbeat stale" be spotted
as a dropped loop.
