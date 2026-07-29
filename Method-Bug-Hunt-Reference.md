# Bug-hunt reference (deep storage)

Reference material for the bug-hunt method chain, held out of the per-hunt
read and fetched by pointer on demand. A bug hunt loads the operational steps
from the `method-bug-hunt-N-*.md` files; the detail an agent needs only
occasionally (a signature's meaning, how to shape a ticket spec) lives here
so the chain stays short enough to load cheaply (Item #1382 deliverable H).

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
