```text
metawork <item-number>
```

Implement a Workbench **Local** item — work whose edits land in **shared local
tooling**: `scripts/`, `tests-local/` method files, `AGENTS-LOCAL.md`, `ARCH.md`,
wiki-native pages, `~/.local/bin/`. This is the local-tooling counterpart of
`work`; use it when the user says "build / implement item #NNN" and the item is
Local, not a board ticket.

**Building a method step? Consider the subagent offload.** When the step you
wire does a large read or wide fan-out that returns a small structured result,
prescribe a (haiku) subagent at the spawn point rather than leaving the work in
the main window. See `AGENTS-LOCAL.md` § Using subagents; the #458/#459/#460
builds are the worked examples.

**The lock model is the inverse of `work`'s, and that inversion is the whole
point.** `work` holds **no** lock because a feature branch is isolated — your
edits collide with no peer. metawork's edits are to a **single shared copy
symlinked into every worktree**, so they *are* lock-guarded state. The
discipline that keeps that safe is **short holds, never a held-open task**:

- **All reading, designing and drafting is LOCK-FREE.** Do not claim the lock to
  "start" the item. The expensive part — reading the files, working out the
  change, composing the edits — happens with no lock held, however long it takes.

- **The lock appears only inside a single apply-shared call.** Draft
  lock-free, apply, test lock-free, draft the next edit, apply; a hold
  longer than a few seconds is the method being misread. Each shared-file
  edit goes through `op.py apply-shared`, which claims, validates all
  anchors before writing, then writes each file and releases. An I/O error
  can leave a prefix changed; the result names those files for repair
  (Item #455/#401). A non-file shared mutation (a
  push, a board move) uses a **short claim-late / release-early** around that one
  mutation, nothing more.

- **If a peer queues while you are still thinking, you are already hogging** —
  that is the failure metawork exists to prevent (see `AGENTS-LOCAL.md` § Queue
  pressure tiers). "Wrap up reasonably" is the wrong instinct; you are lock-free
  already, so there is nothing to wrap up — keep designing, and the write burst
  is the only thing the peer ever waits on.

Do **not** `lock.py claim ... --method metawork` to bracket the task. metawork
never holds a task-length lock. If you find yourself holding the lock while
reading or thinking, release it now.

`metawork` is a long method; jot progress to your handover as you go.

**Every numbered step ends with a lockless checkpoint** (T18); `--method
metawork` is required because no lock is held:

```console
python ~/.local/bin/lock.py update <AGENT> --method metawork --from-step "<n-1 Title>" --to-step "<n Title>"
```

The opening step (1) uses the re-init form (`--step "1 Pre-flight"`, no
`--from-step`). On failure, do not checkpoint — fix and re-run the step.

