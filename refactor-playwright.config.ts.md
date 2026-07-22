# Refactor Report — packages/pwa/playwright.config.ts

- **Generated:** 2026-06-23 22:46 UTC
- **Updated:** 2026-07-13 03:05 UTC
- **Commit:** 3981fb2
- **Scope:** packages/pwa/playwright.config.ts
- **Target file hash:** e6c1f8689a348d537337290ad4865e2b7f3c3f381a9c5f1471360318e2327629
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 9
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23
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
4. **Cross-file (CI wiring, not this file):** this config's only CI-awareness (`retries: process.env.CI ? 1 : 0`, line 9) effectively never gates a PR, because the e2e suite runs only on a nightly cron + `workflow_dispatch` (`.github/workflows/pwa-e2e.yml`); `pwa-ci.yml` (push/PR) runs no e2e. A PR that breaks e2e-asserted behaviour merges green and surfaces only in the next nightly run. Real but not broken — a deliberate CI-cost choice (3-browser e2e per PR is expensive; build usage is actively managed). Held as a design observation for the maintainer (candidate: a chromium-only e2e subset on `pull_request`, full matrix nightly). 2026-06-23 BT-v3.
5. **Reviewer-confirmed sound (2026-06-23):** the type-design reviewer proved the `PREVIEW_PORT` seam is non-`undefined`/non-`NaN` by construction (`parseOffset` guards) and consistent with the Vite bind side (`strictPort: true`), so a port collision fails loud (EADDRINUSE), not silently against a wrong server.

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

