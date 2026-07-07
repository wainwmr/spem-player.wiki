```text
restructure-architecture
```

Diff-driven review of the architecture knowledge base. Run this method after significant changes to architecture documents, or on an ad-hoc basis.

## When to Run

Run this method when:

- An architecture page has been updated via `method-sub-update-architecture.md`.
- You notice structural issues in an architecture page during normal work.
- It has been more than two weeks since the last restructure review.

Do not run after trivial edits (a few lines added or modified). The diff gate in Step 1 handles this.

## Meta-instruction

Follow these instructions step by step. Do not proceed until the current step is fully completed.

Record progress in the handover document under `## Restructure Architecture Session`.

<!-- markdownlint-disable MD007 MD029 -->

## End-of-step checkpoints (T18)

`restructure-architecture` is a T18 method but holds **no workspace lock of
its own**; its checkpoints are lockless. The one shared-state step (Step 8,
the wiki commit) runs `update_wiki.py`, which claims its own lock. Every
numbered step ends with a lockless checkpoint:

```console
python ~/.local/bin/lock.py update <AGENT> --method restructure-architecture --from-step "<n-1 Title>" --to-step "<n Title>"
```

The first checkpoint uses the re-init form (`--step "1 Diff gates"`, no
`--from-step`). Step 1 may stop early (no review needed); record its
checkpoint, then stop. Step 8 is a no-op when there are no edits to commit
(or Bob rejected them), but a no-op still records its checkpoint so the
chain stays adjacent.

**No ARCH load (despite the name).** This method documents the Spem *app* architecture (`tests-local/architecture-*.md`, `wiki/Architecture.md`), not the local-tooling `tests-local/ARCH.md`; every convention it needs is stated inline below. Do not load ARCH for this method.

## Steps

### 1. Diff gates

Two gates decide whether a review is warranted; both run, then one decision at the end. Neither stops on its own.

#### Wiki diff gate

Read `scripts/.last_architecture_review`. If the file does not exist, treat this as the first review and proceed to Step 2.

If the file exists, it contains a commit hash. Diff `wiki/Architecture-*.md` and `wiki/Architecture.md` against that commit:

```console
cd wiki
git diff <last-review-commit> -- Architecture-*.md Architecture.md
```

Assess whether the change is substantial. The default is to stop unless the change is clearly significant. Apply these heuristics:

- More than 30 lines changed across all architecture docs.
- More than 10% of any single architecture file changed.
- A new architecture file created.
- An architecture file deleted.

Record the wiki gate verdict in the handover document ("too small" or "significant"). Do not stop or proceed here; the app-repo drift gate below runs next, and the two verdicts are decided together.

#### App-repo drift gate

