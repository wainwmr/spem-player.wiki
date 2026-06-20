# Item Method

The Workbench project (`wainwright1000/spem-tools` #3) is the datastore for local scratchpad work. An item is a GitHub issue on that project. Reminders are just items. Items come in two flavours: **Spem** (repo maintenance, code anomalies, bug-hunt findings) and **Meta** (tooling, process, organisation). A due date in the future is a soft embargo: "do not think about this until at least XXX". It is not a deadline. There is no concept of "overdue". A past due date simply means the item is no longer embargoed. Items with no due date are immediate. Never flag items as overdue or use deadline language.

## Principles

- The goal is zero open items. Close and archive done items. No historical record is kept.
- Avoid the word "issue". Use "item" to avoid confusion with tickets on Mark's board.
- Before creating an item, read the full Workbench list (`workbench.py list`) and check for similarity. If a match exists, consult Bob and suggest **one** action: drop, replace, or combine.
- Other methods that create items (bug hunt, work, specify, publish, redo-pr) handle their own data quality. This method covers user-initiated item creation.

## When the user asks for an item or reminder

1. Read all existing items (`workbench.py list`).
2. Check for duplicates or near-duplicates.
3. If a match exists, consult Bob, suggest one action, and wait for user confirmation.
4. If no match, create the item via `workbench.py add`.
5. Default type: infer from topic (code/repo → Spem, local tooling/process → Meta). If ambiguous, default to Meta and state the assumption.
6. Embargo date: only if the user specifies one. If omitted, no embargo.
7. Source: a short phrase describing the activity that prompted the item. Look at recent conversation context. Do not duplicate text already in the title or body. Fallback: `reminder`.
8. Title: a short summary (one line or shorter). Body: the full detail. When the user asks for a reminder and precise wording matters, put the verbatim text in the body. When the user says "turn this into a reminder", compose the text yourself.

## Subtype

Every item carries a subtype (`workbench.py add --subtype`): `fix`, `feat`,
`check`, `doc`, or `pr`. Choose by what the item *is*, not where it came from.

- **fix**: correct something broken or wrong (a tooling or process bug, a
  stale or inaccurate doc or method, a script defect). Most standalone repair
  work is `fix`.
- **feat**: a new capability or addition (a new script, a new convention, an
  epic).
- **check**: an investigation or audit whose outcome is not yet known.
- **doc**: reserved for PR-related post-merge documentation updates only (the
  `Post-merge: update docs for #NNN` items `publish` files). A standalone doc
  or method fix is `fix`, not `doc`.
- **pr**: a parked-PR record (titled `PR ready: <branch> (#NNN)`) filed by
  `publish-park`.

## Closing an item

When the user confirms an item is done:

1. Close the GitHub issue (`workbench.py close <number>`).
2. Archive it from the Workbench board (`gh project item-archive`).
3. Do not keep a local record.

## Methods that create items

The following methods should create Workbench items at the appropriate step, handling deduplication themselves:

- `method-bug-hunt.md`
- `method-work.md`
- `method-specify.md`
- `method-publish.md`
- `method-redo-pr.md`
