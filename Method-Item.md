# Item Method

```text
item <add | show | close | reopen> [args]
```

The Workbench project (`wainwright1000/spem-tools` #3) is the datastore for local scratchpad work. An item is a GitHub issue on that project. Items come in two flavours: **Spem** (repo maintenance, code anomalies, bug-hunt findings, parked PRs, post-merge docs) and **Local** (tooling, process, organisation, ideas). Each item carries one **readiness label**: `buildable` (has a plan), `blocked` (waiting on a dependency), or `undecided` (needs a decision). To defer an item "until X", make it `blocked` — with `--blocked-by REF` when X is a tracked issue, otherwise a body note naming the dependency; it clears when X resolves. There is no embargo/date gate.

## Principles

- The goal is zero open items. Close and archive done items. No historical record is kept.
- Avoid the word "issue". Use "item" to avoid confusion with tickets on Mark's board.
- Before creating an item, read the full Workbench list (`workbench.py list`) and check for similarity. If a match exists, consult Bob and suggest **one** action: drop, replace, or combine.
- Other methods that create items (bug hunt, work, specify, publish, redo-pr) handle their own data quality. This method covers user-initiated item creation.

## When the user asks for an item

1. Read all existing items (`workbench.py list`).
2. Check for duplicates or near-duplicates.
3. If a match exists, consult Bob, suggest one action, and wait for user confirmation.
4. If no match, create the item via `workbench.py add`.
5. Default type: infer from topic (code/repo → Spem, local tooling/process → Local). If ambiguous, default to Local and state the assumption.
6. Readiness: `--buildable` if it has a plan; to defer it, `--blocked-by REF` (a tracked-issue dependency) or `blocked` + a body note (a non-issue dependency); `--undecided` if it needs a decision first. `doc` and `pr` subtypes default to `blocked` when no readiness flag is supplied (#1046).
7. Source: a short phrase describing the activity that prompted the item. Look at recent conversation context. Do not duplicate text already in the title or body. Fallback: `item`.
8. Title: a short summary (one line or shorter). Body: the full detail. When precise wording matters, put the verbatim text in the body. When the user says "turn this into an item", compose the text yourself.

## Subtype

Subtypes are **Spem-only** (`workbench.py add --subtype`); a Local item carries
no subtype. The three Spem subtypes:

- **investigate**: a code investigation whose outcome is not yet known (filed by
  bug-hunt; resolved by `method-investigate`).

- **doc**: a PR-related post-merge documentation update only (the
  `Post-merge: update docs for #NNN` items `publish` files).

- **pr**: a parked-PR record (titled `PR ready: <branch> (#NNN)`) filed by
  `publish-park`.

## Closing an item

When the user confirms an item is done:

1. Close the GitHub issue (`workbench.py close <number>`); it archives the
   item off the Workbench board itself (#1190).
2. Do not keep a local record.

## Reopening an item

Closing archives the item off the board (#1190), so a bare `gh issue reopen`
leaves the issue open but invisible to `workbench list`, which reads the board.
Use `workbench.py reopen <number>`: it reopens the issue and un-archives the
board item together.

Reopen when a closed item's work turns out to be unfinished, and say why in a
comment citing the evidence. Do not file a fresh item instead: that fragments
the topic and leaves the false completion standing. A reopened item keeps its
readiness label only if it had one, so check it still carries `buildable`,
`blocked`, or `undecided` before expecting it to be dispatchable.

## Methods that create items

The following methods should create Workbench items at the appropriate step, handling deduplication themselves:

- `method-bug-hunt.md`
- `method-work.md`
- `method-specify.md`
- `method-publish.md`
- `method-redo-pr.md`
