# Method: Bug Hunt — 3 Analyse

Static analysis, coverage (conditional), probes (conditional), and
consumption-path verification. Updates HANDOVER with findings.

## Steps

1. Read target file(s) end to end.

2. Use the architecture sub-page (loaded in step 1 start) to scope the analysis.

   - What invariants must hold?
   - What are the known fragile areas?
   - What cross-file interactions exist?
   - For group targets: read the architecture sub-page section for this group
     type to determine what cross-file consistency checks apply.
   - If the sub-page is missing or a stub: fall back to Architecture.md table
     notes. Flag the gap to the user — it is a signal to write the sub-page.

3. For each finding, document.

   - Category: bug / tooling bug / refactor / investigation
   - Location: file, line, function
   - Description: what the code does now
   - Circumstance: exact conditions for failure
   - User-reproducible: yes / no / only programmatically

4. Consumption-path verification.

   Trace how file(s) are invoked (package.json script, import, CI, manual).

   - For group targets: verify which files are consumed, which are orphaned.
   - Document unverified paths as investigation items.

5. Coverage run (per-file AND risk >= medium).

   ```console
   pnpm coverage
   ```

   Or targeted:

   ```console
   pnpm exec vitest run --coverage src/test/<file>.test.ts
   ```

   Report coverage percentages and untested branches. Categorise gaps:
   Must / Should / Skip.

   Update HANDOVER Current step: 5 (coverage run).

6. Probe writing (per-file AND risk = high).

   Write probe scripts in `probes/` — one probe per attack vector. Attack
   vectors come from unmapped markers and uncovered branches.

   Force extremes: null, empty, maximum, concurrent calls.

   **Probe conventions:**
   - Use `.cjs` extension for all probe scripts. The project has
     `"type": "module"` in `package.json`; `.js` files are treated as ESM
     and `require()` is unavailable. See `probes/README.md`.
   - Copy the appropriate template from `tests-local/`
     (`probe-template-logic.cjs` or `probe-template-jsdom.cjs`) and rename to
     `probes/probe-<vector>.cjs`.
   - Use jsdom where DOM is needed; note jsdom limitations inline
   - Quantify memory findings (before/after counts, not just "leaks")
   - Clean up DOM state between probes
   - One assertion per probe; do not bundle multiple vectors

   For group targets where file type is executable (shell, ohm, MJS, Python):
   write probes where the runtime supports it.

   Record each probe result: pass/fail, ticket candidate, failure mode.

   Update HANDOVER Current step: 6 (probes run).

7. Update HANDOVER.

   In the Survey block update Coverage and Probes decisions. In a Findings
   block (add if not present), list all findings by category. Include
   consumption-path notes and coverage/probe results.

   Update Submethod timings: Analyse timestamp.
