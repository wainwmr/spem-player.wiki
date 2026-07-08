# Refactor report — packages/pwa/e2e/computed-style.spec.ts

- **Generated:** 2026-07-08 11:59 UTC
- **Updated:** 2026-07-08 11:59 UTC
- **Commit:** 110b599
- **Scope:** packages/pwa/e2e/computed-style.spec.ts
- **Target file hash:** 968da00fa8c927f8a5bc87c68e06888dfc68c1b217884f536f5f89a550091ee4

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 2
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-07-08

## a. File-level summary

`computed-style.spec.ts` is a Playwright end-to-end spec that exercises the reusable computed-style assertion helper in `packages/pwa/e2e/helpers/computed-style.ts` (#714). The helper is the test-of-record pattern for the #1074 rule: when a fix turns on a computed CSS property or the cascade, the proof must be a real-browser read because jsdom does not compute the cascade. The spec creates synthetic DOM fixtures and asserts that `getComputedStyleValue`, `expectComputedStyle`, `expectComputedStyleNot`, `expectElementFromPointStyle`, and `assertReadableInMode` resolve or reject as documented.

## b. Code character

The file is small (180 lines), well-commented, and follows the existing e2e conventions. Tests are grouped under a single `test.describe` with a `beforeEach` that navigates to `/`. Each test creates a fixture element, asserts helper behaviour, and relies on page navigation for cleanup. The style is explicit and readable.

## c. Markers and attack vectors

- None identified.

## d. Test coverage

Coverage was not run because the target is a low-risk per-file e2e spec. The spec exercises the helper's happy paths and the main negative paths (misspelled property, transparent background, identical foreground/background, empty point-read property). Two failure paths in the helper are not covered by this spec: `expectElementFromPointStyle` when no element exists at the point, and `expectComputedStyleNot` when the resolved value matches the excluded value.

## e. Call frequency

The helper is imported by `computed-style.spec.ts` and `lightmode-contrast.spec.ts`. It is invoked whenever an e2e test needs to assert a real-browser computed style. The spec runs as part of `pnpm --filter @spem/pwa e2e`.

## f. Static analysis findings

- No Windows-hostile anti-patterns detected.
- No markers or suspicious constructs.

## g. Defects

None identified.

## h. Tech Debt

1. `packages/pwa/e2e/computed-style.spec.ts:161-179` — Add a negative test for `expectElementFromPointStyle` when no element exists at the requested point. The helper throws `/no element at/` but this branch is not exercised; a regression that broke the guard would pass the suite. RR-TD, maintainability (Q7).
2. `packages/pwa/e2e/computed-style.spec.ts:42-58` — Add a negative test for `expectComputedStyleNot` when the resolved value equals the excluded value. The existing test only proves the helper accepts a mismatch; it does not prove the helper rejects a match. RR-TD, maintainability (Q7).

## i. Investigations

None identified.

## j. False Positives

None identified.

## k. Known / Yeah-We-Know

None identified.

## l. Resolved

None identified.
