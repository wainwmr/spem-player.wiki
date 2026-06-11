# Method: Bug Hunt — 3 Analyse

Static analysis, coverage (conditional), probes (conditional), and
consumption-path verification. Updates HANDOVER with findings.

## Steps

This method is **T18-gated**: at the **end of every step**, record the
transition under this method's own name (the bug-hunt phase is in the method
name, the step number is local):

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "<n-1 Title>" --to-step "<n Title>"
```

The first checkpoint uses the re-init form (`--step "1 Read target"`, no
`--from-step`). This method holds **no workspace lock** — it reads source,
runs coverage, and writes local probe and HANDOVER files, but pushes nothing
to origin, so every checkpoint is the lockless form (`--method` is required so
the call records with no lock held). On a failed step, do not checkpoint — fix
and re-run it.

Steps 5 (coverage) and 6 (probes) are **conditional**. A step whose condition
does not hold is a no-op that still **completes** and still records its
checkpoint, so the sequence stays intact for the next step's gate.

### 1. Read target file(s) end to end

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --step "1 Read target"
```

### 2. Use the architecture sub-page to scope the analysis

The sub-page was loaded in `1 start`.

- What invariants must hold?
- What are the known fragile areas?
- What cross-file interactions exist?
- For group targets: read the architecture sub-page section for this group
  type to determine what cross-file consistency checks apply.
- If the sub-page is missing or a stub: fall back to Architecture.md table
  notes. Flag the gap to the user — it is a signal to write the sub-page.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "1 Read target" --to-step "2 Scope from arch"
```

### 3. For each finding, document

- Category: bug / tooling bug / refactor / investigation
- Location: file, line, function
- Description: what the code does now
- Circumstance: exact conditions for failure
- User-reproducible: yes / no / only programmatically

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "2 Scope from arch" --to-step "3 Document findings"
```

### 4. Consumption-path verification

Trace how file(s) are invoked (package.json script, import, CI, manual).

- For group targets: verify which files are consumed, which are orphaned.
- Document unverified paths as investigation items.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "3 Document findings" --to-step "4 Consumption path"
```

### 5. Coverage run (per-file AND risk >= medium)

```console
pnpm exec vitest run --coverage
```

Or targeted:

```console
pnpm exec vitest run --coverage src/test/<file>.test.ts
```

Report coverage percentages and untested branches. Categorise gaps:
Must / Should / Skip.

Update HANDOVER Current step: 5 (coverage run).

If the condition (per-file AND risk >= medium) does not hold, this step is a
no-op — still record its checkpoint.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "4 Consumption path" --to-step "5 Coverage run"
```

### 6. Probe writing (per-file AND risk = high)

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

If the condition (per-file AND risk = high) does not hold, this step is a
no-op — still record its checkpoint.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "5 Coverage run" --to-step "6 Probe writing"
```

### 7. Update HANDOVER

In the Survey block update Coverage and Probes decisions. In a Findings
block (add if not present), list all findings by category. Include
consumption-path notes and coverage/probe results.

Update Submethod timings: Analyse timestamp.

The Findings block is the whole output of analyse — classify and ticket read
from it. Do not record the checkpoint until it is written to HANDOVER.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "6 Probe writing" --to-step "7 Update HANDOVER"
```
