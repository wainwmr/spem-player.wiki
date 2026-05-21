# Method: Bug Hunt — 4 Classify

Bob classification pass and duplicate scan. Assigns every finding to a
bucket. Updates HANDOVER with classification counts.

## Steps

1. Read `wiki/Finding-Classification.md` (canonical 5-bucket definitions).

2. Bob consultation — classification pass.

   Play developer and user (Bob) in alternating turns.

   For each finding:
   - **Developer:** present the finding, proposed bucket, and reasoning.
   - **Bob:** challenge from the user perspective — ask "what would I see?"
   - **Resolve:** agree on bucket or escalate to Investigation.

   Bob reminder: Bob's user is a non-technical singer. If Bob cannot reproduce
   a symptom from the description without dev tools, it is not a Bug.

3. Final classification for each finding.

   Before classifying a finding as **Bug**, re-read the definition in
   `AGENTS-LOCAL.md` (Issues vs Tickets > Bug definition) and confirm the
   symptom is observable without dev tools. If it does not meet the definition,
   downgrade to Refactor, Investigation, or False Positive.

   - **Bug:** reproducible user-facing failure → ticket in step 5
   - **Tooling bug:** current build/pipeline breakage → ticket in step 5
   - **Refactor:** code quality, no current impact → refactor report only
   - **Investigation:** suspicious but unconfirmed → Spem Workbench item (for tracking) + refactor report
   - **False positive:** discard with a one-line note

   Note: mechanical ESLint/Prettier issues are always false positives,
   regardless of file type or linter severity. See `wiki/Finding-Classification.md`.

4. Duplicate scan (before ticketing).

   Search open board items for same file + function + symptom combination.
   Be conservative — only flag obvious duplicates. Note any found.

5. Update HANDOVER.

   In the Findings block, fill in classification counts:
   - Bugs (count, titles)
   - Tooling bugs (count, titles)
   - Refactor items (count)
   - Investigations (count, titles)
   - False positives (count)

   Note any classification surprises (fodder for post-mortem).

   Update Submethod timings: Classify timestamp.
