# Method: Bug Hunt — 3 Analyse

Static defect analysis, coverage (conditional), probes (conditional),
consumption-path verification, Windows anti-pattern screening, and the four
improvement lenses (Performance, Simplify, Maintainability, Reuse) — the
universal sweep on any agent, the in-housed toolkit reviewers gated on
`has-vera`. Writes findings to the findings file `temp/findings-<AGENT>.md`.

## Finding record format

Every finding this method produces — a defect (step 4), an improvement-lens or
design-lens finding (step 8) — is recorded as one **finding record** in the
findings file `temp/findings-<AGENT>.md`, so classify reads named fields rather
than inferring them from prose. One record per finding:

```text
### F<N>
- Kind: defect | improvement | design
- Lens: defect-screen | Performance | Simplify | Maintainability | Reuse | Design
- Location: file:line / function, or "cross-cutting: <area>" for a design finding
- Claim: what the code does now, or the design observation
- Circumstance: defect — trigger + reachability (+ user-reproducible: yes/no/only-programmatically); improvement/design — the status-quo cost
- Qualifier: Q5 | Q6 | Q7 | none | n/a
- Concerns: ?            # populated by classify (perf/simp/maint or data/security/crash) or `none`
- Evidence: the concrete observation, and the tool that supports or refutes it
- Proposed: fix / refactor / design-change shape (if known)
```

`Kind`, `Location`, `Claim`, `Qualifier`, `Evidence`, and `Concerns` are required
and machine-checked by `scripts/validate_findings.py` at the analyse->classify
seam (classify step 1). `Qualifier` is the #484 hook for a not-broken finding
(Q5 Performance / Q6 Simplify / Q7 Maintainability, or `none` if it qualifies
under none); a defect uses `n/a` (it routes by broken-ness, not #484).
`Concerns` is the set of board concern labels the finding carries; at analyse
time write `?` and let classify/ populate it from the qualifier
(`perf`/`simp`/`maint`) or harm-floor hits (`data`/`security`/`crash`). Keep the field names
exactly as above — the validator and classify both key on them.

## Steps

This method is **T18-gated**: at the **end of every step**, record the
transition under this method's own name (the bug-hunt phase is in the method
name, the step number is local):

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "<n-1 Title>" --to-step "<n Title>"
```

The first checkpoint uses the re-init form (`--step "1 Read target"`, no
`--from-step`). This method holds **no workspace lock** — it reads source,
runs coverage, and writes local probe, findings, and handover files, but pushes
nothing to origin, so every checkpoint is the lockless form (`--method` is required so
the call records with no lock held). On a failed step, do not checkpoint — fix
and re-run it.

Steps 2 (anti-pattern grep), 6 (coverage), and 7 (probes) are **conditional**;
step 9 (toolkit reviewers) is **capability-gated** on `has-vera`. A step whose
condition does not hold — or whose capability is absent — is a no-op that still
**completes** and still records its checkpoint, so the sequence stays intact for
the next step's gate. A capability-skipped step 9 additionally **marks the skip**
in the report (see step 9), so a lighter hunt is never mistaken for a full one.

### 1. Read target file(s) end to end

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --step "1 Read target"
```

### 2. Windows anti-pattern grep

Run the maintained anti-pattern screen when the target is a Node/build script,
TypeScript source, Python script, shell script, PowerShell script, or a JSON
config (the screen scans `.js/.ts/.mjs/.cjs/.py/.sh/.ps1/.json`, so `package.json`
is in scope, and W11 below targets it). The list is mechanical; it catches
POSIX-tolerant, Windows-wrong patterns that visual review misses.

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

- **W04** `fileURLToPath` or `file://` strings without drive-letter handling. The canonical `fileURLToPath(import.meta.url)` is drive-letter-safe and is excluded.
- **W05** strict `mtime` comparisons used as cache/test gates — NTFS timing
  spread causes flakes.

- **W06** recursive deletes that may follow junctions or symlinks out of the
  tree.

