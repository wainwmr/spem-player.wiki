```text
update-architecture-doc
```

Capture cross-cutting architectural knowledge discovered during specification, implementation, or bug hunting.

## When to Invoke

Call this method when a session reveals knowledge that is relevant to multiple files, tickets, or areas. Examples:

- A deep-dive uncovers a rendering mechanism shared by multiple components.
- A bug hunt reveals a state-propagation pattern that affects several files.
- Specification work clarifies how a build pipeline step interacts with runtime behaviour.
- A refactor shows that a data structure is coupled across modules.

Do **not** invoke for per-file bugs, local refactors, or single-function issues. Those belong in refactor reports.

## Meta-instruction

Follow these instructions step by step. Do not proceed until the current step is fully completed.

## Steps

### Step 1: Assess whether the finding is cross-cutting

Ask these questions:

1. Does the knowledge explain how multiple files or components interact?
2. Would a future agent working on a different ticket in the same area need to know this?
3. Is the knowledge stable (unlikely to change with the next bug fix)?

If all three are yes, the finding is cross-cutting. Proceed to Step 2.

If any are no, record the finding in the refactor report only and stop.

If you are uncertain on any question, default to yes. An architecture page
that is slightly over-specific is better than one that misses cross-cutting
knowledge. Only skip if you can state explicitly why each question is no.

### Step 2: Identify target architecture page

Consult `wiki/Architecture.md`. Check the Pages table:

- If an existing page covers the area, that is the target.
- If no page covers the area, a new page may be needed. Consult Bob before creating one.

If creating a new page, follow the naming convention `Architecture-<Topic>.md`. Update `wiki/Architecture.md` with a new row in the Pages table.

### Step 3: Extract content

Write the cross-cutting content in a temporary file (`temp/arch-<topic>-draft.md`). The content should:

- Explain the mechanism, not the bug.
- Reference specific files and functions where relevant.
- Include diagrams or code snippets if they clarify the flow.
- Note version-specific behaviour (e.g., LilyPond version, browser quirks).
- Avoid duplicating per-file refactor report content.

### Step 4: Update or create the architecture page

If updating an existing page:

- Read the current page.
- Merge the new content into the appropriate section. Do not append blindly; integrate.
- Update the "Last updated" date to the current local time. Get the datetime from the system; do not use cached or assumed times.

If creating a new page:

- Use the structure of existing `Architecture-*.md` pages as a template.
- Include a header with title, purpose, and related files.
- Add the page to `wiki/Architecture.md` Pages table.

### Step 5: Apply linkback policy

If the architecture page references a refactor report, ensure the refactor report links back to the architecture page. Update `wiki/Architecture.md` to reflect the relationship.

### Step 6: Validate

Run `markdownlint-cli2` on all modified files. Fix any errors.

Run `python scripts/update_wiki.py --dry-run` to preview wiki sync changes.

### Step 7: Commit

Commit the architecture pages and `Architecture.md` to the wiki:

```console
cd wiki
git add Architecture.md Architecture-<Topic>.md
git commit -m "Update architecture docs for <topic>"
git push origin master
```

If push fails, stop and ask the user.

### Step 8: Trigger restructure review

After committing architecture changes, run `method-restructure-architecture.md` to review the updated documents for structural clarity and area alignment. The diff gate in the restructure method will assess whether the changes are substantial enough to warrant a full review. If the gate passes, the restructure method performs the audit.

Record in the handover document whether the restructure review was triggered and what it found.

## Integration with Other Methods

This method is referenced from:

- `method-specify.md` — after specification is written.
- `method-work.md` — after refactor reports are updated.
- `method-bug-hunt-6-report.md` — after the refactor report is written (step 5 architecture update check).

In each case, the calling method decides whether cross-cutting knowledge was discovered. This method handles the capture and documentation.
