# Refactor Report — packages/pwa/playwright.config.ts

- **Generated:** 2026-06-15 23:46 UTC
- **Updated:** 2026-06-17 04:03 UTC
- **Commit:** c569fb3
- **Scope:** packages/pwa/playwright.config.ts
- **Target file hash:** e6c1f8689a348d537337290ad4865e2b7f3c3f381a9c5f1471360318e2327629

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 5
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-17
- BT-v2 reclassified: 2026-06-17

## 1. File-level summary

`packages/pwa/playwright.config.ts` (41 lines) configures Playwright for end-to-end testing. It runs tests from the `./e2e` directory against Chromium, Firefox, and WebKit projects, with a local preview server started automatically.

Consumption path: `pnpm run e2e` / `pnpm run test:e2e` → `playwright test` → this config → `npm run preview` starts on `PREVIEW_PORT` → tests run against three browser projects. Also invoked by CI workflows and `pnpm run test:e2e:ui` (interactive UI mode).

## 2. Code character

Very low error proneness. The file contains only configuration values with one `process.env.CI` ternary and no branching or side effects beyond the implicit web server spawn.

No markers, no console output, no commented-out code, no dead code.

## 3. Markers and attack vectors

- **Mapped markers:** None.
- **Unmapped markers:** None.
- **Placeholder:** None.
- **Hardcoded behaviour:** `github` reporter, serial execution, trace-on-retry, and missing `forbidOnly` are all config choices with clear trade-offs.

## 4. Test coverage

- **File:** No direct test file exists for `packages/pwa/playwright.config.ts`.
- **Coverage:** N/A (configuration files are excluded from coverage reporting).
- **Status:** The config is exercised implicitly on every `pnpm run e2e` invocation.

## 5. Call frequency

Imported by the Playwright CLI on every e2e test run. Not imported by application source code.

## 6. Static analysis findings

1. `workers: 1` and `fullyParallel: false` force serial execution across all test files and browser projects. This significantly slows e2e runs.
2. `trace: "on-first-retry"` only captures traces when a test fails and is retried. First-failure debugging requires manual reproduction.
3. `webServer.command` uses `npm run preview` inside a pnpm workspace. While `npm` is available, this is inconsistent with the rest of the toolchain.

## 7. Defects

None identified.

## 8. Tech Debt

### 1. `github` reporter active in all environments

**Location:** Line 10.

```typescript
reporter: [["html"], ["github"]],
```

The `github` reporter outputs GitHub Actions annotation syntax to stdout. It is only meaningful in CI; locally it adds `[github]` prefix output that serves no purpose.

**Recommended fix:** make it CI-conditional:

```typescript
reporter: process.env.CI ? [["html"], ["github"]] : [["html"]],
```

BT-v2 (2026-06-17): re-confirmed RR-only. Not broken — the `github` reporter is inert outside CI (just unused stdout); the proposed fix adds a ternary for a cosmetic local-output nicety, so it does not qualify under Q5–Q7. Rides along.

### 2. Serial execution slows e2e tests

**Location:** Lines 7–8.

```typescript
fullyParallel: false,
workers: 1,
```

All e2e tests run serially, one worker, no parallelism across browser projects. With 3 browser projects and multiple test files, this is a significant slowdown.

**Recommended fix:** evaluate whether `fullyParallel: true` and `workers: undefined` (or a higher number) can be used safely. Some tests may need to be marked with `test.describe.configure({ mode: "serial" })` if they share mutable state.

BT-v2 (2026-06-17): re-confirmed RR-only — **ticketable candidate surfaced for the gate (Q5 Performance, CI-time)**. Real, not broken; parallelising e2e is a nameable CI-time win, so it qualifies. But the current e2e suite is small (mainly `e2e/smoke.spec.ts`), so the wall-clock saving is modest, and parallel e2e against a single preview server carries real flakiness risk. Worth-the-cost: rides along RR-only unless the suite grows; surfaced for the coherent-unit gate to decide.

### 3. Trace capture only on retry

**Location:** Line 13.

```typescript
trace: "on-first-retry",
```

Traces are only captured when a test fails and is retried. First-time failures produce no trace, making local debugging harder.

**Recommended fix:** use `trace: "retain-on-failure"` to keep traces for all failed tests, or `trace: "on"` in CI.

BT-v2 (2026-06-17): re-confirmed RR-only. Not broken — `on-first-retry` is a sound default that limits trace overhead; the alternatives are a debugging-convenience preference, not a Q5–Q7 qualifier (`trace: "on"` would add overhead, not remove waste). Rides along.

### 4. No `forbidOnly` guard for CI

**Location:** Entire file (missing configuration).

If a developer accidentally commits a test with `.only`, Playwright will run only that test in CI and exit successfully. The `forbidOnly` option fails the run when `.only` is present, preventing silent test skipping.

**Recommended fix:** add `forbidOnly: !!process.env.CI` to the config object.

BT-v2 (2026-06-17): re-confirmed RR-only — **ticketable candidate surfaced for the gate (Q7 Maintainable, CI-integrity)**. Not broken now (no committed `.only`), but the missing guard is a real footgun: a stray `.only` would make CI run that one test and report green, silently skipping the suite. Adding `forbidOnly: !!process.env.CI` removes that way-to-use-it-wrongly. It is a one-line ride-along by the trivial-change tie, but the harm removed (silent CI test-skipping) could justify a small Tooling-area ticket — surfaced for the gate to weigh.

### 5. `webServer.command` uses `npm` in a pnpm workspace

**Location:** Line 30.

```typescript
command: "npm run preview",
```

The project uses pnpm workspaces, but the Playwright web server command invokes `npm run preview`. This works on most machines but is inconsistent with the package manager used everywhere else and may mask pnpm-specific behaviour.

**Recommended fix:** change to `pnpm run preview`.

BT-v2 (2026-06-17): re-confirmed RR-only. Not broken — `npm run preview` resolves the package.json script and runs `vite preview` fine (CI and local both have npm; the script needs no pnpm-workspace resolution). A one-word consistency tidy that rides along; no Q5–Q7 qualifier.

## 9. Investigations

None identified.

## 10. False Positives

None identified.

## 11. Known / Yeah-We-Know

None identified.

## 12. Resolved

### Previously tracked

- [#197](https://github.com/wainwmr/spem-player/issues/197) — (closed — completed) Extend e2e tests to Firefox and WebKit.
- [#238](https://github.com/wainwmr/spem-player/issues/238) — (closed — completed) `outputDir` set to `./playwright-output`.
- [#239](https://github.com/wainwmr/spem-player/issues/239) — (closed — completed) `reuseExistingServer` set to `false` to prevent e2e tests passing against a stale build when a preview server is already running.
- (resolved 2026-05-25) Hardcoded preview port replaced by `PREVIEW_PORT` imported from `worktree-ports.ts` (PR #774).
- (resolved 2026-05-25) CRLF line terminators normalised to LF.
- (resolved 2026-06-10) `packages/pwa/tsconfig.json` CRLF line terminators normalised to LF (Investigation A).
- (resolved 2026-06-10) TypeScript resolves `@playwright/test` without errors (Investigation B).
