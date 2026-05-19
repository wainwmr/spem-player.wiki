<!-- markdownlint-disable MD041 -->

- **Generated:** 2026-05-16 22:05 UTC
- **Updated:** 2026-05-16 22:05 UTC
- **Commit:** 015f411
- **Scope:** playwright.config.ts
- **Target file hash:** SHA256 = e2fcfc83bcb1b820125b8c8bc033f52f04a231ee33a86f19c5514b14a177eaf0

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

None identified.

## Refactor items

### 1. Cross-browser coverage

**Location:** Lines 13–26.

The `projects` array contains Desktop Chrome, Desktop Firefox, and Desktop
Safari. Cross-browser regressions are now caught.

**Status:** Resolved — fixed in PR #197.

### 2. Hardcoded server port

**Location:** Lines 10, 20–23.

`baseURL` and `webServer.port` both hardcode `4173`. If the preview server is
configured to use a different port, both must change in lockstep.

**Recommended fix:** derive the port from an environment variable or shared
config.

### 3. CRLF line terminators

**Location:** Throughout (all 32 lines).

`playwright.config.ts` uses CRLF line endings. Other TypeScript source files
in the project use LF. Confirmed via `cat -A`.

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

## Investigation items

None identified.

## Already tracked

- [#238](https://github.com/wainwmr/spem-player/issues/238) — (Todo) (Todo/specified)
  Configure Playwright `outputDir` to use a descriptive directory name.
- [#239](https://github.com/wainwmr/spem-player/issues/239) — (Todo) (Todo/specified)
  `reuseExistingServer` causes e2e tests to pass against stale build when
  preview server is already running.
