<!-- markdownlint-disable MD041 -->

- **Generated:** 2026-05-16 22:05 UTC
- **Updated:** 2026-05-20 00:59 UTC
- **Commit:** 4680038
- **Scope:** playwright.config.ts
- **Target file hash:** SHA256 = 4b5d9520cb9b1687bcdd5132d46e8519844c4f9d6bf8a8676e79c20aff09ced8

## Summary

- Refactor items: 7
- Investigation items: 2
- Bugs filed: 0
- Audited: 2026-05-19

## File-level summary

`playwright.config.ts` (32 lines) configures Playwright for end-to-end testing.
It runs tests from the `./e2e` directory against Chromium, Firefox, and WebKit
projects, with a local preview server started automatically.

Consumption path: `npm run test:e2e` → `playwright test` → this config →
`npm run preview` starts on port 4173 → tests run against three browser
projects. Also invoked by `npm run ci` (build + unit tests + e2e) and
`npm run test:e2e:ui` (interactive UI mode).

## Code character

Very low error proneness. The file contains only configuration values with no
logic, branching, or side effects beyond the single `process.env.CI` ternary.

No markers, no console output, no commented-out code, no dead code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Hardcoded baseURL:** `http://localhost:4173` is fixed. Attack vector: run
  the preview server on a different port and observe test connection failures.

## Test coverage

- **File:** No direct test file exists for `playwright.config.ts`.
- **Coverage:** N/A (configuration files are excluded from coverage reporting).
- **Status:** The config is exercised implicitly on every `npm run test:e2e`
  invocation.

## Call frequency

Imported by the Playwright CLI on every e2e test run. Not imported by
application source code.

## Static analysis findings

1. `workers: 1` and `fullyParallel: false` force serial execution across all
   test files and browser projects. This significantly slows e2e runs.

2. `trace: "on-first-retry"` only captures traces when a test fails and is
   retried. First-failure debugging requires manual reproduction.

3. `tsconfig.json` also has CRLF line terminators, suggesting a broader
   line-ending normalisation gap.

## Refactor items

### 1. Cross-browser coverage

**Location:** Lines 13–26.

The `projects` array contains Desktop Chrome, Desktop Firefox, and Desktop
Safari. Cross-browser regressions are now caught.

**Status:** Resolved — fixed in PR #197.

### 2. Hardcoded server port

**Location:** Lines 10, 27–29.

`baseURL` and `webServer.port` both hardcode `4173`. If the preview server is
configured to use a different port, both must change in lockstep.

**Recommended fix:** derive the port from an environment variable or shared
config.

### 3. CRLF line terminators

**Location:** Throughout (all 32 lines).

`playwright.config.ts` uses CRLF line endings. Other TypeScript source files
in the project use LF. Confirmed via probe: `playwright.config.ts` has CRLF;
`vite.config.ts` is LF clean.

**Recommended fix:** normalize to LF. Run `git add --renormalize playwright.config.ts` or use the `delint` command.

### 4. `github` reporter active in all environments

**Location:** Line 8.

```typescript
reporter: [["html"], ["github"]],
```

The `github` reporter outputs GitHub Actions annotation syntax to stdout. It
is only meaningful in CI; locally it adds `[github]` prefix output that serves
no purpose.

**Recommended fix:** make it CI-conditional:

```typescript
reporter: process.env.CI ? [["html"], ["github"]] : [["html"]],
```

### 5. Serial execution slows e2e tests

**Location:** Lines 5–6.

```typescript
fullyParallel: false,
workers: 1,
```

All e2e tests run serially, one worker, no parallelism across browser projects.
With 3 browser projects and multiple test files, this is a significant slowdown.

**Recommended fix:** evaluate whether `fullyParallel: true` and `workers: undefined`
(or a higher number) can be used safely. Some tests may need to be marked with
`test.describe.configure({ mode: "serial" })` if they share mutable state.

### 6. Trace capture only on retry

**Location:** Line 11.

```typescript
trace: "on-first-retry",
```

Traces are only captured when a test fails and is retried. First-time failures
produce no trace, making local debugging harder.

**Recommended fix:** use `trace: "retain-on-failure"` to keep traces for all
failed tests, or `trace: "on"` in CI.

### 7. Audio mock duplicated in playback-toggle.spec.ts

**Location:** `e2e/playback-toggle.spec.ts`, lines 8–13 and 35–40.

The same `HTMLAudioElement.prototype.play` mock is duplicated in two tests.

**Recommended fix:** extract to a shared `beforeEach` hook or a test helper.

## Investigation items

### A. CRLF line terminators in tsconfig.json

`tsconfig.json` also has CRLF endings (confirmed by probe). Is this limited to
files added before `.gitattributes` was configured, or is there an ongoing
normalisation gap? Scan the repository for other files with CRLF.

Item #71.

### B. Why does tsc fail to resolve @playwright/test?

Item #52 reports tsc failing to resolve `@playwright/test`. Current probe
shows `npx tsc --noEmit` passes. Determine whether the failure occurs in a
different environment (IDE, pre-commit hook, older TypeScript version) or if
it has been resolved.

Item #52.

## Already tracked

- [#238](https://github.com/wainwmr/spem-player/issues/238) — (closed — completed) Closed in this refactor round. `outputDir` now set to `./playwright-output`.
- [#239](https://github.com/wainwmr/spem-player/issues/239) — (closed — completed) `reuseExistingServer` causes e2e tests to pass against stale build when preview server is already running.
