# Method: Bug Hunt — Re-rank List

```text
rerank list
```

Re-rank the bug hunt list with LLM judgment, layered on the gadget's
deterministic baseline. Assesses every target with empty `status` and assigns
new priorities based on risk, age, and topical signals.

This is the **nuanced** half of the re-rank (#445 compose design): the gadget
(`op.py bughunt rerank` / `set-order`) does the cheap deterministic scoring and
owns every write to the list; this method adds the judgment the script cannot.
Use the script alone (`op.py bughunt rerank`) when context is tight or the user
asks for a quick deterministic sort.

## When to call

- Manually after project-startup, if the `bug_hunt_next` field in the
  boot-data artifact looks stale. (Project-startup itself reads the
  current list but does not re-rank — rerank is mutating, and the
  read-only boot-data gather intentionally excludes it.)

- After completing a bug hunt, if priorities look wrong.
- After adding new targets.
- Whenever the user runs `rerank list`.

## Steps

### 1. Deterministic baseline

Run the gadget's deterministic re-rank first. It scores every empty-`status`
target (age, stats risk, topical signals, under-filed #484-qualifying
opportunity), sorts them, rewrites all reason fields from canonical stats,
and writes the list atomically under the list lock:

```console
python scripts/op.py --agent <AGENT> bughunt rerank
```

This is your starting point. Reasons are now canonical — do not hand-write
them, and do not edit `bughunt-list.json` directly at any step below.

### 2. Verify reasons against reality

Read the wiki refactor reports for any target whose reason looks stale or
fabricated. Verify `last_run` dates against the report `Generated` / `Updated`
timestamps. If a target claims to have been hunted but the report does not
exist or has no bug hunt handover, treat it as never hunted (it should sort
to the top).

### 3. Gather topical signals

For each target:

a. **Open PRs** touching the target (`python scripts/op.py --agent <AGENT> perseus prs --repo wainwmr/spem-player --state open`).
b. **Open board tickets** for the target area (`python scripts/board_check.py`).
c. **Open Workbench items** mentioning the target (`python scripts/workbench.py list --type Spem`).
d. **Recent git changes** on all branches (`git log --all --since "30 days ago" -- <target>`).

### 4. Decide the order (LLM judgment)

Order the entries with empty `status`, overriding the deterministic baseline
where risk or topicality demands. Weigh these factors (no rigid formula — use
judgment):

- **Never hunted** — strong signal for top priority
- **Time since last hunt** — older is more urgent
- **Risk from stats** — high refactor / investigation / bug counts push up
- **Topical activity** — open PRs, board tickets, Workbench items, git churn
- **Under-filed #484-qualifying items** — opportunity signal: each such item in
  the target's refactor report adds a small score bump (capped), nudging the
  list toward targets with design / improvement candidates that have not yet
  been ticketed. This is an opportunity, not a risk; it ranks below active
  bugs and open Workbench items.

- **Cross-file patterns** — if a recent hunt found patterns that implicate this target

Be willing to override raw age if risk or topicality demands it. A target
scanned yesterday that has three open PRs and five Workbench items may be
more urgent than a quiet target scanned two weeks ago.

### 5. Apply the order through the gadget

Write the final order of empty-`status` targets — the full available set, one
target per line, best first — to a file, then apply it. The gadget assigns
priorities 1..K in your order, keeps active hunts after them, and writes
atomically under the list lock:

```console
# temp/rerank-order.txt — one available target per line, best first
python scripts/op.py --agent <AGENT> bughunt set-order --file temp/rerank-order.txt
```

Active hunts (`running: <agent>`) keep their place after the available
targets; you never reorder them, so they do not go in the file.

If `set-order` reports the ordering is not exactly the available set, a
target's `status` changed (claimed or finished elsewhere) while you reasoned.
Re-run step 1, re-decide, and re-apply — do not hand-edit the file to force it.

### 6. Validate and report

```console
python scripts/op.py --agent <AGENT> bughunt validate
```

Report the next three available targets, each with its reason, and note any
active hunts. Resolve the top target by call, not by scanning the array:

```console
python scripts/op.py --agent <AGENT> bughunt pick-next
```
