```text
restructure-architecture
```

Periodic review of the architecture knowledge base to prevent sprawl, duplication, and stale content.

## When to Run

Run this method when:

- A new architecture page has been created and you want to assess whether the overall structure still makes sense.
- You notice overlap between two architecture pages.
- An architecture page has grown beyond ~400 lines.
- A board Area has been added, removed, or renamed.
- It has been more than two weeks since the last restructure review.

## Meta-instruction

Follow these instructions step by step. Do not proceed to the next step until the current step is fully completed.

Record progress in `temp/HANDOVER.md` under `## Restructure Architecture Session`.

## Steps

### Step 1: Inventory

List all architecture pages:

```console
git ls-files wiki/Architecture-*.md
```

For each page, record:

- Title
- Line count
- Last commit date
- Areas covered

### Step 2: Accuracy audit

For each page, spot-check three claims against the current codebase:

1. A file path mentioned in the page.
2. A data structure or API shape described.
3. A behaviour or rendering mechanism explained.

If any claim is stale, mark the page for update.

### Step 3: Overlap check

Read the opening paragraph of every pair of architecture pages. Ask:

- Do two pages describe the same mechanism from different angles?
- Could one page's content be moved into another without loss?
- Is there a natural boundary that has been blurred?

Record overlaps.

### Step 4: Size check

If any page exceeds ~400 lines, assess whether it should be split:

- Are there clearly separable subtopics?
- Would a reader looking for one topic be burdened by the other?
- Does the table of contents already suggest a split?

### Step 5: Linkback audit

Open `wiki/Architecture.md`. Check the index table:

- Every architecture page is listed.
- Every area with an architecture page has a row.
- Every row links to the relevant refactor reports.
- No refactor report links to an architecture page that is not listed.

### Step 6: Propose reorganisation

If Steps 2–5 found any issues, write a proposal:

```markdown
## Restructure Proposal

### Pages to update
- <page>: <reason>

### Pages to merge
- <source> into <target>: <reason>

### Pages to split
- <page> into <new-page-1>, <new-page-2>: <reason>

### Pages to create
- <new-page>: <reason>

### Pages to delete
- <page>: <reason>

### Index changes
- <what to change in Architecture.md>
```

If no issues found, stop and report: "No reorganisation needed."

### Step 7: Consult Bob

The agent plays both roles.

Bob gives recommendations on:

- Whether the proposed reorganisation improves clarity or adds friction.
- Whether any proposed split is premature (YAGNI).
- Whether a proposed merge would lose useful detail.
- Whether the index structure is scalable.

Kimi translates Bob's recommendations into concrete actions:

- Approve proposal → proceed to Step 8.
- Modify proposal → revise and re-consult.
- Reject proposal → record in `temp/HANDOVER.md` and stop.

### Step 8: Execute reorganisation

If approved:

1. Create, merge, split, or delete pages as proposed.
2. Update `wiki/Architecture.md` index.
3. Update all refactor reports that link to affected pages.
4. Run `markdownlint-cli2` on all modified files.
5. Run `python scripts/update_wiki.py` to sync and commit.

### Step 9: Tidy

Record in `temp/HANDOVER.md`:

```markdown
### Tidy
- Pages changed: <list>
- Index updated: yes / no
- Refactor reports updated: <list>
- Working tree clean: yes / no
```
