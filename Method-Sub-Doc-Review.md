# Sub-method: Repo-doc review

Bring the `doc/*.md` files into line with the code on this branch. Repo docs
live in the same repository as the code they describe, so they ship in the
same PR. (Contrast the wiki archidocs, which describe the released state and
are updated after merge; see `tests-local/ARCH.md`
§ Repo docs vs archidocs.)

Called in two modes, set by the caller:

- **update** — `method-work.md`, `method-redo-pr.md`. You edit the docs on the
  branch.
- **verify** — `method-publish.md`. You confirm the docs already match; this is
  the gate.

## Steps

This sub-method runs inside the caller's numbered step and records no
checkpoints of its own; the caller's step checkpoint (`work` 11, `redo-pr`
6d, `publish` 5) covers the call.

### 1. Map the change to doc areas

```console
git diff --name-only origin/main...HEAD
git diff --name-only HEAD
git ls-files --others --exclude-standard
```

Build one deduplicated path set from all three commands. Update mode includes
work not yet committed; verify mode includes the branch and current edits.
Map each changed path to a `doc/*.md` file with the table below. A path may
map to more than one doc; include all of them. If nothing maps, record
`doc review: not applicable` and return.

The table is a **heuristic, not exhaustive**. If a path is not listed, read the
file's header and ask which doc describes that area. Whatever it maps to must
then be checked **area-wide**, not just against the diff (step 2).

- `.github/workflows/*` → `doc/CI.md` (also `doc/BUILD.md` for the `lilypond`
  SVG-build workflow; production deploy and PR previews are Netlify-native,
  with no GitHub Actions workflow)
- `.github/scripts/*` → `doc/CI.md`
- `.github/dependabot.yml` → `doc/CI.md`
- `packages/scores/build/*`, `packages/scores/src/**` → `doc/BUILD.md` (the
  score/SVG build, moved to `packages/scores/` by #604; this also covers the
  Ohm grammar at `packages/scores/src/lily/ly-grammar.ohm`)
- `package.json` scripts → `doc/BUILD.md` and/or `doc/TESTING.md` (per the
  script changed)
- `packages/pwa/vite.config.ts` → `doc/BUILD.md` (build) and `doc/TESTING.md`
  (test config)
- `packages/pwa/tsconfig.json`, `.nvmrc` → `doc/BUILD.md` and `doc/CI.md`
- `netlify.toml` → `doc/BUILD.md`
- `packages/monitor/**`, `.github/monitor-series.json` → `doc/MONITOR.md` (the
  build-resource monitor; also `doc/MONITOR-WORKSPACE.md` for the
  workspace-monitor feature area)
- `packages/pwa/src/test/*`, `packages/scores/test/*`,
  `packages/pwa/playwright.config.ts`, `packages/pwa/e2e/*` → `doc/TESTING.md`
- `packages/pwa/eslint.config.js`, prettier config → `doc/CONTRIBUTING.md`
  (code style)
- branching / PR / commit / component conventions → `doc/CONTRIBUTING.md`

### 2. Read each mapped doc in full and check it AREA-WIDE

For every mapped `doc/X.md`, read the whole file and check all of it against
the current state of that area — **not only the lines this branch changed**.
Touching one workflow means re-reading all of `doc/CI.md` against everything in
`.github/workflows/`. Look for three things:

- a new code artefact with no doc entry at all (the easiest to miss);
- a description that no longer matches what the code does;
- a doc entry for something the code no longer has.

The diff tells you *which* docs to open. It does not tell you what is stale
inside them; only reading the whole doc against reality does that.

**One deliberate omission, so the first check above does not "fix" it.**
`doc/CONTRIBUTING.md` does not document the `needs-triage` label, and that is
intended, not a gap. The label is set automatically by the `.github` issue
forms on an externally-filed ticket, the speculative external-feedback path
that has no users yet; the feature is deliberately silent, so do not add it to
`doc/CONTRIBUTING.md` during a review. (What the label MEANS for an agent, that
a ticket carrying it is held until a maintainer assesses Type, Area and
Difficulty, is a separate rule and lives with the methods that read labels.)

### 3. Reconcile

- **update mode** — edit `doc/X.md` to match. Leave
  the edits uncommitted; the caller's commit step takes them in with the code.
- **verify mode** — the docs should already match. If they do, pass. If you
  find drift, the upstream update was skipped: make the fix and
  commit it on the branch (a local commit, no lock — the same lock-free
  practice as every sibling's branch commit), and record the upstream miss in
  your report back to the caller so the skip is visible (publish carries it
  to the child method's retrospective). Abort back to `work`/`redo-pr` only
  when the drift shows the *code* is wrong, not when only the doc lags.

### 4. Record the outcome

For each mapped doc, record `updated` or `no change needed`; in verify mode also
note any upstream miss. Return to the caller.
