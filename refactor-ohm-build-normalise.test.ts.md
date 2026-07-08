# Refactor report — ohm-build-normalise.test.ts

- **Generated:** 2026-07-04 17:14 UTC
- **Updated:** 2026-07-04 17:14 UTC
- **Commit:** 7f314e3
- **Scope:** `packages/pwa/src/test/ohm-build-normalise.test.ts`
- **Target file hash:** c26ad468339d5c12ce87a7e40a0fd3c5db68235cc9cf11e301217fff26ca1c9f
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 2
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 1
- Audited: 2026-07-04

## File-level summary

Four Vitest tests guarding the `build:ohm` CRLF normalisation step ([#648](https://github.com/wainwmr/spem-player/issues/648), a recurrence of [#611](https://github.com/wainwmr/spem-player/issues/611)): two pin the `toLf`/`ensureLf` helper contracts of `packages/pwa/build/build-ohm.mjs` against temp-dir fixtures, one pins idempotence on an already-LF file, and one pins the `package.json` `build:ohm` wiring (normaliser named, `generateBundles` named, normaliser first). Collected by the `@spem/pwa` Vitest glob (`src/test/*.test.ts`); runs in `test:unit` and full CI. The module under test has its own report, `refactor-build-ohm.mjs.md`, created by the same hunt.

## Code character

Small (64 lines), clean, and well-commented: the header block explains the #611/#648 history and why `.gitattributes` alone cannot fix an existing CRLF working copy. Fixtures use JS escape sequences rather than literal CRLF bytes, so checkout EOL translation cannot neuter them. Reads are relative to the pwa package cwd, matching the sibling ohm hygiene tests.

## Markers and attack vectors

- No TODO/FIXME/HACK markers in the file.
- Attack vectors examined: uncovered main-block lines (coverage), the Windows anti-pattern screen, and the four toolkit reviewers' claims.

## Test coverage

The file is itself a test suite (4 tests, all passing, ~2.5s scoped run). Its subject coverage of `build-ohm.mjs`: 81.25% statements, 62.5% branch, 100% functions; uncovered lines 38-44 are the module's main block — the gap is recorded on the module's report and ticketed ([#755](https://github.com/wainwmr/spem-player/issues/755)). Custom-element analysis items do not apply (Node-API test, no DOM).

## Call frequency

Invoked on every `test:unit` run and in full CI (pwa-ci on each PR push); imported by no other file. No hot path.

## Static analysis findings

Windows anti-pattern screen: no hits in this file (two W04 hits on the module are false positives, recorded on its report).

## Defects

None identified.

## Tech Debt

1. **Wiring test does not pin the `&&` chaining** (lines 51-63). The test asserts substring presence and order only, so a `;` or single backgrounding `&` between the normaliser and `generateBundles` would still pass, defeating the deliberate fail-stop chaining (`build-ohm.mjs:11`). Fix: one-line `expect(script).toMatch(/build-ohm\.mjs\s*&&/)`. Bundled into ticket [#755](https://github.com/wainwmr/spem-player/issues/755).
2. **Subsumed assertion** (line 39). `expect(out.includes("\r")).toBe(false)` can never fail independently of the exact-equality assertion on line 40. Drop the line. RR-only; rides along with adjacent work.

## Investigations

None identified.

## False Positives

1. **Tempdir prefix misnomer** (line 24): the prefix reads `ohm-eol-`, copied from the sibling test's name (which itself uses no tempdirs). Stylistic-by-construction (naming slip, no behavioural effect); rename to `ohm-build-normalise-` if the file is touched by other work. Recorded so future scans do not re-flag.

## Known / Yeah-We-Know

None identified.

## Resolved

None identified.