- **W08** package-runner builtin collisions — script names like `ci` that
  shadow runner commands (`pnpm ci`).

- **W09** renamed guarded directories (`node_modules.something`) that escape
  name-anchored ignore/exclude/watcher rules.

- **W10** `import.meta.url === pathToFileURL(argv[1]).href` main-module check
  without `realpath` — Node realpaths the ESM entry URL but not `argv[1]`, so a
  junction/symlink/subst component makes the guard silently no-op. Suppressed
  when `realpath` appears in the file.

- **W11** unquoted path glob in an npm-script value
  (`"x": "tool run dir/*.ts"`) — Windows cmd does not expand it, so the tool
  receives the literal glob and matches nothing. A glob inside escaped quotes
  (handed to a tool that globs itself) is safe and not flagged. First seen at
  #548 (fixed by #597 with a vitest substring filter), silently regressed by
  #600's package move; a heuristic, so triage each hit against whether the tool
  globs internally.

(There is no **W07**: it was retired for producing only false positives; the
numbering gap is deliberate — the other signatures keep their original numbers.)

Record any matches in the findings file as finding records: use `Kind: defect` when the pattern is demonstrably broken on Windows (a bug or tooling bug), otherwise `Kind: improvement` or `Kind: design` with the appropriate `#484` Qualifier. Do not use `Kind: investigation`; the finding-record format has no such Kind. An unsettled match is recorded with the best available Kind and routed to Investigation by `isitabug` only if it cannot be classified in one pass.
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

### 4. For each defect finding, document