**Load ARCH (system-touching method).** Boot no longer loads `tests-local/ARCH.md`; the system-touching methods load it themselves. Read it in full before the steps below. Exception: when metawork wraps a method that states its own ARCH policy (for example `restructure-architecture`'s "No ARCH load" line), the inner method's policy wins — it knows its own subject matter.

## Steps

### 1. Pre-flight

- Identify what tracks the work. Usually a discrete **Workbench Local item**:
  read it in full (`python scripts/workbench.py show <NNN>`, or
  `op.py --agent <AGENT> perseus workbench-items`) and confirm it is Local. When
  the work is one phase of a multi-phase **epic**, or is otherwise dispatched
  with **no discrete item**, there is nothing to `show` or later `close` —
  confirm the work-**class** instead. Either way the gate is the same: the work
  must **edit local tooling**. If it is a board ticket or edits
  tracked Spem source (`src/`, `doc/`, `.github/`, `package.json`), stop — that
  is `work`, not metawork.

- `git status --short` clean; detached at `origin/main`. No lock is held for
  reading, designing or drafting. Locks appear only inside short write bursts
  (`apply-shared` and new-file writes in step 4; the wiki sync and tooling backup
  in step 7).

```console
python ~/.local/bin/lock.py update <AGENT> --method metawork --step "1 Pre-flight"
```

### 2. Read and design (lock-free)

Read every file the change will touch and the context around it: the method
files, scripts, `ARCH.md`, `AGENTS-LOCAL.md`, related items, refactor reports.
Design the change. **Hold no lock** — this is the bulk of the work and the part
that must never sit inside a lock window.

```console
python ~/.local/bin/lock.py update <AGENT> --method metawork --from-step "1 Pre-flight" --to-step "2 Read and design"
```

### 3. Consult the personas (lock-free)

Bring in the stewards the change needs, in first person, before drafting the
final wording: **Bob** on testing approach for any script; **Aggie** for
`AGENTS-LOCAL` placement/consistency, **Archie** for `ARCH`, **Clive** for the
wording of any agent-instruction file (the steward fronts and brings Clive in —
`AGENTS-LOCAL.md` "Wording changes … require Clive"). Translate their reads into
the concrete edits.

```console
python ~/.local/bin/lock.py update <AGENT> --method metawork --from-step "2 Read and design" --to-step "3 Consult personas"
```

### 4. Write via apply-shared bursts

Draft the edits as anchored `old -> new` pairs into a JSON `--edits-file`
(lock-free), then apply each set with one self-releasing call:

```console
python scripts/op.py --agent <AGENT> apply-shared --edits-file temp/<edits>.json
```

Each call is a sub-second locked write; a moved anchor aborts with nothing
written (re-draft and retry). Batch related edits into one call; multiple edits
to the same file compose sequentially against the evolving buffer, so
multi-same-file sets are supported. **TDD against shared files:** apply
  the test via apply-shared, run pytest lock-free (watch red), apply the
  implementation via apply-shared, run pytest lock-free (watch green); the
  hold is never wider than one write. Never hold the lock across calls. For a
**new** file, create it under a short claim-late / release-early, then commit it
from its real home in step 7: `sync_tools.py` commits changes in `scripts/`,
`tests-local/`, `AGENTS-LOCAL.md`, `ARCH.md` and `~/.local/bin/` to
`spem-tools`; commit wiki-native pages directly inside the `wiki/` repository.
For a **non-file** shared mutation (a push, a board move), use a short
claim-late / release-early around that one mutation. Do **not** claim once and
hold across several writes.

**An `apply-shared` call is a write, not a checkpoint.** It records no T18 step
state; its lock claim/release is the write, not the bell. Ring the step-4
checkpoint once, after the last burst and before any step-5 work. Do not ring it
per burst, and do not read a burst's claim as the checkpoint.

```console
python ~/.local/bin/lock.py update <AGENT> --method metawork --from-step "3 Consult personas" --to-step "4 Write via apply-shared"
```

### 5. Test

Run the relevant checks lock-free: `pytest` for any script
(`cd scripts && python -m pytest -q` and/or the `~/.local/bin` suite), plus the
method's own validation (e.g. `validate_refactor_report.py`, a `--dry-run`). Fix
and re-run until green before checkpointing.

```console
python ~/.local/bin/lock.py update <AGENT> --method metawork --from-step "4 Write via apply-shared" --to-step "5 Test"
```

### 6. Review edits

Review the diff for unintended changes and check each edited file for clear
formatting. Re-apply any fix through `apply-shared`, not a hand-edit.

```console
python ~/.local/bin/lock.py update <AGENT> --method metawork --from-step "5 Test" --to-step "6 Review edits"
```

### 7. Sync

If method files changed, run `python scripts/update_wiki.py --agent <AGENT>` (bare — never piped
through `tail`/`grep`, #457). Then back up the tooling:
`python ~/Spem/spem-tools/sync_tools.py --auto-commit --agent <AGENT>` (bare).
Both claim their own short locks internally; do not wrap them in a claim of your
own.

```console
python ~/.local/bin/lock.py update <AGENT> --method metawork --from-step "6 Review edits" --to-step "7 Sync"
```

### 8. Close the item

**Report PCDs.** In your delivery report, include a *Potentially controversial
decisions* block for this implementation's calls (see AGENTS-LOCAL §
Potentially controversial decisions).

Update whatever tracks the work, then leave the loop closed. A discrete
**Workbench Local item**: record what was delivered and close it
(`python scripts/workbench.py close <NNN>`) when the work is complete — the
goal is zero open items. An **epic** or otherwise dispatch-tracked task with no
discrete item: post a progress note carrying the delivered-state evidence and
hand back; **never `close` an epic parent** (it has no unit-of-work lifecycle —
see `tests-local/method-plan-session.md` § 3). If the work spawned follow-ups, file
them and cross-reference. Repoint to detached `origin/main` if you ever left it.

```console
python ~/.local/bin/lock.py update <AGENT> --method metawork --from-step "7 Sync" --to-step "8 Close the item"
```
