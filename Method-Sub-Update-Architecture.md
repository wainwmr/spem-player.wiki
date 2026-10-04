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

Do not invoke for per-file bugs, local refactors, or single-function issues. Those belong in refactor reports.

## Meta-instruction

Follow these instructions step by step. Do not proceed until the current step is fully completed.

**No ARCH load (despite the name).** This method documents the Spem *app* architecture (`tests-local/architecture-*.md`, `wiki/Architecture.md`), not the local-tooling `tests-local/ARCH.md`; every convention it needs is stated inline below. Do not load ARCH for this method.

## Steps

### 1. Assess whether the finding is cross-cutting

Ask these questions:

1. Does the knowledge explain how multiple files or components interact?
2. Would a future agent working on a different ticket in the same area need to know this?
3. Is the knowledge stable (unlikely to change with the next bug fix)?

If all three are yes, the finding is cross-cutting. Proceed to Step 2.

If any are no, record the finding in the refactor report only and stop.

If you are uncertain on any question, default to yes. An architecture page
that is slightly over-specific is better than one that misses cross-cutting
knowledge. Only skip if you can state explicitly why each question is no.

### 2. Identify target architecture page

Consult the canonical `tests-local/architecture.md` Pages table.
Treat `wiki/Architecture.md` as the post-sync readback:

- If an existing page covers the area, that is the target.
- If no page covers the area, a new page may be needed. Consult Bob before creating one.

If creating a new page, follow the naming convention `Architecture-<Topic>.md`. Create the source file at `tests-local/architecture-<topic>.md` (lowercase). Update `tests-local/architecture.md` with a new row in the Pages table.

### 3. Extract content

Write the cross-cutting content in a temporary file (`temp/arch-<topic>-draft.md`). The content should:

- Explain the mechanism, not the bug.
- Reference specific files and functions where relevant.
- Include diagrams or code snippets if they clarify the flow.
- Note version-specific behaviour (e.g., LilyPond version, browser quirks).
- Avoid duplicating per-file refactor report content.

### 4. Update or create the architecture page

Always edit the source file in `tests-local/`, never `wiki/` directly. `update_wiki.py` treats `tests-local/architecture-*.md` as canonical and overwrites the wiki from it on every sync. Edits made directly to `wiki/` will be silently lost on the next sync run.

If updating an existing page:

- Read `tests-local/architecture-<topic>.md`.
- Merge the new content into the appropriate section. Do not append blindly; integrate.
- Update the freshness-contract block. Set `Verified against` to the current `origin/main` SHA **only when you have reconciled this page's content against that commit's tree** — never copy a SHA from an unrelated edit, nor bump it because the page was touched for an unrelated reason (that false-freshness bug is exactly what the contract exists to prevent). Keep `Area(s)` and `Related files` current with what the page covers.
- After genuinely reconciling a drifted page, run `op.py archidoc restamp --force <page>`; a bare restamp of a drifted page is refused by design.

If creating a new page:

- Use the structure of existing `tests-local/architecture-*.md` files as a template.
- Include the freshness-contract block: `Area(s)`, `Related files` (real, current path globs), and `Verified against: origin/main@<sha> (<date>)` set per the reconciliation rule above.
- Add the page to `tests-local/architecture.md` Pages table.

### 5. Apply linkback policy

If the architecture page references a refactor report, ensure the refactor report links back to the architecture page. Update `tests-local/architecture.md` to reflect the relationship (the wiki copy is regenerated from it on sync, per step 4).

### 6. Validate

Run `markdownlint-cli2` on all modified files. Fix any errors.

Run `python scripts/archidoc_freshness.py validate --table --spot-check` and resolve every warning against the page(s) you touched. A `table lists / contract lists` mismatch means the `architecture.md` index table and the page's `Related files` contract disagree: reconcile them, the per-page contract being authoritative. A prose `does not resolve` warning means a cited path is stale: expand it to the real tracked path. This is the change-time gate for the drift class Item #1241 reconciled. Project-startup carries a read-only variant (`archidoc_freshness.py validate` and `drift`, which report but do not resolve); the resolution pass lives here.

Run `python scripts/update_wiki.py --agent <AGENT> --dry-run` to preview wiki sync changes.

### 7. Sync and commit

Run `update_wiki.py` to copy the updated source files to `wiki/`, commit, and push:

```console
python scripts/update_wiki.py --agent <AGENT> --called-from sub-update-architecture
```

If the script reports lint errors or push failures, fix them and re-run. Do not commit to the wiki repo directly.

### 8. Trigger restructure review

After committing architecture changes, run `method-restructure-architecture.md` to review the updated documents for structural clarity and area alignment. The diff gate in the restructure method will assess whether the changes are substantial enough to warrant a full review. If the gate passes, the restructure method performs the audit.

Record in the handover document whether the restructure review was triggered and what it found.

## Integration with Other Methods

This method is referenced from:

- `method-specify.md` — after specification is written.
- `method-bug-hunt-6-report.md` — after the refactor report is written (step 5 architecture update check).

`method-publish.md` step 5 handles post-merge architecture updates via Workbench items rather than calling this sub-method.

In each case, the calling method decides whether cross-cutting knowledge was discovered. This method handles the capture and documentation.