Record each defect using the **Finding record format** above, with
`Kind: defect` and `Lens: defect-screen`. The defect-specific fields map in:
`Location` is the file:line / function; `Claim` is what the code does now;
`Circumstance` is the exact failure trigger and its reachability, ending with
user-reproducible (yes / no / only programmatically); `Qualifier` is `n/a` (a
defect routes by broken-ness, not the #484 qualifier). A finding that is real
but **not broken** is not a defect — record it under the improvement or design
lens in step 8 instead.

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

Determine the package from the target path:

- `packages/pwa/**` → `@spem/pwa`
- `packages/scores/**` → `@spem/scores`

Run the package's test suite with coverage:

```console
pnpm --filter <package> exec vitest run --coverage
```

To target specific test file(s), pass the package-root-relative path. The
`--filter` changes the working directory to the package root, so repo-root paths
do not resolve:

```console
# @spem/pwa target
pnpm --filter @spem/pwa exec vitest run --coverage src/test/<file>.test.ts

# @spem/scores target
pnpm --filter @spem/scores exec vitest run --coverage test/<file>.test.ts
```

**Test-file targets need an exclude override.** `packages/pwa/vite.config.ts`
excludes `**/test/**` from coverage instrumentation, so the commands above
report 0%/empty when the hunt target itself lives under a test directory.
Scope the include to the target and replace the exclude list on the CLI
(CLI flags replace the config lists, they do not merge):

```console
pnpm --filter @spem/pwa exec vitest run --coverage --coverage.include="src/test/<target-file>" --coverage.exclude="**/node_modules/**"
```

(Verified on the helpers.ts hunt, 2026-07-07.)

For a subprocess-driven integration spec (the code under test runs in spawned
children, e.g. `packages/scores/test/*.integration.test.ts`), instrumented
coverage of the spec file itself is not meaningful: skip the run by judgement
and record the skip with that reason in the Survey block (the
buildScores.integration hunt, 2026-07-08).

Report coverage percentages and untested branches. Categorise gaps:
Must / Should / Skip.

If the condition (per-file AND risk >= medium) does not hold, this step is a
no-op — still record its checkpoint.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "5 Consumption path" --to-step "6 Coverage run"
```

### 7. Probe writing (per-file AND risk = high)

Write probe scripts in `probes/` — one probe per attack vector. Attack
vectors come from unmapped markers and uncovered branches.

Force extremes: null, empty, maximum, concurrent calls.

**Covered-but-unasserted blind spot.** Probes derive from UNCOVERED branches and are structurally blind to COVERED-but-unasserted code; that class is caught by the `has-vera` reviewers, not the probe. Do not build mutation-style probing to close it — that is explicitly out of scope.

#### Probe conventions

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

- **Real-browser (Playwright) probes, for what jsdom cannot observe.** When an
  attack vector turns on real-browser behaviour (focus semantics, keyboard
  activation, cross-handler ordering, computed style), author the probe as
  `probes/probe-<vector>.spec.ts` (the canonical copy), importing `test`/`expect`
  from the e2e page-errors fixture (`./helpers/page-errors` — the import
  resolves once the probe is copied beside it). Playwright collects only from
  its `testDir`, so to run: copy the file into `packages/pwa/e2e/`, run
  `pnpm exec playwright test --project=chromium probe-<vector>.spec.ts` from
  `packages/pwa`, and delete the e2e copy immediately after the run — a probe
  left in `e2e/` runs in every future e2e pass. The `.spec.ts` name is safe in
  `probes/`: the vitest roots are the packages, so `probes/` is outside
  unit-test collection (the #603/#491 hazard was pre-monorepo).
- Quantify memory findings (before/after counts, not just "leaks")
- Clean up DOM state between probes
- One assertion per probe; do not bundle multiple vectors

For group targets where file type is executable (shell, ohm, MJS, Python):
write probes where the runtime supports it.

Record each probe result: pass/fail, ticket candidate, failure mode.

If the condition (per-file AND risk = high) does not hold, this step is a
no-op — still record its checkpoint.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "6 Coverage run" --to-step "7 Probe writing"
```

### 8. Improvement-lens sweep (universal — any agent)

Beyond defects, actively look for ways to make the code **better**, through four
lenses. This sweep runs on **any agent** — no toolkit needed. Scale depth by
treatment and risk: a per-file high-risk target gets the full sweep, a group or
low-risk target a light scan. A lens that surfaces nothing records **"none"** —
do not manufacture a finding to fill a lens. The evidence rule below is what
keeps this a thinking prompt, not a rote checklist.

**Evidence at hunt time.** Record every improvement finding ticket-ready using
the **Finding record format** above, with `Kind: improvement` and the lens name
in `Lens`: name the **#484 qualifier** it satisfies (Q5 Performance / Q6 Simplify
/ Q7 Maintainability — see `doc/CONTRIBUTING.md` § Principles and
`tests-local/what-is-a-bug.md`), the **concrete evidence**, and the **tool** that
supports or refutes it. A finding that carries no qualifying evidence is
refactor-report-only (RR-TD), not a ticket — record it as such; do not inflate it.
"Feels cleaner", or a win you would need a benchmark to believe, does not qualify. Cosmetic or legacy-style findings (for example `var` vs `let`, or formatting the code already tolerates) are **not** lens findings — they are False-Positive-by-construction, because `doc/CONTRIBUTING.md` § Code Style holds to the existing patterns in a file rather than re-standardising legacy code; do not record them. **Merge duplicates into one record:** the same code surfacing under two lenses, or raised by both this sweep and a step-9 reviewer, is a single finding tagged with its strongest qualifier, not several.

The four lenses:

- **Performance (Q5 — name the waste).** Profile, don't guess (Knuth). Look for:
  bundle bloat / missing dynamic-`import()` boundaries (Vite build output,
  `vite-bundle-visualizer`); layout thrashing (interleaved DOM read/write in
  `MusicScore` / `MusicCanvas` / `MusicControls`); redundant recomputation (e.g.
  repeated `getBars()` parsing, recomputed SVG transforms per frame);
  service-worker cache-strategy mismatches. `spem-performance` (step 9) covers
  this lens at every per-file tier (2026-07-17); the targeted probe (step 7
  conventions) remains the sizing tool when a win is in doubt. Evidence: the specific waste and why the saving is
  perceptible (responsiveness, build/CI time, bundle size).

