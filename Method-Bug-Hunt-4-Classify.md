# Method: Bug Hunt — 4 Classify

Bob classification pass and duplicate scan. Assigns every finding to one of
five buckets. Updates HANDOVER with classification counts.

## Steps

1. Bob consultation — classification pass.

   Play developer and user (Bob) in alternating turns.

   For each finding:
   - **Developer:** present the finding, proposed bucket, and reasoning.
   - **Bob:** challenge from the user perspective — ask "what would I see?"
   - **Resolve:** agree on bucket or escalate to Investigation.

   Bob reminder: Bob's user is a non-technical singer. If Bob cannot reproduce
   a symptom from the description without dev tools, it is not a Bug.

2. Final classification for each finding.

   Buckets and disposition:

   - **Bug** — reproducible user-facing failure observable without dev tools.
     Disposition: board ticket via the 11-section specification template.
   - **Tooling bug** — current breakage in build, tests, or CI; the
     application itself may still work. Disposition: board ticket with
     `Type=bug` and `Area=Tooling`.
   - **Refactor** — code-quality issue with no current user-visible impact.
     Disposition: refactor report section "Refactor items"; do not ticket
     unless scope warrants.
   - **Investigation** — suspicious but unconfirmed; resolution needs more
     evidence. Disposition: refactor report section "Investigation items"
     plus a Spem-type Workbench item to track across sessions.
   - **False positive** — not a problem on closer inspection. Disposition:
     discard with a one-line note.

   Before classifying as **Bug**, re-read the definition in `AGENTS-LOCAL.md`
   (Issues vs Tickets > Bug definition) and confirm the symptom is observable
   without dev tools.

   **Mechanical ESLint/Prettier findings are always False Positive**,
   regardless of linter severity. The project enforces `--max-warnings 0`
   and `format:check`, so any linter signal is either already ticketed or
   intentionally suppressed. If ESLint reports a *logic* error (unreachable
   code, incorrect async usage), classify on the merit — not as a linter
   finding.

   Decision guide for borderline cases:

   ```text
   Is it currently breaking something the user can observe?
     Yes → Bug

   Is it currently breaking the build, tests, or CI?
     Yes → Tooling bug

   Is it wrong but works for now, and you are confident?
     Yes → Refactor

   Is it suspicious but you cannot confirm without more evidence?
     Yes → Investigation

   Is it a linter or formatter complaint, or actually fine on reflection?
     Yes → False positive
   ```

3. Duplicate scan (before ticketing).

   Search open board items for same file + function + symptom combination.
   Be conservative — only flag obvious duplicates. Note any found.

4. Update HANDOVER.

   In the Findings block, fill in classification counts:

   - Bugs (count, titles)
   - Tooling bugs (count, titles)
   - Refactor items (count)
   - Investigations (count, titles)
   - False positives (count)

   Note any classification surprises (fodder for post-mortem).

   Update Submethod timings: Classify timestamp.
