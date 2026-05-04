# Refactor Report: playwright.config.ts

- **Generated:** 2026-05-04
- **Commit:** 9b6bc37
- **Target file hash:** 2ae64de60d47d5b7df2f0f8e28b8f470949b781d

## File-level summary

`playwright.config.ts` (24 lines) configures Playwright for end-to-end testing. It runs tests from the `./e2e` directory against a single Chromium project, with a local preview server started automatically.

## Code character

Very low error proneness. The file contains only configuration values.

No markers, no console output, no commented-out code, no dead code.

## Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Single browser project:** Only Chromium is tested. Attack vector: verify that Firefox and WebKit render the canvas and SVG identically (not tested).
- **Hardcoded baseURL:** `http://localhost:4173` is fixed. Attack vector: run the preview server on a different port and observe test connection failures.
- **reuseExistingServer:** In local development, an existing server on port 4173 is reused without verifying it serves the current code. Attack vector: start an old build on port 4173, then run e2e tests; they pass against stale code.

## Test coverage

- **File:** No direct test file exists for `playwright.config.ts`.
- **Coverage:** N/A (configuration files are excluded from coverage reporting).
- **Status:** The config is exercised implicitly on every `npm run test:e2e` invocation.

## Call frequency

- Imported by the Playwright CLI on every e2e test run.

## Refactor items

### 1. Only Chromium is tested

**Location:** Lines 13–18.

The `projects` array contains only Desktop Chrome. Cross-browser regressions in Firefox or WebKit (e.g., Canvas 2D rendering, custom element behaviour) are not caught.

**Recommended fix:** add Firefox and WebKit projects if CI capacity allows.

### 2. Hardcoded server port

**Location:** Lines 10, 20–23.

`baseURL` and `webServer.port` both hardcode `4173`. If the preview server is configured to use a different port, all tests fail.

**Recommended fix:** derive the port from an environment variable or shared config.

## Investigation items

None identified.

## Already tracked

None.
