```text
stack
stack push "<label>" [--ref "<#NNN | Item #NNN | branch | doc>"]
stack pop
stack show
```

The **work-stack**: a per-agent LIFO of suspended task-frames — the "where am I
right now" breadcrumb, and the pop-reminder. It **persists across compaction**,
so the next session (or a recovery after an *ungraceful* compaction or crash)
knows where it was without relying on handover prose. It generalises
`pause-work` (a one-level *branch* suspension) to any task, at any depth.

**No script, on purpose.** The agent maintains a small JSON file by convention.
Add an `op.py stack` gadget later *only* if hand-maintenance proves error-prone
(YAGNI). The value is the persisted, always-current file, not a function.

## Storage

`temp/work-stack.json` — a JSON array; the **last element is the top**
(the current task). It is per-agent ("where *I* am"), so no lock is needed and
there is no shared-tier concurrency. `scripts/temp_tidy.py` preserves this file
across temp sweeps. Each frame:

```json
{ "label": "<one-line task name, naming-standard>", "ref": "<optional>", "pushed": "<ISO-8601 with timezone, UTC preferred>" }
```

The canonical shape is a plain array. `boot_gather.py` also tolerates
`{"stack": [...]}` for backward compatibility, but new writes should use the
array form.

`ref` follows the reference convention: bare `#NNN` is a board **ticket**,
`Item #NNN` is a **Workbench item**; a branch name or doc path is also fine.

## Operations

### push "<label>" [--ref X]

Suspend the current task and start a nested one: append a frame. A push is a
task boundary, so release the workspace lock if held (lock-FREE between tasks).

### pop

Finish — or leave — the top task and resume its parent.

1. Read the top frame; that is the task you are popping.
2. **Disposition (Bob: decide-and-confirm — never silently change status).**
   The stack does not change an item's status itself; it prompts the decision
   at the right moment:
   - If the task looks **complete** (nothing uncommitted, sub-items closed),
     infer *done*, confirm in one line, then advance/close its item through the
     normal workflow (`publish` for a ticket; close the Workbench item;
     relegate it off the list).
   - If it is **not** complete (you are just coming back up), it is a *defer*:
     leave the item open, and relegate it off the list if it was on it.
3. Remove the top frame.
4. Surface the new top as the pop-reminder: `Resume: <parent label>`.

### show

Print the breadcrumb, deepest-last: `N deep: <bottom> < … < <top>`.

## Boot and resume

Whatever resumes a session — `boot`, `resume`, or `project-startup` — reads
`temp/work-stack.json` if it exists and prints the breadcrumb, naming
the top frame as the resume point. This is the "where was I" half of
resumption; the handover carries the richer context. The two complement each
other: the stack file is always-current and structured, the handover is the
end-of-session prose.
