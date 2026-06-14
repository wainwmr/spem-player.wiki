<!-- markdownlint-disable MD041 -->

- **Generated:** 2026-05-16 22:05 UTC
- **Updated:** 2026-06-10
- **Commit:** a0f2516
- **Scope:** packages/pwa/playwright.config.ts
- **Target file hash:** SHA256 = e6c1f8689a348d537337290ad4865e2b7f3c3f381a9c5f1471360318e2327629

## Summary

- Defects: 0
- Tech Debt: 8
- Investigations: 2
- False Positives: 0
- Dispositions: open 10, fixed 0, accepted 0, resolved 0
- Bugs filed: 0
- Audited: 2026-05-16

## File-level summary

`packages/pwa/playwright.config.ts` (32 lines) configures Playwright for end-to-end testing.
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

- **File:** No direct test file exists for `packages/pwa/playwright.config.ts`.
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

3. `packages/pwa/tsconfig.json` also has CRLF line terminators, suggesting a broader
   line-ending normalisation gap.

## Defects

None identified.

## Tech Debt

### 1. Cross-browser coverage `open`

**Location:** Lines 15–28.

The `projects` array contains Desktop Chrome, Desktop Firefox, and Desktop
Safari. Cross-browser regressions are now caught.

**Status:** Resolved — fixed in PR #197.

### 2. Hardcoded server port `open`

**Location:** Lines 12, 29–40.

`baseURL` and `webServer.port` both hardcode `4173`. If the preview server is
configured to use a different port, both must change in lockstep.

**Recommended fix:** derive the port from an environment variable or shared
config.

**Status:** Resolved 2026-05-25 in PR #774. Both now use `PREVIEW_PORT` imported from `worktree-ports.ts`.

### 3. CRLF line terminators `open`

**Location:** Throughout (all 32 lines).

`packages/pwa/playwright.config.ts` uses CRLF line endings. Other TypeScript source files
in the project use LF. Confirmed via probe: `packages/pwa/playwright.config.ts` has CRLF;
`packages/pwa/vite.config.ts` is LF clean.

**Recommended fix:** normalize to LF. Run `git add --renormalize packages/pwa/playwright.config.ts` or use the `delint` command.

**Status:** Resolved 2026-05-25. File now has LF line endings.

### 4. `github` reporter active in all environments `open`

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

### 5. Serial execution slows e2e tests `open`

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

### 6. Trace capture only on retry `open`

**Location:** Line 11.

```typescript
trace: "on-first-retry",
```

Traces are only captured when a test fails and is retried. First-time failures
produce no trace, making local debugging harder.

**Recommended fix:** use `trace: "retain-on-failure"` to keep traces for all
failed tests, or `trace: "on"` in CI.

### 7. Audio mock duplicated in playback-toggle.spec.ts `open`

**Location:** `packages/pwa/e2e/playback-toggle.spec.ts`, lines 8–13 and 35–40.

The same `HTMLAudioElement.prototype.play` mock is duplicated in two tests.

**Recommended fix:** extract to a shared `beforeEach` hook or a test helper.

### 8. No `forbidOnly` guard for CI `open`

**Location:** Entire file (missing configuration).

If a developer accidentally commits a test with `.only`, Playwright will run only that test in CI and exit successfully. The `forbidOnly` option fails the run when `.only` is present, preventing silent test skipping.

**Recommended fix:** add `forbidOnly: !!process.env.CI` to the config object.

## Investigations

No active investigations.

### A. CRLF line terminators in packages/pwa/tsconfig.json `open`

**Status:** Resolved 2026-06-10. `packages/pwa/tsconfig.json` now has LF line endings. No broader normalisation gap detected.

Item #71.

### B. Why does tsc fail to resolve @playwright/test? `open`

**Status:** Resolved 2026-06-10. `npx tsc --noEmit` passes with no playwright-related errors.

Item #52.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#238](https://github.com/wainwmr/spem-player/issues/238) — (closed — completed) Closed in this refactor round. `outputDir` now set to `./playwright-output`.
- [#239](https://github.com/wainwmr/spem-player/issues/239) — (closed — completed) `reuseExistingServer` causes e2e tests to pass against stale build when preview server is already running.
