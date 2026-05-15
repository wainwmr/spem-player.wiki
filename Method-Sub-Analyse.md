# Submethod: Analyse

Internal submethod. Called by `method-bug-hunt.md` only.

## Purpose

Static analysis, coverage (conditional), and probes (conditional). The heaviest
cognitive step in the bug hunt. Delegates static analysis to an Opus 4.7 subagent.

## Steps

1. Read the target file(s) end to end.

2. Spawn a static analysis subagent.

   Use the Agent tool with `model: "opus"` (Opus 4.7 — maximum reasoning power
   for this step). Brief the subagent with:

   - The full file content
   - The architecture sub-page notes from `method-sub-start` (fragility,
     constraints, known bugs, cross-cutting implications)
   - The invariants from the architecture sub-page:
     - What must always be true?
     - What are the known fragile areas?
     - What cross-file interactions exist?
   - For group targets: what cross-file consistency is expected?

   The subagent must return, for each finding:
   - Category: bug / tooling bug / refactor / investigation
   - Location: file, line, function name
   - Description: what the code does now
   - Circumstance: exact conditions under which this would fail
   - User-reproducible: yes / no / only programmatically

3. Consumption-path verification (run in parallel with subagent if possible).

   - Trace how the file(s) are invoked: npm script, import chain, CI, manual
   - For group targets: identify which files are consumed, which are orphaned
   - Document any unverified paths as investigation items

4. If per-file AND risk >= medium (decided in survey):

   Run coverage:

   ```text
   npm run coverage -- --reporter=text --reporter=json-summary
   ```

   Or targeted:

   ```text
   npx vitest run --coverage src/test/<relevant>.test.ts
   ```

   Report:
   - Coverage percentage per function/branch
   - Untested branches — categorise each as Must / Should / Skip
     - Must: public API, error paths, state transitions
     - Should: internal helpers with complex logic
     - Skip: trivial getters, generated code

5. If per-file AND risk = high (decided in survey):

   Write probe scripts in `probes/` — one probe per unmapped marker / attack
   vector identified in survey.

   Probe conventions:
   - Use jsdom where DOM is needed; note jsdom limitations in probe comments
   - Quantify memory findings (before/after object counts, not just "leaks")
   - Clean up DOM state between probes
   - One assertion per probe; do not bundle multiple attack vectors
   - Name: `probe-<target>-<vector>.ts`

   Run each probe and record: pass / fail, failure mode, ticket candidate.

6. If group target AND file type is executable (shell, Ohm, MJS, Python):

   Write probes where the runtime supports it. Skip for declarative files
   (SCSS, SVG, JSON, LilyPond).

7. Update agent handover document.

   ```markdown
   ## Analysis
   - Findings: <count by category>
   - Coverage: <run | skipped>; <N%> if run; untested: <Must/Should/Skip counts>
   - Probes: <run | skipped>; <N probes>; <pass/fail summary>
   - Consumption paths: <verified | unverified paths listed>
   - Subagent model: Opus 4.7
   ```
