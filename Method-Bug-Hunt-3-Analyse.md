# Method: Bug Hunt — 3 Analyse

Static analysis, coverage (conditional), probes (conditional),
consumption-path verification, and Windows anti-pattern screening. Updates
HANDOVER with findings.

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

Steps 2 (anti-pattern grep), 6 (coverage), and 7 (probes) are **conditional**.
A step whose condition does not hold is a no-op that still **completes** and
still records its checkpoint, so the sequence stays intact for the next step's
gate.

### 1. Read target file(s) end to end

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --step "1 Read target"
```

### 2. Windows anti-pattern grep

Run the maintained anti-pattern screen when the target is a Node/build script,
TypeScript source, shell script, or PowerShell script. The list is mechanical;
it catches POSIX-tolerant, Windows-wrong patterns that visual review misses.

```console
python scripts/grep_windows_antipatterns.py <target>
```

Maintained signatures (add a new one for every Windows/platform-divergence
incident that closes the loop):

- **W01** `new URL(process.argv[1], ...)` main-module check broken on Windows
  drive letters.
- **W02** module-level `import ... from "virtual:*"` outside mocks — virtual
  modules leak into runtime code.
- **W03** `exec`/`spawn` of an extensionless executable path — PATHEXT skips it
  on Windows.
- **W04** `fileURLToPath` or `file://` strings without drive-letter handling.
- **W05** strict `mtime` comparisons used as cache/test gates — NTFS timing
  spread causes flakes.
- **W06** recursive deletes that may follow junctions or symlinks out of the
  tree.
- **W07** case-sensitive `Set`/`Map` membership or `in { ... }` checks on
  case-insensitive filesystems.
- **W08** package-runner builtin collisions — script names like `ci` that
  shadow runner commands (`pnpm ci`).
- **W09** renamed guarded directories (`node_modules.something`) that escape
  name-anchored ignore/exclude/watcher rules.

Record any matches in the Findings block as **investigation** items (or
**bug**/**tooling bug** if the pattern is demonstrably reached on Windows).
Do not record the checkpoint until the grep has run and its results are noted.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "1 Read target" --to-step "2 Anti-pattern grep"
```

### 3. Use the architecture sub-page to scope the analysis

The sub-page was loaded in `1 start`.

- What invariants must hold?
- What are the known fragile areas?
- What cross-file interactions exist?
- For group targets: read the architecture sub-page section for this group
  type to determine what cross-file consistency checks apply.
- If the sub-page is missing or a stub: fall back to Architecture.md table
  notes. Flag the gap to the user — it is a signal to write the sub-page.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "2 Anti-pattern grep" --to-step "3 Scope from arch"
```

### 4. For each finding, document

- Category: bug / tooling bug / refactor / investigation
- Location: file, line, function
- Description: what the code does now
- Circumstance: exact conditions for failure
- User-reproducible: yes / no / only programmatically

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "3 Scope from arch" --to-step "4 Document findings"
```

### 5. Consumption-path verification

Trace how file(s) are invoked (package.json script, import, CI, manual).

- For group targets: verify which files are consumed, which are orphaned.
- Document unverified paths as investigation items.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "4 Document findings" --to-step "5 Consumption path"
```

### 6. Coverage run (per-file AND risk >= medium)

```console
pnpm exec vitest run --coverage
```

Or targeted:

```console
pnpm exec vitest run --coverage src/test/<file>.test.ts
```

Report coverage percentages and untested branches. Categorise gaps:
Must / Should / Skip.

Update HANDOVER Current step: 6 (coverage run).

If the condition (per-file AND risk >= medium) does not hold, this step is a
no-op — still record its checkpoint.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "5 Consumption path" --to-step "6 Coverage run"
```

### 7. Probe writing (per-file AND risk = high)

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
- **Run jsdom probes for `packages/pwa` targets with the right `NODE_PATH`.**
  `jsdom` lives under `packages/pwa/node_modules`, not the project root. From the
  repo root run `NODE_PATH=packages/pwa/node_modules node probes/probe-<vector>.cjs`;
  alternatively run the probe from inside `packages/pwa` so `require("jsdom")` resolves.
- Quantify memory findings (before/after counts, not just "leaks")
- Clean up DOM state between probes
- One assertion per probe; do not bundle multiple vectors

For group targets where file type is executable (shell, ohm, MJS, Python):
write probes where the runtime supports it.

Record each probe result: pass/fail, ticket candidate, failure mode.

Update HANDOVER Current step: 7 (probes run).

If the condition (per-file AND risk = high) does not hold, this step is a
no-op — still record its checkpoint.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "6 Coverage run" --to-step "7 Probe writing"
```

### 8. Update HANDOVER

In the Survey block update Coverage and Probes decisions. In a Findings
block (add if not present), list all findings by category. Include
consumption-path notes, anti-pattern grep results, and coverage/probe results.

Update Submethod timings: Analyse timestamp.

The Findings block is the whole output of analyse — classify and ticket read
from it. Do not record the checkpoint until it is written to HANDOVER.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "7 Probe writing" --to-step "8 Update HANDOVER"
```
