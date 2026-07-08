# Refactor report — packages/pwa/e2e/computed-style.spec.ts

- **Generated:** 2026-07-08 13:51 UTC
- **Updated:** 2026-07-08 13:51 UTC
- **Commit:** 110b599
- **Scope:** packages/pwa/e2e/computed-style.spec.ts
- **Target file hash:** 968da00fa8c927f8a5bc87c68e06888dfc68c1b217884f536f5f89a550091ee4
- **Reviewers:** hand-applied: code-reviewer, pr-test-analyzer, silent-failure-hunter, type-design-analyzer (ZIMI, first pass); spawned: spem-code-reviewer, spem-pr-test-analyzer, spem-silent-failure-hunter, spem-type-design-analyzer (CLAUDE, second pass)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 13
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: TBD
- Tech debt filed: TBD
- Audited: 2026-07-08

## a. File-level summary

`computed-style.spec.ts` is a Playwright end-to-end spec that exercises the reusable computed-style assertion helper in `packages/pwa/e2e/helpers/computed-style.ts` (#714). The helper is the test-of-record pattern for the #1074 rule: when a fix turns on a computed CSS property or the cascade, the proof must be a real-browser read because jsdom does not compute the cascade. The spec creates synthetic DOM fixtures and asserts that `getComputedStyleValue`, `expectComputedStyle`, `expectComputedStyleNot`, `expectElementFromPointStyle`, and `assertReadableInMode` resolve or reject as documented.

Consumption path: `packages/pwa`'s `e2e` script (`playwright test`), reached from the repo root as `pnpm run e2e`. `playwright.config.ts` sets `testDir: ./e2e` and declares three projects (chromium, firefox, webkit) with no `testMatch` filter, so every spec runs on all three. The spec is typechecked by `check:types:e2e` (`tsconfig.e2e.json`, `include: ["e2e"]`) and linted by `eslint .`; it is outside `check:format`, which is scoped to `src/`.

**The suite is a nightly detector, not a merge gate.** `.github/workflows/pwa-e2e.yml` triggers only on `schedule` (02:00) and `workflow_dispatch`, and the `ci` script is `check && build && test:unit`. This is deliberate and documented (`doc/CI.md`, "without adding friction to the pull request workflow"). The consequence for everything below: a regression these assertions would catch lands on `main` first and is reported the following night.

## b. Code character

The file is small (180 lines), well-commented, and follows the existing e2e conventions. Tests are grouped under a single `test.describe` with a `beforeEach` that navigates to `/`. Each test creates a fixture element, asserts helper behaviour, and relies on page navigation for cleanup. The style is explicit and readable.

The file states its own standard at lines 97-100 — *"Negative cases — prove the assertions discriminate (a test-of-record helper that can only pass is worthless)"* — and again at 112-113, *"Match the guard's message so the test cannot pass on an unrelated throw."* Both are the right instincts. The second-pass finding is that the file meets those standards for the helper's four **guards** and for none of its three **value assertions**. The author anticipated the failure modes a guard can express and left the rest to prose.

Every fixture applies its styles **inline** (`:26`, `:46`, `:66-68`, `:88-89`, `:108`, `:131-133`, `:150-152`, `:167-169`). That single stylistic choice is the common root of Tech Debt items 4 and 5: an inline style makes an assertion's outcome invariant to the cascade, which is the one thing this helper exists to read.

## c. Markers and attack vectors

- None identified. No `TODO`/`FIXME`/`skip`/`only(`, no `@ts-` escapes, no lint disables.
- Changed once ever, by `663d2a1` (PR #715, ticket #714), which created the spec and its helper together.

## d. Test coverage

Instrumented coverage was not run: the target is a low-risk per-file e2e spec, and the analyse gate is per-file AND risk >= medium.

The meaningful coverage question for a test-of-record is not a percentage but *which mutations of the module under test does this spec fail on?* Answered by mutation reasoning and confirmed against the sibling spec:

- **Guards (four): covered.** The two non-empty guards, the transparent-background guard, and the foreground-equals-background guard each have a negative test that rejects.
- **Value assertions (three): uncovered.** Delete `expectComputedStyle`'s `.toBe`, `expectComputedStyleNot`'s `.not.toBe`, or `expectElementFromPointStyle`'s final `.toBe`, and both consuming specs stay green.
- **`assertReadableInMode`'s `mode` parameter: uncovered.** Swap its light/dark branches and all eight tests pass.
- **`expectElementFromPointStyle`'s computed-cascade contract: uncovered repo-wide.** Its only consumer is this spec; both of its fixtures are inline-styled.
- **`getComputedStyleValue`'s computed-cascade contract: covered, but by a sibling.** `lightmode-contrast.spec.ts` injects `#test-help-link` with no inline colour, so an inline read resolves `""` and trips the non-empty guard. That property is maintained there for an unrelated reason, so the defence is incidental.
- **`elementFromPoint`'s null branch: uncovered.** No test passes an off-viewport coordinate.

## e. Call frequency

The helper is imported by `computed-style.spec.ts` and `lightmode-contrast.spec.ts`. Within that, `expectElementFromPointStyle` and `assertReadableInMode` have exactly **one** call site each, both in this spec; `getComputedStyleValue` and `expectComputedStyleNot` are also invoked from `lightmode-contrast.spec.ts`. The spec is invoked whenever the e2e suite runs, via `pnpm --filter @spem/pwa e2e` (nightly and on `workflow_dispatch`), across all three browser projects.

## f. Static analysis findings

- No Windows-hostile anti-patterns detected (`grep_windows_antipatterns.py`, clean on both spec and helper).
- No markers or suspicious constructs.
- Two probes were run to verify reviewer claims at source rather than adopt them, each on `about:blank` across chromium 1228, firefox 1532 and webkit 2311. Results: `getComputedStyle(el)["background-color"]` returns the resolved string, not `undefined` (CSSOM dashed attributes); `getPropertyValue("backgroundColor")` returns `""`; a fully transparent background serialises with its own RGB channels (`rgba(255, 255, 255, 0)`), not as `rgba(0, 0, 0, 0)`. Both probes refuted a comment in the target. See `Architecture-Test` § Playwright harness facts that surprise.

## g. Defects

None identified. Every finding below is real but not broken: nothing in the repository produces a wrong result today.

## h. Tech Debt

Items 1 and 2 are the first hunt's (ZIMI, blind); items 3 to 13 are the second pass's (CLAUDE, having read the first report).

1. [#788](https://github.com/wainwmr/spem-player/issues/788) — `packages/pwa/e2e/computed-style.spec.ts:161-179` — Add a negative test for `expectElementFromPointStyle` when no element exists at the requested point. The helper throws `/no element at/` but this branch is not exercised; a regression that broke the guard would pass the suite. Second pass confirms and sharpens: mutating to `if (!el) return expected;` turns a probe of a nonexistent coordinate into a false green. RR-TD, maintainability (Q7).
2. [#788](https://github.com/wainwmr/spem-player/issues/788) — `packages/pwa/e2e/computed-style.spec.ts:42-58` — Add a negative test for `expectComputedStyleNot` when the resolved value equals the excluded value. The existing test only proves the helper accepts a mismatch; it does not prove the helper rejects a match. Superseded in scope by item 3, which finds the same gap on all three value assertions. Maintainability (Q7).
3. [#788](https://github.com/wainwmr/spem-player/issues/788) — `packages/pwa/e2e/computed-style.spec.ts:34-39` — None of the helper's three value assertions has a test that fails when it is deleted. This matters most for `expectComputedStyleNot`, the sole operative assertion in `lightmode-contrast.spec.ts:40-54`, which is the regression cover for #569 (white-on-white help links and feedback controls, fixed in `83230fe`). Its companion test compares light against dark with `toEqual`, catching only a mode-varying colour, never one that is white in both modes. A silently non-asserting `expectComputedStyleNot` re-ships #569. Maintainability (Q7).
4. [#788](https://github.com/wainwmr/spem-player/issues/788) — `packages/pwa/e2e/computed-style.spec.ts:81-95` — `assertReadableInMode`'s mode-to-theme mapping is unpinned. Swapping the `light` and `dark` branches leaves all eight tests green: the app defaults to dark (`src/ts/url.ts:23`, pinned by `smoke.spec.ts`), so the mutant's assertions still hold, and the readability check cannot tell the modes apart because `#rm-fixture` carries inline colours no theme can touch. The `mode` parameter is decorative. Maintainability (Q7).
5. [#788](https://github.com/wainwmr/spem-player/issues/788) — `packages/pwa/e2e/computed-style.spec.ts:60-79` — `expectElementFromPointStyle`'s computed-cascade read is unpinned repo-wide. It has its own `getComputedStyle` call, separate from `getComputedStyleValue`'s, and exactly one consumer; both of that consumer's fixtures are inline-styled, so an inline-style read returns the identical string. Give `#pt-fixture` its background from an injected `<style>` rule. Maintainability (Q7).
6. [#788](https://github.com/wainwmr/spem-player/issues/788) — `packages/pwa/e2e/computed-style.spec.ts:141` — `rejects.toThrow(/transparent/)` is not pinned to its guard. The fixture is `#transparent-fixture`, and the non-empty guard interpolates the selector into its own message, so a throw from the wrong guard matches; so does a Playwright locator error. Under the current config (no `actionTimeout`), deleting the fixture makes the assertion pass on the locator TimeoutError, and the test goes red only via the separate test timeout. Tighten to `/background is transparent/`. Maintainability (Q7).
7. [#788](https://github.com/wainwmr/spem-player/issues/788) — `packages/pwa/e2e/computed-style.spec.ts:50-51` — The comment asserts a false DOM fact: *"The bracket-index form would return undefined here"*. CSSOM defines dashed attributes, so the bracket form returns the resolved string on all three engines (measured). The test pins a real, different mutation (camelCase through `getPropertyValue` resolves `""`), but its comment misattributes the coverage. Maintainability (Q7, comments).
8. [#788](https://github.com/wainwmr/spem-player/issues/788) — `packages/pwa/e2e/computed-style.spec.ts:164-171` — The point-typo test's fixture is inert. `getPropertyValue("bg-colr")` resolves `""` on every element, so the guard throws whatever `elementFromPoint(10, 10)` returns (measured: `<BODY>` on chromium and webkit, `<HTML>` on firefox). Delete the fixture and the test still passes, though its comment claims to exercise the point-read path. Maintainability (Q7).
9. [#789](https://github.com/wainwmr/spem-player/issues/789) — `packages/pwa/e2e/helpers/computed-style.ts:42-45` — The module's central invariant, read the cascade and never the inline style, is expressed nowhere in the types at the one site where it can be violated. Playwright types the locator callback handle as `SVGElement | HTMLElement`, both of which carry `.style`, so `el.style.getPropertyValue(prop)` typechecks clean. Annotating `(el: Element, prop: string)` makes it `TS2339`, because `Element` does not extend `ElementCSSInlineStyle` while `window.getComputedStyle` still accepts it. Maintainability (Q7, a compiler-enforced invariant).
10. [#789](https://github.com/wainwmr/spem-player/issues/789) — `packages/pwa/e2e/helpers/computed-style.ts:175-179` — `assertReadableInMode`'s transparent guard compares against one string, so it rejects one serialisation rather than transparency. `rgba(255, 255, 255, 0)` is fully transparent, is not the guarded string, and passes; the follow-on differ-check passes too. The helper would certify white text on a fully transparent white background as readable. Its docstring (`:137-139`) and inline comment (`:172-174`) both assert the property the code lacks. Not broken today: the sole consumer passes `rgba(0, 0, 0, 0)`, the one value at which the guard works. Maintainability (Q7).
11. [#789](https://github.com/wainwmr/spem-player/issues/789) — `packages/pwa/e2e/helpers/computed-style.ts:13-15` — The docstring repeats the false bracket-index claim of item 7 (*"robust for properties like `background-color` that the bracket/camelCase form would miss"*). The camelCase half is correct; the bracket half is not. Maintainability (Q7, comments).
12. `packages/pwa/e2e/helpers/computed-style.ts:69`, `:112` — `expected: string` admits `"rgba(0, 0, 0, 0)"`, so `expectComputedStyle(page, sel, "background-color", "rgba(0, 0, 0, 0)")` typechecks and passes for nearly any element, asserting nothing. The same file rejects that exact string as a non-proof at `:175-179`. No live instance, and a caller types it deliberately. RR-only: the two type-level remedies (a kebab-case template-literal type; a `csstype` whitelist) each cost more than the bug they prevent, and the `csstype` route would make a static package the arbiter of what CSS exists, reintroducing the module's own founding error. Qualifier: none.
13. [#780](https://github.com/wainwmr/spem-player/issues/780) — `packages/pwa/e2e/helpers/computed-style.ts:172-174` — The comment says "The suite is Chromium/WebKit"; the Playwright config runs chromium, firefox and webkit. **Already tracked**, and not re-filed: recorded as Refactor item 8 in `refactor-lightmode-contrast.spec.ts.md`, riding along in #780's PR. Recorded here so a future hunt of this file does not rediscover it. Two further false claims in the same three-line block, found by the second pass, are covered by items 10 and 11.

## i. Investigations

None identified.

## j. False Positives

1. `packages/pwa/e2e/computed-style.spec.ts` (whole file) — **"Every fixture is inline-styled, so this test-of-record never exercises a cascade, and a helper that read inline styles would pass all eight tests."** The first clause is true; the conclusion does not follow, and the finding was raised and refuted within the second-pass hunt. `lightmode-contrast.spec.ts:22-37` injects `#test-help-link` with no inline colour so the `#help a` SCSS rule supplies it, then reads it through `getComputedStyleValue` and `expectComputedStyleNot`. An inline-reading regression resolves `""` there, trips the non-empty guard, and that spec fails. `expectComputedStyle`, `expectComputedStyleNot` and `assertReadableInMode` all delegate to `getComputedStyleValue`, so the shared read path is defended by the sibling. Only `expectElementFromPointStyle`, which does not delegate, survives the refutation — recorded as Tech Debt item 5. An isolated per-spec gap is not a gap when a sibling suite guards the module in concert. Recorded so it is not re-raised.

## k. Known / Yeah-We-Know

None identified.

## l. Resolved

None identified.
