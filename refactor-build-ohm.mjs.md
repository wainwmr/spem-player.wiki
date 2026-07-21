# Refactor report — build-ohm.mjs

- **Generated:** 2026-07-04 17:14 UTC
- **Updated:** 2026-07-21 ([#755](https://github.com/wainwmr/spem-player/issues/755) was closed not-planned 2026-07-12 under a verdict since withdrawn; re-judged and REOPENED 2026-07-21, so TD 1-3 are Ticket: Tech Debt. Item [#1414](https://github.com/wainwright1000/spem-tools/issues/1414))
- **Commit:** 7f314e3
- **Scope:** `packages/scores/build/build-ohm.mjs` (was `packages/pwa/build/`; corrected 2026-07-21 after the monorepo move)
- **Target file hash:** 5db2590ad16a9c74dae1d0a5fde31b823f12d5fbc6a18bb719db043fd62a40d9
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 4
- Investigations: 0
- False Positives: 2
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 1 (since closed not-planned and reverted to RR-only, 2026-07-12)
- Audited: 2026-07-04

## File-level summary

The `build:ohm` CRLF guard ([#648](https://github.com/wainwmr/spem-player/issues/648)): normalises `packages/pwa/src/ohmjs/ly-grammar.ohm` to LF before `npx ohm generateBundles` compiles it, so a CRLF working copy cannot bake `\r\n` into the bundle's `source` literal. Exports pure helpers `toLf`/`ensureLf` and runs the normalisation only under a main-module check, so the test suite can import the helpers without side effects. Consumed by `package.json` `build:ohm` (chained into `prebuild` and `check`); sole importer is `ohm-build-normalise.test.ts`. The hand-written sibling declaration `build-ohm.d.mts` types the TS test import (findings on it are recorded here; it has no separate report). Created by PR [#667](https://github.com/wainwmr/spem-player/pull/667). This report was created by the 2026-07-04 hunt of the test file (canonical-home rule); the file is reviewer-covered by that hunt.

## Code character

Small (46 lines), deliberate, Windows-aware: explicit node: imports for lint cleanliness, `pathToFileURL` for the drive-letter-safe main check, `generateBundles` kept in the npm script to avoid the PATHEXT trap, and a rewrite log so a triggered guard is a visible event (Vera 648-01).

## Markers and attack vectors

- No TODO/FIXME/HACK markers in the file.
- Attack vectors examined: uncovered main-block lines (coverage), the Windows anti-pattern screen, and the four toolkit reviewers' claims.

## Test coverage

81.25% statements, 62.5% branch, 100% functions via `ohm-build-normalise.test.ts` (scoped v8 run, 2026-07-04). Uncovered lines 38-44 are the whole main-module block: guard condition, grammar path resolution, `ensureLf` on the real grammar, rewrite log. Was ticketed ([#755](https://github.com/wainwmr/spem-player/issues/755)); that ticket was closed not-planned 2026-07-12 under a verdict since withdrawn, and REOPENED 2026-07-21, so the gap is Ticket: Tech Debt as TD 1.

## Call frequency

Invoked by every `build:ohm` call: `prebuild` (so every `pnpm build`), `check` (so every CI run and pre-push gate), and direct runs; imported only by `ohm-build-normalise.test.ts`. Build-time only; never shipped.

## Static analysis findings

Windows anti-pattern screen: two W04 hits, both false positives (below). Probe `probe-symlink-main-guard.cjs` (2026-07-04): junction divergence reproduced — see Tech Debt item 2.

## Defects

None identified. Nothing is broken on currently-reachable paths: worktree invocations (`pnpm build:ohm` from `packages/pwa`) and Linux CI both run from real directories, and the guard fires correctly there.

## Tech Debt

1. **Main block untested** (lines 37-45). No test executes the script as main; the guard condition, the grammar path literal, and the rewrite log are pinned by nothing (a path typo or guard regression passes the whole suite; the `ohm-eol.test.ts` bundle backstop fires only post-commit in the offending worktree and never in LF CI). All four hunt reviewers flagged it independently. Fix: subprocess test against a temp tree (CRLF fixture normalised + #648 log asserted; LF fixture quiet). Bundled into [#755](https://github.com/wainwmr/spem-player/issues/755); the ticket was closed not-planned 2026-07-12 under the retired verdict; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, and the ticket is REOPENED.
2. **Main-module check silently no-ops under junctioned paths** (line 37). Node realpaths the ESM entry URL but not `argv[1]`, so any junction/symlink/subst component in the invocation path makes `import.meta.url === pathToFileURL(argv[1]).href` false: the script exits 0 without normalising or logging, and `generateBundles` proceeds on a CRLF grammar. Probe-reproduced 2026-07-04 (direct run normalises + logs; identical tree via `mklink /J` skips silently). Latent today (real-directory invocations), but this environment is junction-heavy. Preferred fix deletes the class: split the pure helpers into `build/eol.mjs` and make `build-ohm.mjs` an unconditional entry. Bundled into [#755](https://github.com/wainwmr/spem-player/issues/755); the ticket was closed not-planned 2026-07-12 under the retired verdict; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, and the ticket is REOPENED.
3. **Declaration hides the mutation contract** (`build-ohm.d.mts:4-5`). The hand-written declaration exposes bare signatures, so a TS consumer sees `ensureLf: (path: string) => boolean` — reads as a pure predicate when it is a mutating command; the real contract lives only in the .mjs JSDoc, which resolution never shows (import resolves to the .d.mts, traceResolution-verified). Fix: copy the two JSDoc blocks into the declaration. Bundled into [#755](https://github.com/wainwmr/spem-player/issues/755); the ticket was closed not-planned 2026-07-12 under the retired verdict; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, and the ticket is REOPENED.
4. **Hand-maintained declaration is unverified against the implementation** (`build-ohm.d.mts`). tsc never checks a declaration against its .js body and the .mjs is type-checked by nothing; only pure type-shape drift could slip, since the behavioural tests pin the runtime contract. Accepted as-is: two stable one-line functions do not justify checkJs or generated-declaration machinery. RR-only.

## Investigations

None identified.

## False Positives

1. **W04 anti-pattern hits** (lines 16, 38): `fileURLToPath(new URL("../src/ohmjs/ly-grammar.ohm", import.meta.url))` is the drive-letter-safe canonical form; the screen's exclusion covers only the bare `fileURLToPath(import.meta.url)` shape. Working in production builds; not a Windows hazard.
2. **"allowJs would type-check this file"**: the top-level `allowJs` in `packages/pwa/tsconfig.json` is inert (outside `compilerOptions`), and even placed correctly it would change nothing here — resolution prefers the `.d.mts` and `build/` is outside `include`. Already recorded as Tech Debt item 1 of `refactor-tsconfig.json.md`; noted here so scans of this file do not re-flag it.

## Known / Yeah-We-Know

None identified.

## Resolved

None identified.