- **Simplify (Q6 — count the reduction).** Fowler's code-smell catalogue is the
  playbook (duplication, long method, large class, primitive obsession,
  switch-on-type, feature envy, data clumps). Run `knip`
  (`pnpm --filter @spem/pwa run check:unused`) for dead code / unused exports / unused deps, and
  `dependency-cruiser` (`pnpm --filter @spem/pwa run check:deps`) for coupling. Apply the rule of
  three for duplication: copy-paste the same logic three times before extracting
  a shared helper. Evidence: a countable drop — "extract the bar-lookup into one
  helper, removing 4 call sites and 18 lines"; "remove 3 unused exports (knip)".

- **Maintainability (Q7 — name the future risk removed).** Comment accuracy
  (each comment a defect candidate, not a density metric); naming that hides
  intent (`bar` / `barno` / `bartime`); behaviour-pinning tests for invariants
  (use the step 6 coverage gaps); type design (`any` leakage, impossible states
  representable). Evidence: the specific future risk removed — "a 140-bar
  boundary test means a refactor cannot silently extend the range".

- **Reuse / build-vs-buy (Q5/Q6/Q7 — name the library and the trade-off).** Spot
  homegrown reimplementations of solved problems (URL parsing, date/math,
  deep-clone, state patterns). Adopt a library **only** when it removes
  significant code, is well-maintained, and the dependency cost (bundle, security
  surface, licence, API stability, migration) is justified — a small wrapper
  often beats a dependency. Evidence: name the library, the code it removes, and
  the trade-off; map to whichever qualifier the change satisfies (remove
  complexity -> Q6, safer updates -> Q7, smaller bundle -> Q5). If none applies,
  RR-only.

#### The design lens (zoom out — fresh attention)

The four lenses above hunt the file's lines. The design lens steps back to the
file's **role in the system**. Run it as a deliberate, separate pass with fresh
attention — not blended into the line-level defect screen, which is the failure
mode that keeps design wins from surfacing. Risk-gated like coverage and probes:
run the full design lens on a per-file target at risk >= medium; on a low-risk or
group target, a light scan, or skip. Record each finding with `Kind: design`.

Three questions:

- **Should this exist?** Does this module, abstraction, or file earn its place,
  or could it be removed, inlined, or merged? (Redundant structure at the design
  level, not dead lines.)

- **Better shape?** Is this the right decomposition — right boundaries, right
  responsibilities? Should several things be one, or one be several?
  (Re-architecture.)

- **Strengthen via build-vs-reuse?** At the subsystem level, should a homegrown
  reimplementation be replaced by a well-chosen library, or a heavyweight
  dependency by a small bespoke piece? (The Reuse lens, zoomed out from a
  function to a subsystem.)

