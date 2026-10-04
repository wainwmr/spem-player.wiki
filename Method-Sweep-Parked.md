# Method: Sweep parked

```text
sweep-parked [--dry-run]
```

When Mark's merge queue (open PRs to `main`, dependabot's included) has room
below the WIP limit, pick one parked, non-stopped, non-blocked ticket (selection skips any candidate whose ticket has an OPEN blocker, native blockedBy, #633), rebase it onto current
`origin/main`, and hand it to `publish`. This is the single-item counterpart to
`publish-queue`: run it when the queue drains, rather than planning a full sweep.

While usage is throttled (Item #646), selection narrows to **High** parked
tickets only; Low stays parked until the throttle clears (Argus then wakes the
sweep on the throttle->OFF edge). With no High parked the script bails with
`usage throttled: only High publishes; no High parked`.

The script `scripts/sweep_parked_helper.py` does the board read, candidate selection,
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

### 2. Verify Review is below the WIP limit

Run the helper in report-only mode:

```console
python scripts/sweep_parked_helper.py --dry-run
```

If the JSON output has `"action": "bail"`, bail quietly: either the merge queue
is already at the WIP limit, or nothing is parked to sweep. If it reports
`"action": "error"`, stop and report the reason. (Turning the switch off is
`publish-merge`'s job: it removes `~/.tele-sweep-on` when the chained publish
unparks the last parked ticket, so there is nothing to do here.)

```console
python ~/.local/bin/lock.py update <AGENT> --method sweep-parked --from-step "1 Pre-flight" --to-step "2 Verify Review is below the WIP limit"
```

### 3. Claim and rebase one candidate

Claim the workspace for the sweep. The exact branch is selected by the script,
so the lock branch is the method name:

```console
python ~/.local/bin/lock.py claim <AGENT> sweep-parked --method sweep-parked --step "3 Rebase candidate" --interval 1 --timeout 290
```

Run the helper for real:

```console
python scripts/sweep_parked_helper.py
```

Exit codes:

- `0` with `"action": "rebased"` — the branch is current; proceed to step 4.
- `0` with `"action": "bail"` — no candidate or Review at the WIP limit; release the
  lock and bail.

- `1` with `"action": "stopped"` — the rebase conflicted. A conflict here is
  expected, not a failure: the parked branch has drifted from `origin/main`
  and needs a manual rebase. You do not resolve it now. The script has
  already (a) added the `conflict` label, so the next `sweep-parked` run skips
  this ticket instead of re-attempting a rebase that will keep conflicting,
  and (b) returned the worktree to detached `origin/main`. Release the lock
  and exit gracefully through step 4 (no-op) and step 5 (report). The next
  invocation picks up a different parked ticket; this one waits for a human
  to rebase it (`rebase-parked`).

- `2` with `"action": "error"` — an unexpected problem. Release the lock,
  report, and ask.

Release the lock before chaining `publish`:

```console
python ~/.local/bin/lock.py release
```

#### Re-validate the rebased branch. A clean rebase is NOT a working branch

**Run the check gate now, before the branch goes anywhere near Mark**, on the
rebased tip and lock-free:

```console
pnpm --filter @spem/pwa check
pnpm test
```

**Why, and do not skip it.** A rebase detects clashing *text*. It cannot know that
the branch's own new rule makes a file that landed on main afterwards illegal. On
2026-07-13 PR #808 added an ESLint rule banning direct `@playwright/test` imports;
`splitter-cursor.spec.ts` arrived on main from PR #743 six days after that branch
was written; the unpark rebased cleanly, with no conflict of any kind; and the
branch's own rule then failed a file it had never seen. **Mark saw the red CI
before we did.** `work` runs this gate, and the rebase is precisely what
invalidates its result.

**If the gate fails, the branch does not go to Mark, and the ticket is not
touched.** The ticket is not wrong; the branch went stale, mechanically. So:

- Do **not** open a PR, and do **not** run `redo-pr`. Reworking the ticket is for
  when Mark rejects the work, never for our own drift.
- Set the **`stale-gate`** label
  (`python scripts/op.py issue-label <NNN> --repo wainwmr/spem-player --add "stale-gate"`)
  and record what actually failed in a ticket comment. **Not `conflict`**: the
  self-heal pass in `rebase_all_parked.py` clears `conflict` from any branch that
  now rebases clean, and a branch that fails this gate rebases clean *by
  definition*, so the flag would be wiped on the next merge wake and the branch
  would loop through the sweep forever, telling nobody.
- Leave the branch parked, and take the next candidate.

The usual remedy is a small repair on the branch by whoever unparks it: #808's was
one line and two minutes.

**Do not record the step-3 checkpoint until the gate has passed** (or until a
failing branch has been labelled, commented, and left parked). The checkpoint
asserts the re-validation happened.

```console
python ~/.local/bin/lock.py update <AGENT> --method sweep-parked --from-step "2 Verify Review is below the WIP limit" --to-step "3 Rebase candidate"
```

### 4. Publish

**One-time, until Item #1004 is closed: try the scripted publisher first.**
`scripts/sweep_publish.py` performs this step's clean case end to end. It is
built, tested and deliberately unwired, and its live test is owed here, where
the wake has already put an agent in front of it. Run the dry-run and read the
plan:

```console
python scripts/sweep_publish.py
```

On a bail, record the reason and fall through to the manual publish below. On a
planned publish, run it once, watched:

```console
python scripts/sweep_publish.py --execute
```

Then inspect what it did: the PR, the board move, the spine label, the park-item
close and the group notify. If every one is correct, replace this paragraph and
the manual chain below with the `--execute` call, update `tests-local/ARCH.md`
§ Autonomous park-sweep to record that the scripted publish is the live path,
and close Item #1004. If anything is wrong, record it on Item #1004 and fall
back to the manual publish.

If step 3 rebased cleanly, chain `publish` for the rebased branch:

Hand to `method-publish.md` for the rebased branch:

```text
publish <branch>
```

`publish` manages its own lock claims, runs the Vera gate when warranted, and
pauses for UI sign-off if required.

If step 3 stopped on a conflict (or there was no candidate), this step is a
no-op: `conflict` is already set and there is nothing to publish. Record the
step-4 checkpoint either way, so step 5 stays reachable.

```console
python ~/.local/bin/lock.py update <AGENT> --method sweep-parked --from-step "3 Rebase candidate" --to-step "4 Publish"
```

### 5. Confirm at rest and report

Confirm you are detached at `origin/main`:

```console
git rev-parse --abbrev-ref HEAD   # must print HEAD
```

The script repoints after a conflict and `publish` ends at rest, so this
should already hold. If it does not, run:

```console
git checkout --detach origin/main
```

Then summarise to the user:

- Whether Review was below the WIP limit.
- Which parked ticket was selected.
- Rebase outcome (clean or `conflict` added).
- `publish` outcome (PR opened, parked again, or handed off to Vera).

```console
python ~/.local/bin/lock.py update <AGENT> --method sweep-parked --from-step "4 Publish" --to-step "5 Confirm at rest and report"
```

## Error handling

- **Dirty workspace or not at rest at step 1:** stop and ask.
- **Script exits 2:** release the lock and report the underlying error; do not
  add `conflict` yourself.

- **Rebase conflict:** a resolved outcome, not a method failure; see step 3's
  stopped path.

- **`publish` parks the branch again:** normal; the branch will be reconsidered
  on the next drain-to-zero event.

## Enabling autonomous mode (TELE)

**Product-hold gate (Andrew and Mark, 27 September 2026):** the Spem
product and its automatic park-sweep are held. Keep `spem-argus-sweep`
disabled and `~/.tele-sweep-on` absent while the hold applies. The
enabling steps below are retained for a later agreed restart; do not
execute them during the hold. A product restart needs Andrew and Mark's
decision before these instructions become active again.

`sweep-parked` can run unattended: a 1-minute Task Scheduler job (Argus,
`scripts/sweep_detect.py`, via `scripts/argus_tick.cmd`) checks the board and, on
a false->true edge (a drain that newly makes a sweep due), bumps a monotonic
counter in the trigger file `~/.local/share/agents/sweep-trigger`. TELE wakes on
a change to that counter (its content, not the file's mtime) rather than
polling. It is **off by default**, gated by one switch: the presence of
`~/.tele-sweep-on` (fail-safe off).

**Turn on.** Normally automatic: `publish-park` runs `touch ~/.tele-sweep-on`
whenever it parks a branch, so the switch comes on the moment there is parked
work. To arm it by hand (for example a one-off sweep):

```console
touch ~/.tele-sweep-on
```

Then, in TELE, arm a **Monitor** on the trigger file rather than a polling
`/loop` (the poll erodes context even on idle ticks; #562). It is always-on and
wakes only when the counter changes (a PR-merge or a due-edge), so idle cost is
near zero:

```text
Arm an ALWAYS-ON Monitor watching ~/.local/share/agents/sweep-trigger
for a change in its integer counter (its content, not its mtime, #602). Arm it
with the maximum deadline (timeout_ms 1800000, thirty minutes) and arm it again
on each expiry notice: since Claude Code 2.1.271 a Monitor ends at its deadline,
so always-on means re-armed, and the generation token below makes the re-arm
safe. The loop does NOT exit when ~/.tele-sweep-on goes -- the flag
only gates whether a wake ACTS, not whether the Monitor lives. (That is what lets
one flag double as on/off and as rebase-parked's pause: once armed, the Monitor
outlives a pause, so a pause never leaves the flag on with no Monitor.) Make the Monitor singleton-safe with the #1137
generation token (the same mechanism as method-boot step 16's wake Monitor), keyed
on ~/.local/share/agents/sweep-trigger.monitor.gen: arming bumps it via
`wake_marker.py bump-gen`, and the loop exits once a newer gen has armed, so a
re-arm makes the older sweep Monitor self-terminate (pid-free, no kill-by-pid
stacking). Read the counter (e.g. `cat`), keep the baseline
current, and skip any tick whose read comes back empty rather than treating
it as a value: a failed read scored as `0` fires a false wake and corrupts
the baseline, and here a false wake runs a force-pushing rebase pass
(`method-boot.md` step 16 carries the same guard and the 2026-08-11 case).
On a genuine increase, check ~/.tele-sweep-on first. If it is ABSENT, do
nothing this wake (stay alive, baseline updated): no rebase, no unblock scan, no
sweep. If it is PRESENT, do the three steps below in order.
FIRST, claim the workspace lock and run
`python scripts/rebase_review_prs.py --execute` (it force-pushes origin
branches, the mutation class the lock guards; release the lock when the pass
returns) so surviving open Review PRs
that went BEHIND on the merge are rebased before Mark next looks (Item #1346
Part 3, Andrew's after-EVERY-merge ruling; the helper skips a PR he is
actively reviewing and bails to the agent on a conflict or a red gate).
SECOND, run `python
scripts/publish_hold_actions.py unblock-scan` (Item #1354): for each held
ticket it reports ready (all blockers closed, high first then board order),
check queue room FIRST (the WIP and throttle reads are cheap) and only then
invoke `publish` on it, so a fresh Vera gate is never spent on a ticket that
immediately parks; this unblock loop runs BEFORE the park-sweep on the same
wake, because held tickets were deliberately sequenced behind their merged
blocker. THIRD, (a) run `python
scripts/rebase_all_parked.py` to re-freshen every parked branch's local copy, then
(b) read sweep-due.json and, if `due` is true, run the sweep-parked method
repeatedly until it bails (merge queue at its WIP limit, or nothing parked),
posting a one-line "new PR for review #NNN" to the Telegram group after each PR
opens. Keep a long fallback cron (e.g. hourly) in case an edge is missed.
```

**Boot-arm (auto-resume).** On TELE boot, check `~/.tele-sweep-on` first.

- **Absent**: do nothing. Do not arm the Monitor and do not run any pass. With
  the switch off, Argus never writes the trigger file, so the Monitor could not
  fire.
- **Present**: arm the always-on Monitor above. Then, under a workspace-lock
  claim (the pass force-pushes origin branches), run a
  `python scripts/rebase_review_prs.py --execute` pass (a merge may have landed
  while TELE was down, leaving a Review PR behind; release the lock when it
  returns) and a `python scripts/publish_hold_actions.py unblock-scan` pass (a
  blocker may have closed while TELE was down; same room-check-then-publish
  drill as the wake). Then run the catch-up: a `rebase_all_parked.py` pass,
  then read `~/.local/share/agents/sweep-due.json` and sweep if `due` (TELE may
  have been down when the edge fired).

**Turn off.** Normally automatic: `publish-merge` removes the switch when it
unparks the last parked ticket (no `parked` tickets remain). A *stopped* parked
ticket still counts, so the switch stays on while one waits (its hold may be
lifted later, and the ticket would then want actioning). To force it off by hand:

```console
rm ~/.tele-sweep-on
```

Argus stops touching the trigger; the always-on Monitor stays alive but its wakes
no longer act (the flag gates action). TELE keeps answering Telegram.

**Restart note:** the Monitor is session-bound. While the switch is on, the
boot-arm above re-arms it (and runs the catch-up) on every TELE boot, so no
manual re-arming is needed. If TELE booted with the switch off and it comes on
later in the session, arm the Monitor then, as **Turn on** says. Argus's liveness is the freshness of
sweep-due.json, which it rewrites every tick: while the switch is on, a
sweep-due.json older than ~2 minutes means Argus has stopped.
