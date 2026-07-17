# Bug-hunt reference (deep storage)

Reference material for the bug-hunt method chain, held out of the per-hunt
read and fetched by pointer on demand. A bug hunt loads the operational steps
from the `method-bug-hunt-N-*.md` files; the detail an agent needs only
occasionally (a signature's meaning, how to write a probe, how to shape a
ticket spec) lives here so the chain stays short enough to load cheaply
(Item #1382 deliverable H).

No method loads this file in bulk. Each entry is reached by the one-line
pointer left in the method step it came from. When you move or rename an entry
here, sweep the pointers that cite it (`AGENTS-LOCAL.md` § Workspace
coordination, the doc-sweep rule).

## Windows anti-pattern signatures

The human-readable gloss for the signatures reported by
`scripts/grep_windows_antipatterns.py` (`method-bug-hunt-3-analyse.md` step 2).
The script carries the live signatures; this catalogue is the meaning behind a
reported code. Add a new one for every Windows/platform-divergence incident
that closes the loop.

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

## Probe conventions

The conventions for writing probe scripts (`method-bug-hunt-3-analyse.md`
step 7, which fires only on a per-file target at high risk).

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

## Ticket specification template

The 11-section specification template (`method-bug-hunt-5-ticket.md` step 1c).

1. Title (≤ 12 words, verb-first) — for a **bug**, the user-facing symptom; for a
   **tooling bug**, the developer-perceptible breakage (broken build / test / CI)

2. Symptom — for a **bug**, sensory language ("the user sees / hears / cannot");
   for a **tooling bug**, what is broken now and how it is observed (CI red, a
   test that passes vacuously, etc.)

3. Steps to reproduce
4. Expected behaviour
5. Actual behaviour
6. Affected files (with line numbers)
7. Root cause hypothesis
8. Test code (failing test that proves the bug)
9. Acceptance criteria (observable, not implementation-specific)
10. Risk and scope (what else might this touch?)
11. Notes (Mark's context, related tickets, open questions)

For a **ticketable tech-debt** finding, adapt the template: the symptom is the
performance, complexity, or maintainability cost (not a user-visible failure),
and section 8 is a characterisation test or "N/A" where no failing test applies.