The wiki diff gate above is blind to upstream app-repo re-architectures (for example, #474 moved the LilyPond pipeline and deploy mechanism without changing the archidocs themselves). This step closes that gap.

Run the archidoc freshness drift check. The per-page contract block is the
single source of each page's cited paths; it replaces the former
grep-and-prefix extraction, which omitted `packages/` and so let the #474
re-architecture slip past:

```console
python scripts/archidoc_freshness.py drift
```

It diffs each page's `Related files` globs across that page's own `Verified
against` SHA..`origin/main` and flags any cited path that changed or no longer
resolves. If any page is flagged, record the drift gate as "drift" in the
handover document; otherwise "no drift". The per-page `Verified against` stamps
are the baselines — there is no global app-baseline file.

#### Decision

If the wiki gate verdict was "too small" AND the app-repo gate found "no drift", record "no review needed", update the wiki baseline (the Step 9 hash write; the per-page `Verified against` stamps move only when a page is reconciled, and nothing was), and stop. If either gate found a significant change, proceed to Step 2.

```console
python ~/.local/bin/lock.py update <AGENT> --method restructure-architecture --step "1 Diff gates"
```

### 2. Read corpus

Read every architecture page **at its source**: `tests-local/architecture-*.md`
and the index `tests-local/architecture.md`. (The `wiki/Architecture-*.md` copies
are a generated mirror — `update_wiki.py` regenerates them from these sources.)
For each page, record:

- Title and purpose
- Line count
- Top-level heading count
- Any section with fewer than two sentences (nearly empty)
- Any heading with more than five subheadings (overcrowded)

```console
python ~/.local/bin/lock.py update <AGENT> --method restructure-architecture --from-step "1 Diff gates" --to-step "2 Read corpus"
```

### 3. Read board Areas

Query the GitHub Project board Area field to establish the canonical list of areas:

```console
python C:/Users/Andrew/.local/bin/gh_project_helper.py fields --project 2 --owner wainwmr
```

Record the current Area options. These are the authoritative areas.

```console
python ~/.local/bin/lock.py update <AGENT> --method restructure-architecture --from-step "2 Read corpus" --to-step "3 Read board Areas"
```

### 4. Per-document structure audit

For each architecture page, assess structural clarity:

1. **Heading hierarchy.** Are heading levels sequential (H1 → H2 → H3)? Are there skipped levels?
2. **Subheading density.** Does any heading have more than five direct subheadings? If so, consider splitting or regrouping.
3. **Empty sections.** Are there sections with fewer than two sentences? If so, merge into an adjacent section or expand.
4. **Section purpose.** Does every section have a clear, single purpose? Sections that try to do two things should be split.
5. **Readability.** Are the longest sections under 150 lines? If a section exceeds this, consider whether a sub-page is justified.

Make structural edits to the **`tests-local/architecture-*.md` sources**, via
`op.py apply-shared` (shared files; never hand-edit in place). Never edit the
`wiki/` copies: the mirror is regenerated from the sources on sync, so a direct
wiki edit is clobbered — by step 8's own `update_wiki.py` run, if not sooner.
Reorganise headings, merge thin sections, split overcrowded sections. Do not
change factual content. Record each edit in the handover document.

```console
python ~/.local/bin/lock.py update <AGENT> --method restructure-architecture --from-step "3 Read board Areas" --to-step "4 Structure audit"
```

### 5. Cross-document area audit

Compare the architecture page coverage against the board Areas from Step 3:

- **Gaps:** Are there board Areas with no architecture page? (e.g., UI, Config, Tooling)
- **Overlaps:** Do two architecture pages cover the same Area?
- **Mismatches:** Does an architecture page claim an Area that does not exist on the board?

For each finding, note whether it is a problem or a legitimate difference. Not every Area needs an architecture page.

```console
python ~/.local/bin/lock.py update <AGENT> --method restructure-architecture --from-step "4 Structure audit" --to-step "5 Area audit"
```

### 6. Propose area changes

If Step 5 found genuine gaps, overlaps, or mismatches that would improve clarity if resolved:

1. Create a Workbench item via `python scripts/workbench.py add "<title>" --type Local --source method-restructure-architecture --body <body>`. See `tests-local/method-item.md` for the procedure.
2. The item should contain:
   - The current area mapping
   - The proposed change (merge, split, rename, or create)
   - Rationale: why this improves clarity
   - Impact: which pages and refactor reports would need updates

Do not execute area changes. They require user consideration.

If no area changes are needed, record "No area changes proposed" in the handover document.

```console
python ~/.local/bin/lock.py update <AGENT> --method restructure-architecture --from-step "5 Area audit" --to-step "6 Propose areas"
```

### 7. Consult Bob

The agent plays both roles.

Bob gives recommendations on:

- Whether the structural edits in Step 4 improve clarity or add friction.
- Whether any structural edit risks losing useful detail.
- Whether the area proposals in Step 6 are justified by current needs.
- Whether the index structure in `Architecture.md` is scalable.

The agent translates Bob's recommendations into concrete actions:

- Approve structural edits → proceed to Step 8.
- Modify structural edits → revise and re-consult.
- Reject structural edits → revert them, record in the handover document, and proceed to Step 8 (which records "no structural changes committed").

```console
python ~/.local/bin/lock.py update <AGENT> --method restructure-architecture --from-step "6 Propose areas" --to-step "7 Consult Bob"
```

### 8. Commit structural changes

If Bob approved the structural edits:

1. Run `markdownlint-cli2` on all modified `tests-local/architecture-*.md` sources.
2. Run `python scripts/update_wiki.py --agent <AGENT> --called-from restructure-architecture` to sync and commit.
3. Record which pages were changed in the handover document.

If no structural edits were made, record "No structural changes committed".

```console
python ~/.local/bin/lock.py update <AGENT> --method restructure-architecture --from-step "7 Consult Bob" --to-step "8 Commit changes"
```

### 9. Update baselines

Write the current wiki commit hash to `scripts/.last_architecture_review`:

```console
cd wiki
git rev-parse HEAD > ../scripts/.last_architecture_review
```

The app-repo baseline is per-page: when a page's content was reconciled in this
review, set that page's `Verified against` stamp to the reconciled `origin/main`
SHA (see `method-sub-update-architecture.md` for the rule). There is no global
app-baseline file.

This marks the review as complete. The wiki gate compares against
`.last_architecture_review`; the app-repo gate compares each page against its own
`Verified against` stamp.

```console
python ~/.local/bin/lock.py update <AGENT> --method restructure-architecture --from-step "8 Commit changes" --to-step "9 Update baselines"
```

### 10. Tidy

Record in the handover document:

```markdown
### Tidy
- Diff gate passed: yes / no
- Pages audited: <count>
- Structural edits made: <count>
- Area changes proposed: <count>
- Baseline updated: yes / no
- Working tree clean: yes / no
```

Delete any temporary draft files created during the audit.

```console
python ~/.local/bin/lock.py update <AGENT> --method restructure-architecture --from-step "9 Update baselines" --to-step "10 Tidy"
```
