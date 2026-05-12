<!-- markdownlint-disable MD041 -->

- **Generated:** 2026-05-10 09:18 local time
- **Commit:** d62328d
- **Target file hash:** 47f29b84c1ef2d23af42ea48898c3d6d9394d0f1

## File-level summary

`playwright.config.ts` (32 lines) configures Playwright for end-to-end testing.
It runs tests from the `./e2e` directory against Chromium, Firefox, and WebKit
projects, with a local preview server started automatically.

## Code character

Very low error proneness. The file contains only configuration values.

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

- Imported by the Playwright CLI on every e2e test run.

## Refactor items

### 1. Cross-browser coverage

**Location:** Lines 13–26.

The `projects` array now contains Desktop Chrome, Desktop Firefox, and Desktop
Safari. This was added after the refactor report was first generated.
Cross-browser regressions are now caught.

**Status:** resolved.

### 2. Hardcoded server port

**Location:** Lines 10, 20–23.

`baseURL` and `webServer.port` both hardcode `4173`. If the preview server is
configured to use a different port, all tests fail.

**Recommended fix:** derive the port from an environment variable or shared
config.

## Investigation items

None identified.

## Already tracked

- [#239](https://github.com/wainwmr/spem-player/issues/239) — (Todo)
  `reuseExistingServer` causes e2e tests to pass against stale build when
  preview server is already running.
