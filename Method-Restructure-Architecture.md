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

## Steps

### Step 1: Diff gate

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

If none of these are met, record "Diff gate: change too small to review" in the handover document, update the baseline (write the current commit hash to `scripts/.last_architecture_review`), and stop.

If the change is substantial, record "Diff gate: significant change detected" and proceed to Step 2.

### Step 1b: App-repo drift gate

The wiki diff gate in Step 1 is blind to upstream app-repo re-architectures (for example, #474 moved the LilyPond pipeline and deploy mechanism without changing the archidocs themselves). This step closes that gap.

Read `scripts/.last_app_architecture_review`. If the file does not exist, treat this as the first review and proceed to Step 2.

If it exists, extract paths referenced in the architecture docs and check whether any have changed in the app repo since the baseline:

```console
cd <repo-root>
last_app=$(cat scripts/.last_app_architecture_review)
paths=$(grep -oE '[-a-zA-Z0-9_./]+' wiki/Architecture-*.md wiki/Architecture.md | sort -u | grep -E '^(src/|lilypond/|\.github/|public/|e2e/|vite\.config\.|netlify\.|package\.json)' | tr '\n' ' ')
git diff --stat "$last_app"..origin/main -- $paths
```

Also check for removed paths:

```console
for p in $paths; do
  [ -e "$p" ] || echo "REMOVED: $p"
done
```

Assess whether the change is substantial. Apply these heuristics:

- Any path referenced in an architecture doc has changed.
- Any path referenced in an architecture doc no longer exists.
- More than 20 lines changed across matched paths.

If any are met, record "App-repo drift: significant upstream change detected" and proceed to Step 2.

If the wiki diff gate (Step 1) said "too small" AND the app-repo drift gate says "no drift", update **both** baselines (Step 9) and stop.

If the wiki diff gate said "significant" OR the app-repo drift gate says "drift", proceed to Step 2.

### Step 2: Read corpus

Read every `wiki/Architecture-*.md` page and `wiki/Architecture.md`. For each page, record:

- Title and purpose
- Line count
- Top-level heading count
- Any section with fewer than two sentences (nearly empty)
- Any heading with more than five subheadings (overcrowded)

### Step 3: Read board Areas

Query the GitHub Project board Area field to establish the canonical list of areas:

```console
python C:/Users/Andrew/.local/bin/gh_project_helper.py fields --project 2 --owner wainwmr
```

Record the current Area options. These are the authoritative areas.

### Step 4: Per-document structure audit

For each architecture page, assess structural clarity:

1. **Heading hierarchy.** Are heading levels sequential (H1 → H2 → H3)? Are there skipped levels?
2. **Subheading density.** Does any heading have more than five direct subheadings? If so, consider splitting or regrouping.
3. **Empty sections.** Are there sections with fewer than two sentences? If so, merge into an adjacent section or expand.
4. **Section purpose.** Does every section have a clear, single purpose? Sections that try to do two things should be split.
5. **Readability.** Are the longest sections under 150 lines? If a section exceeds this, consider whether a sub-page is justified.

Make structural edits directly: reorganise headings, merge thin sections, split overcrowded sections. Do not change factual content. Record each edit in the handover document.

### Step 5: Cross-document area audit

Compare the architecture page coverage against the board Areas from Step 3:

- **Gaps:** Are there board Areas with no architecture page? (e.g., UI, Config, Tooling)
- **Overlaps:** Do two architecture pages cover the same Area?
- **Mismatches:** Does an architecture page claim an Area that does not exist on the board?

For each finding, note whether it is a problem or a legitimate difference. Not every Area needs an architecture page.

### Step 6: Propose area changes

If Step 5 found genuine gaps, overlaps, or mismatches that would improve clarity if resolved:

1. Create a Workbench item via `python scripts/workbench.py add "<title>" --type Meta --source method-restructure-architecture --body <body>`. See `tests-local/method-item.md` for the procedure.
2. The item should contain:
   - The current area mapping
   - The proposed change (merge, split, rename, or create)
   - Rationale: why this improves clarity
   - Impact: which pages and refactor reports would need updates

Do not execute area changes. They require user consideration.

If no area changes are needed, record "No area changes proposed" in the handover document.

### Step 7: Consult Bob

The agent plays both roles.

Bob gives recommendations on:

- Whether the structural edits in Step 4 improve clarity or add friction.
- Whether any structural edit risks losing useful detail.
- Whether the area proposals in Step 6 are justified by current needs.
- Whether the index structure in `Architecture.md` is scalable.

The agent translates Bob's recommendations into concrete actions:

- Approve structural edits → proceed to Step 8.
- Modify structural edits → revise and re-consult.
- Reject structural edits → revert them, record in the handover document, and proceed to Step 9.

### Step 8: Commit structural changes

If Bob approved the structural edits:

1. Run `markdownlint-cli2` on all modified architecture pages.
2. Run `python scripts/update_wiki.py --agent <AGENT> --called-from restructure-architecture` to sync and commit.
3. Record which pages were changed in the handover document.

If no structural edits were made, record "No structural changes committed".

### Step 9: Update baselines

Write the current wiki commit hash to `scripts/.last_architecture_review`:

```console
cd wiki
git rev-parse HEAD > ../scripts/.last_architecture_review
```

Write the current app-repo `origin/main` commit hash to `scripts/.last_app_architecture_review`:

```console
cd <repo-root>
git rev-parse origin/main > scripts/.last_app_architecture_review
```

This marks the review as complete. Future diff gates will compare against both commits.

### Step 10: Tidy

Record in the handover document:

```markdown
### Tidy
- Diff gate passed: yes / no
- Pages audited: <count>
- Structural edits made: <count>
- Area changes proposed: <count>
- Baseline updated: yes / no
- Working tree clean: yes / no

Delete any temporary draft files created during the audit.
