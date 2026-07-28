# Architecture — Test

- **Area(s):** Test
- **Related files:** `packages/pwa/src/test/*.test.ts`, `packages/pwa/src/test/helpers.ts`, `packages/pwa/e2e/*.spec.ts`, `packages/pwa/e2e/helpers/computed-style.ts`, `packages/pwa/e2e/helpers/page-errors.ts`, `packages/scores/test/*.test.ts`, `packages/monitor/*.test.mjs`
- **Verified against:** origin/main@92d6b37 (2026-07-16)

This page documents the test architecture — unit tests via Vitest, end-to-end tests via Playwright, and shared dependencies. It is the canonical reference for any ticket touching `packages/pwa/src/test/`, `packages/pwa/e2e/`, or the test configuration.

## Overview

Unit tests run in Vitest with jsdom. E2E tests run in Playwright with Chromium, Firefox, and WebKit. The suite (as of 2026-07-14): 21 unit test files (352 tests) plus 11 Playwright specs.

## Files in scope

- `packages/pwa/src/test/*.test.ts` — Vitest unit tests (jsdom environment). Run via `npm run test:unit`. Convention: the Node-API hygiene tests (`ohm-build-normalise`, `ohm-eol`, `grammar-consistency`) read repo files relative to the pwa package cwd (Vitest's working directory), not the repo root; their headers cross-reference the convention. A second convention for the source-text guard tests (`grammar-consistency`, `ohm-eol`, `docs`): raw-text regex extraction is comment-blind and structure-blind unless anchored and comment-stripped — a commented-out `case` still matches a bare label regex, and first-`)`/first-`}` terminators truncate inside groups or template literals. Anchor to line starts and strip comments when writing such a guard (the worked instance is [#756](https://github.com/wainwmr/spem-player/issues/756)).
- `packages/scores/test/buildScores.integration.test.ts` — Subprocess-heavy Vitest integration test for the `buildScores` pipeline. Run via `pnpm --filter @spem/scores test:integration` (broken on Windows by a shell glob, [#763](https://github.com/wainwmr/spem-player/issues/763)). In CI it runs via the Scores CI workflow (`.github/workflows/scores-ci.yml`), whose `packages/scores/**` path filter includes the tests; see `doc/TESTING.md` § CI Behaviour. Subprocess-heavy scores tests share the isolated-`mkdtempSync`-workspace pattern (also `postprocessSvg.cli.integration.test.ts`, `postprocessSvg.test.ts`).
- `packages/pwa/e2e/*.spec.ts` — Playwright end-to-end tests (real browser).
- `packages/pwa/e2e/helpers/computed-style.ts` — the shared real-browser computed-style
  assertions (#714), imported by `computed-style.spec.ts` and `lightmode-contrast.spec.ts`
  and named in `doc/TESTING.md` as the test-of-record pattern to import. It is listed in
  the `architecture.md` file-to-treatment map and in `bughunt-list.json` alongside its
  unit-test sibling `packages/pwa/src/test/helpers.ts`, but has no refactor report of its
  own; findings against it are recorded in the rr of whichever spec surfaced them.
- `packages/pwa/e2e/helpers/page-errors.ts`: the page-error capture fixture
  ([#775](https://github.com/wainwmr/spem-player/issues/775)). It wraps Playwright's
  `test` with an automatic per-test fixture collecting `pageerror`, `console.error`,
  and failed or wrongly-typed `/audio/` responses, failing the test at teardown on
  any capture. It also stubs Cloudflare Web Analytics so its beacon never fires in
  e2e ([#822](https://github.com/wainwmr/spem-player/issues/822)). Every spec imports
  `test`/`expect` from it (ESLint-enforced; see `doc/TESTING.md` § Page-error capture).
  New with #775; no refactor report of its own yet.
- `packages/scores/test/buildScores.security.test.ts` — the #624 command-injection regression suite (whitelist, `LILYPOND_CMD` parsing, no-shell exec). Runs **only** via the path-filtered scores workflow (`scores-ci.yml` → `pnpm --filter @spem/scores test`); the root `test`/`test:unit`/`ci` scripts filter to pwa, and `test:lilypond` globs only `*.integration.test.ts`.
- `packages/monitor/*.test.mjs` — node:test suites for the build-resource monitor (not Vitest). Run via `pnpm --filter @spem/monitor test`, CI-gated by `monitor-ci.yml` path-filtered to `packages/monitor/**`. The monitor system itself is documented in `Architecture-Monitor`.
- See `Architecture-Tooling` for test configuration details (packages/pwa/vite.config.ts, packages/pwa/playwright.config.ts).

## Test pyramid

Unit tests cover:

- Parser logic (`lily.test.ts`) — Ohm grammar matching, note pitch classes, false-relation detection.
- Custom elements (`score.test.ts`, `canvas.test.ts`, `controls.test.ts`, etc.) — DOM lifecycle, attribute changes, event dispatch.
- State helpers (`common.test.ts`, `config.test.ts`) — bar/time conversion, URL parsing.
- Integration (`spem.test.ts`) — event wiring, global state.

E2E tests cover (twelve specs in `packages/pwa/e2e/`):

- Smoke tests (`smoke.spec.ts`) — page loads, basic interaction.
- Bar navigation (`bar-navigation.spec.ts`) — ArrowRight boundary wrap (last bar to bar 0). The symmetric ArrowLeft wrap and click navigation are not yet covered; hardening is tracked in [#794](https://github.com/wainwmr/spem-player/issues/794).
- Playback toggle (`playback-toggle.spec.ts`) — Space/Enter toggle via the page
  handler, native button activation (#634), button circularity (#398).
- Computed-style assertions (`computed-style.spec.ts`) — real-browser cascade
  reads via `packages/pwa/e2e/helpers/computed-style.ts` (#714).
- Feedback modal (`feedback-modal.spec.ts`) — mobile-viewport horizontal-overflow checks (375px, 412px), Cancel-button visibility, and the failure path from [#798](https://github.com/wainwmr/spem-player/issues/798) (a failed send keeps the modal, message and rating intact). Hardening (stub the external Buy Me A Coffee widget, assert viewport-level overflow) is tracked in [#795](https://github.com/wainwmr/spem-player/issues/795).
- Light-mode contrast (`lightmode-contrast.spec.ts`) — theme contrast checks.
- PWA update toast (`pwa-update-toast.spec.ts`) — service-worker update prompt. Drives the production-shipped `window.__pwaShowUpdateToast` seam: it ships in production deliberately, because the suite runs the production preview build with service workers blocked, so an env-gate would strip it from exactly the build under test — the opposite convention from the env-gated, tree-shaken `MusicScore.testSvgLoader` seam. See `refactor-pwa-update-toast.spec.ts.md`.
- Tooltip (`tooltip.spec.ts`) — tooltip behaviour.
- Touch drag (`touch-drag.spec.ts`) — touch interaction on the canvas/splitter.
- Splitter drag cursor (`splitter-cursor.spec.ts`): regression for
  [#709](https://github.com/wainwmr/spem-player/issues/709). The resize cursor must
  stay pinned over the score area when the pointer outpaces the clamped splitter; a
  real-browser computed-cursor check, because jsdom cannot model the cascade.
- Page-error fixture self-test (`page-errors.spec.ts`): pins the fixture itself
  ([#775](https://github.com/wainwmr/spem-player/issues/775)). Positive cases inject
  each error class and verify capture; a `test.fail()` case verifies that a
  non-empty capture fails the test at teardown.
- Third-party stall matrix (`third-party-stall.spec.ts`): regression suite for
  [#799](https://github.com/wainwmr/spem-player/issues/799) (PR #860, 2026-07-16).
  Generated per-host stall tests (`waitUntil: "commit"`, a true init()-ran probe via
  the `choir` attribute), the donation-button pinning (own markup, measured WCAG
  contrast), and self-checking completeness of its host list in both directions.
  Known-failing hosts run as declared `fixme` (#839). See
  `refactor-third-party-stall.spec.ts.md`; hardening tracked in
  [#864](https://github.com/wainwmr/spem-player/issues/864).

Every spec installs page-error capture through the shared fixture
`packages/pwa/e2e/helpers/page-errors.ts` ([#775](https://github.com/wainwmr/spem-player/issues/775),
merged as PR [#808](https://github.com/wainwmr/spem-player/pull/808), commit
`cd38416`): each spec imports `test`/`expect` from the helper rather than from
`@playwright/test`, and the fixture collects uncaught `pageerror` exceptions,
`console.error` messages, and failed `/audio/` requests or `/audio/` responses that
lack an `audio/`-prefixed content-type (SPA hosting serves index.html with a 200 for a
missing file, so content-type, not status, is the reliable signal). The test fails
at teardown if any arrive, after a flush round trip that delivers in-transit
events. A narrow ALLOWLIST exempts third-party script load failures and the expected
`Feedback send failed:` log from the #798 failure specs; service workers are blocked
suite-wide (`serviceWorkers: "block"` in `packages/pwa/playwright.config.ts`) so
they cannot intercept `/audio/` requests and blind the channel.

jsdom limitations matter for custom-element tests. `music-canvas` requires the `canvas` package. `music-score` requires SVG parsing and `getBoundingClientRect` mocking.

## Shared test helpers

`packages/pwa/src/test/helpers.ts` is the canonical home for shared Vitest infrastructure, in two halves.

- `setupIntegrationFixture(configure?)` — extracted by [#740](https://github.com/wainwmr/spem-player/issues/740) (ticket [#694](https://github.com/wainwmr/spem-player/issues/694)) from four duplicated `beforeAll` blocks. Injects the shared jsdom fixture markup, stubs `requestAnimationFrame` and media `play`/`pause`, re-imports the element modules and `index.ts` under `vi.resetModules()`, and dispatches the synthetic `load` event that bootstraps the app. Consumers: `darkmode`, `feedback`, `keyboard`, and `setbar` suites, each calling it **once per file in `beforeAll`** — the single-call contract is real but currently un-enforced (a second call in one window hits the surviving custom-element registry and `MusicElement.define`'s swallowed re-registration; ticketed [#779](https://github.com/wainwmr/spem-player/issues/779)). The optional `configure` callback runs after the fixture is injected but before `index.ts` is imported and the load event fires; an async `configure` is awaited.
- `waitForEvent(element, eventName, handler, c?, p?, b?)` — Promise-based event-wait helper used by ~30-50 call sites across `controls.test.ts` and `score.test.ts` (introduced by PR [#343](https://github.com/wainwmr/spem-player/pull/343), ticket [#115](https://github.com/wainwmr/spem-player/issues/115)). Resolves with the handler's return value, removes the listener after the handler settles.
- `expectedBar`, `expectedChoir`, `expectedPart` — module-level vars set as a side-effect of every `waitForEvent` call and read by callers' event handlers.

The mutable-globals expectation protocol is fragile twice over: overlapping `waitForEvent` calls race on the `expected*` vars, and the protocol cannot represent "unset vs zero", so consumers guard with truthiness and every zero-valued expectation is a dead assertion (choir/bar position is never actually asserted in any `score.test.ts` waiter). The redesign to a typed expectations object — with once-listener semantics and a pinned rejection path — is ticketed [#777](https://github.com/wainwmr/spem-player/issues/777), superseding closed Item [#270](https://github.com/wainwright1000/spem-tools/issues/270).

Media-mock convention: stub `HTMLAudioElement`/`HTMLMediaElement` playback with promise-faithful shapes (`play` → `mockResolvedValue(undefined)`), never `mockReturnThis()`. The current divergence between the fixture and `controls.test.ts`, and the fixture's missing `load` stub (the "Not implemented" stderr noise), are ticketed [#778](https://github.com/wainwmr/spem-player/issues/778).

`packages/pwa/src/test/helpers.test.ts` provides a single direct test of the happy path. The branch coverage for `waitForEvent` is almost entirely indirect, via the consuming test files; the rejection branch is the one uncovered line in the file ([#777](https://github.com/wainwmr/spem-player/issues/777)).

## Shared Vitest setup (`packages/pwa/src/test/setup.ts`)

`packages/pwa/src/test/setup.ts` runs before every Vitest suite (wired via the test config) and installs two pieces of global test infrastructure:

- `globalThis.__SPEM_TEST_SVG_LOADER` — fixture SVG loader consulted by `MusicScore.#loadSvg()` as a fallback after the `MusicScore.testSvgLoader` static. Installed as a global rather than the static because `vi.resetModules()` re-imports would lose a static property; the global survives. Typed by the ambient `declare global` in `packages/pwa/src/ts/common.ts`.
- A global `vi.mock("virtual:pwa-register", ...)` stub (PR [#540](https://github.com/wainwmr/spem-player/pull/540), ticket [#530](https://github.com/wainwmr/spem-player/issues/530)). `virtual:pwa-register` is supplied by vite-plugin-pwa at build time only; without the stub, any suite that transitively imports `packages/pwa/index.ts` (which imports `pwa-update.ts`) fails at import under Vitest on Windows, where Node rejects the unresolved virtual id. The stub returns a no-op `registerSW`.

Per-file overrides take precedence: `pwa-update-toast.test.ts` hoists its own `vi.mock("virtual:pwa-register", ...)` where it needs access to the registration callbacks. New suites needing different behaviour from a setup-level mock should follow that pattern rather than editing the shared setup.

## Prerequisites

- `pnpm build:ohm` must be run at least once before unit tests pass. Both the pwa
  `prebuild` and `check` scripts invoke it, so CI always sees a fresh bundle.
- `pnpm --filter @spem/pwa exec playwright install chromium firefox webkit` must be
  run before E2E tests. All three are declared projects in
  `packages/pwa/playwright.config.ts` with no `testMatch` filter, so every spec runs
  on all three; installing only chromium leaves two projects failing to launch.
  `doc/TESTING.md` is the canonical list, and `.github/workflows/pwa-e2e.yml` uses
  `playwright install --with-deps`. (This block previously said `npx playwright
  install chromium`, used npm rather than pnpm, and cited a `CLAUDE.md` that no
  longer exists. Corrected by the 2026-07-08 computed-style hunt.)

## Coverage

Coverage is run via `@vitest/coverage-v8`. As of 2026-05-18:

- `lily.ts`: 97.5% statements, 84.72% branch, 100% functions, 97.24% lines.
- `music-classes.ts`: 51.51% statements (many classes are exercised only indirectly).
- `config.ts`: 0% statements (object literal export not instrumented by v8 despite dedicated tests).

Branch coverage gaps tend to cluster around defensive paths (error handling, null checks) and edge cases in parser semantic actions.

## Known fragility

### Vitest harness facts that surprise (established by the 2026-07-08 scores hunt)

- **Vitest patches `process.exit` to throw**, it does not kill the worker. Calling it under test raises `Error: process.exit unexpectedly called with "N"`. So a module that uses `process.exit` as control flow fails loudly rather than crashing the run, but the throw then propagates into the module's *own* `try/catch`, which can execute cleanup code the test never intended (this is how a real `fs.rmSync` ran inside a unit test, [#785](https://github.com/wainwmr/spem-player/issues/785)).
- **`vi.clearAllMocks()` clears calls but not implementations.** A `mockImplementation` installed in one test survives into the next. Only `vi.resetAllMocks()` / `restoreMocks: true` undo it. `packages/scores/vitest.config.ts` sets none of these.
- **A partial `vi.mock("fs", ...)` leaves the unlisted functions real.** Spreading `importOriginal()` and overriding only `existsSync`/`mkdirSync` means `rmSync`, `statSync`, `globSync` and `realpathSync` still touch the disk.
- **Every vitest matcher is generic in the expected type** (`toBe: <E>(expected: E) => void`), so `expect(someString).toBe(123)` compiles. Type-checking a test file never validates its assertions; never read "it typechecks" as "the assertions are sound".
- **`packages/scores` type-checks its source but not its tests.** The package has its own `tsconfig.json` (`strict: true`, `typescript` devDependency) whose `include` covers only `src/lily` and the buildLilyData entry (`packages/scores/build/buildLilyData.ts`), and `check:types` runs in scores-ci; everything under `packages/scores/test/` stays outside it, type-stripped by esbuild, unchecked. Was tracked as [#787](https://github.com/wainwmr/spem-player/issues/787), declined (closed not_planned); recorded in `refactor-grammar-consistency.test.ts.md` item 8 (with the #756 cycle-2 gate's evidence) so it is not re-flagged.
- **Ambient environment leaks into scores tests.** `buildScores.mjs` reads `LILYPOND_CMD`, which `doc/BUILD.md` tells developers to set. `buildScores.integration.test.ts:429-431` guards with `delete envNoLilypond.LILYPOND_CMD`; the security suite did not, so it was red for any developer following the build doc while CI stayed green ([#785](https://github.com/wainwmr/spem-player/issues/785)). Any new scores test that reaches `lilypondCommand` must neutralise the variable.
- **An unguarded test-cleanup `rmSync` throws on a Windows file lock and fails a green test.** `rmSync(dir, { recursive: true, force: true })` in an `afterEach` (or a per-test `finally`, as in `worktree-ports.test.ts`) swallows only `ENOENT`; a transient lock on a fixture file (antivirus, Windows Search indexing a just-written file, a parallel process) throws `EPERM`/`EBUSY`, and Vitest then marks a test whose body passed as FAILED. Six test files across both packages run this exact cleanup unguarded (`buildScores.test.ts`, `buildScores.integration.test.ts`, `postprocessSvg.test.ts`, `postprocessSvg.cli.integration.test.ts`, `ohm-build-normalise.test.ts`, `worktree-ports.test.ts`). `buildScores.mjs:419-424` guards the identical cleanup in production precisely against the Windows-lock case, with the comment "must not clobber [the diagnostic]". Probe-verified on Windows (2026-07-17 buildScores.test.ts hunt): `rmSync` threw `EPERM` with the fixture held by another process, and an `afterEach` throw failed a passed test under Vitest 4.1.10. New tmpdir fixtures should mirror the production guard (try/catch + warn, or `maxRetries`/`retryDelay`) rather than copy the bare form.

### Playwright harness facts that surprise (established by the 2026-07-08 computed-style hunt)

Each was measured on chromium 1228, firefox 1532 and webkit 2311; all three agree
unless stated. They matter because `packages/pwa/e2e/helpers/computed-style.ts` exists to prove
computed-CSS claims, and three of its own comments asserted the opposite of these.

- **The bracket-index form on a computed style does NOT return `undefined`.** CSSOM
  defines *dashed attributes* on `CSSStyleDeclaration`, so
  `getComputedStyle(el)["background-color"]` returns the resolved string. A test that
  claims to guard against a bracket-index implementation by reading a kebab-case
  property does not. What *is* caught: `getPropertyValue("backgroundColor")` returns
  `""`, so a camelCase name trips a non-empty guard. Unknown properties resolve `""`
  through `getPropertyValue` but `undefined` through the bracket form, which is what
  a typo test actually pins.
- **A fully transparent background does not serialise as `rgba(0, 0, 0, 0)`; it keeps
  its own channels.** `transparent`, an unset background and `rgba(0,0,0,0)` all give
  `"rgba(0, 0, 0, 0)"`, but `rgba(255,255,255,0)` and `#ffffff00` both give
  `"rgba(255, 255, 255, 0)"`. So `expect(bg).not.toBe("rgba(0, 0, 0, 0)")` is a check
  for one colour, not a transparency check ([#789](https://github.com/wainwmr/spem-player/issues/789)).
  The `rgba(...)` form for any alpha below 1 is CSSOM-mandated legacy colour
  serialisation, not a Chromium quirk.
- **`document.elementFromPoint()` inside the viewport never returns `null`.** With no
  fixture it resolves `<BODY>` on chromium and webkit and `<HTML>` on firefox. The
  null branch is reachable only off-viewport. A negative test that relies on an
  unknown property resolving `""` therefore passes with its fixture deleted.
- **Playwright's two element handles have different types, and only one carries
  `.style`.** `Locator.evaluate<R, Arg, E extends SVGElement | HTMLElement>` hands the
  callback an `SVGElement | HTMLElement`, both of which extend `ElementCSSInlineStyle`,
  so `el.style` compiles; `document.elementFromPoint()` returns `Element`, which does
  not, so `el.style` is `TS2339`. `window.getComputedStyle` accepts a bare `Element`.
  Annotating a locator callback `(el: Element, ...)` therefore makes an inline-style
  read a compile error — the cheapest available guard against the jsdom failure mode
  the #1074 rule exists to prevent.
- **A `rejects.toThrow(/regex/)` can match the wrong guard.** Helper messages that
  interpolate `${selector}` put the fixture id into every throw, and Playwright's own
  locator errors quote the selector too. A regex matching a substring of the fixture
  id (for example `/transparent/` against `#transparent-fixture`) proves nothing.
  Anchor on guard prose no Playwright error can produce.
- **`waitForLoadState` waits for nothing already reached, and event delivery is
  asynchronous.** After a default `goto` (waitUntil "load"), a later
  `page.waitForLoadState("load")` resolves immediately from known lifecycle state,
  and a `page.on("request")`/console event raised in the browser may not yet have
  reached the Node client when an assertion reads the collected array. The real
  bound is a flush round trip (`page.evaluate(() => undefined)`, the
  page-errors.ts teardown pattern) before asserting on collected events
  (established by the 2026-07-16 third-party-stall hunt).
- **e2e is a nightly detector, not a merge gate.** `.github/workflows/pwa-e2e.yml`
  triggers only on `schedule` (02:00) and `workflow_dispatch`, and `ci` is
  `check && build && test:unit`. This is deliberate (`doc/CI.md`: "without adding
  friction to the pull request workflow"). Read "the e2e suite would catch it" as
  "would report it on `main`, the following night", never as "would block it".

### Mutable global state and module isolation

`lily.ts` exports `scores` and `barCount` as module-level mutable globals. `notesByQuant` and `ranges` were previously module-level but are now local to `processLilypond()` and returned in `LilypondData` (PRs #105/#106). `MusicCanvas.ts` caches the returned Maps in instance fields during `#init()`.

The `setupLilypondParser` test previously asserted `dict.length === 0`; since `dict` no longer exists as a module-level export, that assertion has been removed or updated. Vitest module isolation remains relevant for `scores` and `barCount`.

Implication: tests of modules with mutable globals are silently dependent on Vitest's default isolation behaviour. Disabling isolation (e.g. for performance) would break tests in `lily.test.ts`, `canvas.test.ts`, `controls.test.ts`, and `spem.test.ts`.

### Full-suite CPU contention

Parser-intensive tests slow down ~3× under full suite load compared to isolation:

- `lily.test.ts` / `processLilypond`: ~3.4s isolated, ~6.6s full suite.
- `score.test.ts` / all-bars SVG load: ~2.6s isolated, ~7.2s full suite.
- Full suite (`pnpm --filter @spem/pwa test:unit`): ~60s wall-clock for 345 tests.

The slowdown under full suite load is CPU contention from parallel test file initialisation, not a code defect. PR #345 (2026-05-24, commit `ecbfa12`) restored `maxWorkers: 4` and `testTimeout: 10000` in `packages/pwa/vite.config.ts` to keep the suite stable.

### Ohm bundle staleness

Any test importing `lily.ts` or the Ohm grammar bundle will fail if `npm run build:ohm` has not been run after a grammar change. The error is typically a module-not-found or parse failure on the bundled grammar file.

### Coverage instrumentation gaps

v8 coverage (via `@vitest/coverage-v8`) does not instrument plain object literal exports as executable code. Modules such as `config.ts` that export `export default { ... }` show 0% coverage even when tests actively read from the object. This is a known instrumentation limitation, not a test gap.

Implication: 0% coverage on data-only modules should not trigger alarm. Verify by checking whether the test file imports and asserts against the module's values before treating it as uncovered.

### Playwright flakiness

E2E tests require a production build (`pnpm run build`); `playwright.config.ts` starts
`pnpm preview` against it. Running against a stale build is a known risk (ticket #239).
Because the suite is a nightly detector rather than a merge gate (see the harness-facts
block above), a stale-build failure is discovered a day after the change that caused it.

### Shared test setup drift

The four integration suites (`darkmode.test.ts`, `feedback.test.ts`, `keyboard.test.ts`, `setbar.test.ts`) formerly shared near-identical `beforeAll` blocks; [#740](https://github.com/wainwmr/spem-player/issues/740) extracted them into `setupIntegrationFixture` (see § Shared test helpers), closing [#694](https://github.com/wainwmr/spem-player/issues/694). (The dead `matchMedia` mock was removed from all four files in #683, 2026-06-22.)

Residual drift risk moved up a level: the fixture's `BASE_INTEGRATION_FIXTURE` is hand-maintained replica markup that drifts from `index.html` (already missing `#feedback-trigger`, the tooltip wrappers, and the title-group; the class is documented on [#752](https://github.com/wainwmr/spem-player/issues/752), which also names the duplicate `feedback-modal` id). An `index.ts` bootstrap change that queries a new production element fails only via the swallowed load-event channel, so keep the fixture in step with `index.html` when touching either.