BT-v2 (2026-06-17): re-confirmed RR-only — **ticketable candidate surfaced for the gate (Q5 Performance, CI-time)**. Real, not broken; parallelising e2e is a nameable CI-time win, so it qualifies. But the current e2e suite is small (mainly `e2e/smoke.spec.ts`), so the wall-clock saving is modest, and parallel e2e against a single preview server carries real flakiness risk. Worth-the-cost: rides along RR-only unless the suite grows; surfaced for the coherent-unit gate to decide. **Judged 2026-07-22 by the cold smell-weigher, SUPERSEDING the verdict recorded above:** matched performance, area weight build-tooling; Ticket: Tech Debt, filed as [#886](https://github.com/wainwmr/spem-player/issues/886).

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

BT-v2 (2026-06-17): re-confirmed RR-only — **ticketable candidate surfaced for the gate (Q7 Maintainable, CI-integrity)**. Not broken now (no committed `.only`), but the missing guard is a real footgun: a stray `.only` would make CI run that one test and report green, silently skipping the suite. Adding `forbidOnly: !!process.env.CI` removes that way-to-use-it-wrongly. It is a one-line ride-along by the trivial-change tie, but the harm removed (silent CI test-skipping) could justify a small Tooling-area ticket — surfaced for the gate to weigh. **Judged 2026-07-22 by the cold smell-weigher, SUPERSEDING the verdict recorded above:** matched maintainable, area weight build-tooling; Ticket: Tech Debt, filed as [#886](https://github.com/wainwmr/spem-player/issues/886).

### 5. `webServer.command` uses `npm` in a pnpm workspace

**Location:** Line 30.

```typescript
command: "npm run preview",
```

The project uses pnpm workspaces, but the Playwright web server command invokes `npm run preview`. This works on most machines but is inconsistent with the package manager used everywhere else and may mask pnpm-specific behaviour.

**Recommended fix:** change to `pnpm run preview`.

BT-v2 (2026-06-17): re-confirmed RR-only. Not broken — `npm run preview` resolves the package.json script and runs `vite preview` fine (CI and local both have npm; the script needs no pnpm-workspace resolution). A one-word consistency tidy that rides along; no Q5–Q7 qualifier.

BT-v3 (2026-06-23): re-confirmed RR-only, and the attempt to upgrade it to a defect was **refuted** — see False Positives. The last 8 nightly e2e runs (2026-06-16 to 23) all passed while running `npm run preview`, so the resolution works in CI (pnpm symlinks `node_modules/.bin/vite` for the direct dep; `npm run` puts `.bin` on PATH).

### 6. `reporter` array entries bypass Playwright's typed reporter union

**Location:** Line 10.

```typescript
reporter: [["html"], ["github"]],
```

In the array form, each entry is typed `ReporterDescription`, which Playwright defines as the builtin reporter tuples unioned with a catch-all `[string] | [string, any]`. So the reporter-name literals get no closed-set checking and the options slot is `any`: a misspelt reporter (e.g. `[["githb"]]`) typechecks and fails only at runtime by producing **no report**, and reporter options are unchecked.

**Recommended fix:** pin the element type so a typo widens visibly, or guard it with a local literal union:

```typescript
type BuiltinReporter = "html" | "github" | "list" | "dot" | "line" | "json" | "junit" | "blob" | "null";
const reporter: [BuiltinReporter][] = [["html"], ["github"]];
```

BT-v3 (2026-06-23): RR-only. Latent (both names valid now); surfaces on a future edit to this line. Clears Q7 (a compile guard catches a typo that silently produces no report), but **area-weighted** (config/tooling, [#630](https://github.com/wainwmr/spem-player/issues/630) steer = weaker ticketability) and the literal-union fix is a hand-maintained set that drifts across Playwright upgrades. Held RR-only; surfaced for the gate. Found by the type-design reviewer.

### 7. `pnpm e2e` runs against a stale `dist/`, so a source change can be silently absent from the test

**Location:** `webServer.command` (line 30), with `packages/pwa/package.json`'s `"e2e": "playwright test"` and `"preview": "vite preview"`.

`vite preview` serves the previously-built `dist/` and never builds. `reuseExistingServer: false` (line 39, the fix for closed Ticket [#239](https://github.com/wainwmr/spem-player/issues/239)) guarantees Playwright starts a *fresh* preview server every run, but a fresh server on a stale `dist/` misleads just as badly: the browser loads the last build, not the working tree. So running `playwright test` (or `pnpm e2e`) after editing app source reports a pass or fail for code that is not on disk.

Observed live during the #794 Vera gate (2026-07-12): a deliberate mutation to `MusicControls.ts` (autofocusing `#bar-field`) was absent from the browser under test, a probe read `document.activeElement` and saw the unmutated behaviour, until an explicit `vite build` was run. The e2e negative control had silently proved nothing. This is the same *symptom* #239 was filed for ("Playwright e2e tests pass against stale build"), reached by a second path: #239 fixed server reuse, not build staleness, so its stated expected result ("tests run against the current code, **or fail if no current build exists**") is still not met.

Not broken. CI builds first (`.github/workflows/pwa-e2e.yml` runs `pnpm run build` before `pnpm run e2e`), and the build is a documented precondition in both `doc/TESTING.md` (E2E Prerequisites) and `doc/CONTRIBUTING.md`. Skipping it is developer error, which Q2 excludes. A cold `defect-verifier` independently ruled `real: true, broken: false, verdict: refactor` on those grounds (2026-07-12).

**Recommended fix:** a `pree2e` script (`"pree2e": "vite build"`) closes the trap at source, since npm and pnpm run `pre<script>` automatically. Cheaper alternative: fail the e2e run loudly when `dist/` is older than the newest source file. Either removes a specific way to use the tooling wrongly (Q7), but Q7 is area-weighted down in build/tooling code (Mark's steer, [#630](https://github.com/wainwmr/spem-player/issues/630)), so this rides along RR-only rather than earning its own ticket.

Vera gate #794, 2026-07-12.

### 8. A flaky test still exits 0, so an intermittently-broken app can produce a green CI run

**Location:** Line 9, `retries: process.env.CI ? 1 : 0`.

Playwright's `failOnFlakyTests` defaults to `false`. With `retries: 1` on CI, a test that fails and then passes on retry is reported **flaky** and the run still exits 0. So a genuinely intermittent app defect (a race, a slow-load timing bug) is downgraded to a yellow note and the nightly goes green. The retry is meant to absorb infrastructure noise; it currently also absorbs the app.

This is suite-wide and pre-existing. It bites hardest on exactly the kind of assertion the test-hardening cluster is adding: the #794 gate found a poll budget that would have flaked on WebKit and Firefox under load, and `retries: 1` would have hidden it in CI while it failed locally.

Not broken (the flake is reported, just not fatal), and flipping it is a judgement call for the maintainer rather than an obvious fix: `failOnFlakyTests: true` would redden the nightly on unrelated infrastructure flakes too, and the suite has no flake budget today. Surfaced here rather than ticketed for that reason.

**Recommended fix:** `failOnFlakyTests: true` in `playwright.config.ts`, paired with a decision on what to do about genuinely noisy infrastructure. Maintainer's call.

Vera gate #794 (silent-failure-hunter), 2026-07-12.

### 9. Routes are bypassed once a service worker controls the page

The `use` block sets no `serviceWorkers` option, and Playwright's `page.route`
does not intercept requests mediated by a controlling service worker. Today no
spec is affected: each test gets a fresh context and performs one navigation,
so routed fetches fire during HTML parse, before the Workbox worker
(`clientsClaim: true, skipWaiting: true`) claims the page. A future spec that
navigates twice in one test would have its off-origin abort/stub routes
silently bypassed, reintroducing third-party network dependence with no red
test. One-line fix when adjacent work touches this file: `serviceWorkers:
"block"` in `use`. Found by the #795 Vera gate (cycle 1,
silent-failure-hunter F6; spem-domain examined and cleared it for today).
Cold smell-weigher verdict: qualifying-but-ride-along (Q7, tooling-weighted).
`doc/TESTING.md` documents the caveat for spec authors.

## 9. Investigations

None identified.

## 10. False Positives

### 1. `npm run preview` is a present CI defect (resolution failure under pnpm's isolated linker)

The silent-failure reviewer (2026-06-23) re-classified Tech Debt item 5 from a consistency wart to a present defect, arguing that under pnpm's default isolated linker (no `.npmrc` sets `node-linker`) `npm run preview` cannot resolve the `vite` binary, surfacing as a generic Playwright "webServer did not start" timeout.

**Refuted.** The last 8 nightly `pwa-e2e.yml` runs (2026-06-16 to 23) all passed, each running `npm run preview` → `vite preview` against `PREVIEW_PORT`. If the resolution failed, every run would time out at webServer startup. pnpm creates a `node_modules/.bin/vite` symlink for the direct dependency (`vite ^8.0.16` in `@spem/pwa`) even under the isolated linker, and `npm run` prepends `node_modules/.bin` to `PATH`, so `vite` resolves. The item stays RR-only (Tech Debt item 5), not a defect.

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