**Sprawl guard (#1012).** A design pass that proposes nothing worth its cost is a
valid and common outcome — record `Design lens: none` and move on. Do not
manufacture a re-architecture to fill the lens; a speculative rewrite is worse
than none.

**A broken design observation is a defect, not a design finding.** If the design
lens surfaces a behaviour that is actually broken (the structure causes a failure
users hit), record it as `Kind: defect` (`Lens: defect-screen`), capturing the
design implication in `Claim` / `Proposed` — not `Kind: design`. Set the right
`Kind` at record time so classify never has to re-route it.

**Routing** follows `tests-local/what-is-a-bug.md`: a #484-qualifying improvement
**or design** finding is Ticketable-TD (a board `tech debt` ticket; use the
Architectural spec template when a design change is structural); a non-qualifying
one is RR-TD (refactor-report-only). This is the archidoc<->RR boundary (#355 /
principle 4) — the per-file finding lives in the refactor report; only a
qualifying one earns a board ticket. A design question you cannot settle in one
pass (does anything consume this? what is the migration cost? is the library
actually better?) is an **Investigation**, not a guess. (Defects from steps 2-7,
and a broken observation surfaced by any lens, route as before: real + broken ->
bug / tooling bug.)

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "7 Probe writing" --to-step "8 Improvement lenses"
```

### 9. Toolkit-enriched reviewers (risk-gated, capability-gated on `has-vera`)

The in-housed reviewers (`tests-local/reviewers/vendored/`, Item #1060: the
six vendored toolkit definitions plus our adopted `spem-performance` and
`spem-domain`) sharpen the defect screen and all four lenses, but they are
**additive, never load-bearing**: a hunt without them is lighter, not invalid.

Read the treatment and risk level from the HANDOVER Target/Survey block (set in
`method-bug-hunt-1-start.md` step 5 and `method-bug-hunt-2-survey.md` step 4).
Select the reviewer set by treatment and risk, mirroring the coverage/probe gating:

- **per-file AND risk = high** — run all eight reviewers.
- **per-file AND risk = low/medium** — run six: `spem-code-reviewer`,
  `spem-type-design-analyzer`, `spem-silent-failure-hunter`, `spem-domain`,
  `spem-performance` and `spem-comment-analyzer`. The last two were added by
  the retro-detection revision (Andrew, 2026-07-17): over 18 blind runs they
  were the two highest-yield lenses in the set, and `spem-comment-analyzer`
  had barely run before. `spem-code-simplifier` stays high-tier only.
- **`spem-domain` runs at every per-file tier** (Andrew, 2026-07-17,
  closing the "hunt step 9 unchanged for now" deferral on Item #245): it is
  built from this project's own mined defect classes, and its admission
  evidence (three real defects found at ~zero false-positive cost) is the
  strongest of any reviewer we own. Detection stays additive; the cold
  gates still judge every candidate.

- **Test-file target — always add `spem-pr-test-analyzer`**, on top
  of whatever the risk rule above selects, regardless of risk. For a test file it
  is the load-bearing lens (test-coverage quality), but the risk calibration is
  built around the *source* file under test, so a test file routinely lands
  low/medium, exactly where the cascade would otherwise gate the reviewer out
  (hand-adding it surfaced the load-bearing findings, 2026-06-23). A test file
  matches `*.test.ts`, `*.spec.ts`, `*.test.mjs`, or a path under a test directory
  (`packages/*/test/`, `packages/pwa/e2e/`). At high risk the full eight already
  include it, so this only changes the low/medium case (the six above, plus
  spem-pr-test-analyzer).

- **group-*/shallow target** — run no reviewers, unless the target's entry in
  `tests-local/bughunt-list.json` carries `"reviewers_opt_in": true` (a
  code-like group; only `ci` today; Andrew, 2026-07-17) — an opted-in group
  selects as per-file low/medium. Without the opt-in, this skip is the group track per the insurance rule (`method-bug-hunt.md` and `ARCH.md` § Defect-detection insurance): `group-*` targets are recorded as universal-lens-only, so a zero-finding result is not an insured clean. Mark it with the `Toolkit reviewers SKIPPED (group/shallow target)` line below.

Then gate on the capability:

```console
python ~/.local/bin/capability.py <AGENT> has-vera
```

**Reviewer list** (run the selected subset):

- `spem-code-reviewer` -> defect screen (general correctness — the hunt's
  missing bug lens, added by Item #1060).

- `spem-code-simplifier` -> Simplify (complexity, clarity).
- `spem-comment-analyzer` -> Maintainability (comment accuracy).
- `spem-type-design-analyzer` -> Maintainability (types, invariants).
- `spem-pr-test-analyzer` -> Maintainability (test-coverage quality).
- `spem-silent-failure-hunter` -> defect lens (swallowed errors) and
  Maintainability.

- `spem-performance` -> Performance (Q5: named waste, perceptible saving; our
  own adopted definition, Item #1060 step 4, 2026-07-04). Every per-file tier
  (retro-detection revision, Andrew, 2026-07-17); the step-8 probe still runs.
- `spem-domain` -> defect screen (the project's own domain invariants and
  mined defect classes; ours, Item #245 Phase 2b, admitted 2026-07-04).
  Every per-file tier.

**Exit 0 (has-vera) and the selected set is non-empty:** run the selected
reviewers against the target and fold their findings into the findings file,
with the same evidence stamp as step 8.

**How you run them differs by family, and the registry names are NOT the
filenames.** The list above gives each reviewer's registry name; the vendored
file drops the `spem-` prefix, except our own two adopted definitions, which
keep it. So `spem-code-reviewer` is
`tests-local/reviewers/vendored/code-reviewer.md`, while `spem-domain` is
`tests-local/reviewers/vendored/spem-domain.md`.

- **Claude family:** spawn each selected reviewer as a subagent by its registry
  name; the worktree's `.claude/agents` junction registers them.

- **Kimi family:** spawn by registry name too, where the session carries the
  agent-spec registration (headless workers launched via `--agent-file`;
  worktree copies seeded by `seed_kimi_agents.py`). Where it does not (panels),
  spawn a generic built-in subagent (`coder`) with a pointer prompt: read the
  persona from `tests-local/reviewers/vendored/<file>.md`, read the target, and
  return findings in the persona's format. Both routes are fresh-context spawns
  — record `spawned`, not `hand-applied`; the mechanism is
  `tests-local/reviewers/README.md`. Run them in parallel where the method's
  fan-out guard allows.

**Namespaced reviewer scratch.** Each spawned reviewer that writes any
scratch, probe, or working file must use its own directory under
`temp/bughunt-runs/<target>-<date>/reviewers/<name>/` (where `<name>` is the
registry name, e.g. `spem-code-reviewer`, and `<target>-<date>` is the hunt's
run directory). Do not write to `probes/`, `temp/`, or any other shared
location without the per-reviewer namespace. This keeps parallel reviewers from
overwriting each other's files and scopes the tidy delete to the run.

**Record what actually ran, and skip loudly.** Name each reviewer applied, and
how, in the report's `Reviewers:` header field (the insurance record; format and
examples in `method-bug-hunt-6-report.md` step 2). Spawning gives an independent
fresh-context review; hand-applying is the hunting agent re-reading its own work
through the reviewer's prompt, which is weaker and self-anchored, so the field
distinguishes them rather than blurring both into "reviewed". A reviewer you cannot invoke or
apply is a skip, not a pass: mark `Toolkit reviewers SKIPPED (<reason>)` in the
report, the same marker the group track uses above. The step still completes and
still records its checkpoint (the no-op rule in this method's preamble); what it
must never do is pass silently, leaving a lighter hunt to read as an insured
one.

**Exit non-zero (no `has-vera`), or the selected set is empty (group/shallow
target):** skip the reviewers. The step still **completes** and records its
checkpoint (a capability- or risk-no-op), but **mark the skip** in the findings
file so the hunt is not mistaken for full. Add exactly one of these single lines:

```text
Toolkit reviewers SKIPPED (has-vera=false) — universal lenses complete; re-run on a has-vera agent with per-file high-risk to add spem-code-reviewer / spem-code-simplifier / spem-comment-analyzer / spem-type-design-analyzer / spem-pr-test-analyzer / spem-silent-failure-hunter / spem-performance.
```

```text
Toolkit reviewers SKIPPED (group/shallow target) — universal lenses complete.
```

A Kimi-family hunt is therefore always possible (every universal step runs) and
explicitly re-runnable for the toolkit enrichment.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "8 Improvement lenses" --to-step "9 Toolkit reviewers"
```

### 10. Write findings and update survey

Write all findings to the findings file `temp/findings-<AGENT>.md` as **finding
records** (the **Finding record format** above — one `### F<N>` block per finding,
`Kind` defect / improvement / design), and add the step-9 toolkit-skip marker when
it applies. Include consumption-path notes, anti-pattern grep results, and
coverage/probe results. In the handover Survey block, update the Coverage and
Probes decisions.

Update Submethod timings: Analyse timestamp.

The findings file is the whole output of analyse — classify, ticket, report, and
tidy read from it. Do not record the checkpoint until it is written to the
findings file.

```console
python ~/.local/bin/lock.py update <AGENT> --method bug-hunt-3-analyse --from-step "9 Toolkit reviewers" --to-step "10 Write findings and update survey"
```
