# Architecture — Test

- **Generated:** 2026-05-16 (stub)
- **Updated:** 2026-05-18
- **Commit:** c0b846e

This page documents the test architecture — unit tests via Vitest, end-to-end tests via Playwright, and shared dependencies. It is the canonical reference for any ticket touching `src/test/`, `e2e/`, or the test configuration.

## Overview

The project uses two test layers: Vitest for unit tests (jsdom environment) and Playwright for end-to-end browser tests (real Chromium). There is no integration test layer between them.

Unit tests cover individual modules in isolation. E2E tests cover user-facing paths through the full application. The e2e suite is small (3 files, ~15 tests) and focuses on smoke tests and boundary navigation.

## Files in scope

- `src/test/*.test.ts` — Vitest unit tests (jsdom environment).
- `e2e/*.spec.ts` — Playwright end-to-end tests (real browser).
- See `Architecture-Tooling` for test configuration details (vite.config.ts, playwright.config.ts).

## Test pyramid

**Unit tests (Vitest + jsdom):**
- Fast, run in Node.js with mocked DOM.
- Cover module-level behaviour: parsing, state transitions, utility functions.
- jsdom limitations: no layout engine, no CSS custom property computation unless explicitly mocked, no Web Audio API.

**E2E tests (Playwright + Chromium):**
- Slow, run against a built application served on `http://localhost:4173`.
- Cover user paths: page load, interaction, keyboard input, URL state.
- Only Chromium is installed in the CI/dev environment. Firefox and WebKit tests fail with missing binary errors unless `npx playwright install` is run for those engines.

**Not covered:**
- Audio playback (no e2e test clicks play).
- Canvas interaction (no e2e test simulates hover or click on `music-canvas`).
- SVG score loading verification (page-load test checks element visibility, not SVG content).
- Mobile/touch behaviour (ticket #10 is unverified by e2e).

## Prerequisites

Per `AGENTS.md`:

- `npm run build:ohm` must be run at least once before unit tests pass.
- `npx playwright install chromium` must be run after `npm install` before E2E tests.

## Coverage

- Vitest coverage is reported via `@vitest/coverage-v8`.
- E2E tests are excluded from coverage reporting.
- `canvas` and `jsdom` are available in the unit test environment.

## Known fragility

- **Ohm bundle staleness:** if `src/ohmjs/ly-grammar.ohm` changes but `npm run build:ohm` is not rerun, unit tests that depend on the grammar will pass against stale bundles.
- **Stale build risk:** e2e tests run against the preview server. If a previous build is still running, tests may pass against stale code. See ticket #239.
- **Browser binary gaps:** only Chromium is installed. Firefox and WebKit tests are skipped by default in this environment.
- **jsdom DOM lifecycle:** custom elements may not fully initialise in jsdom the same way they do in a real browser. Event timing and `attributeChangedCallback` firing order can differ.
- **jsdom CSS custom properties:** `getComputedStyle(document.body)` in jsdom returns an empty style object unless properties are explicitly set on the element. Tests that always set properties before calling `colors()` never exercise the `defaultColors` fallback branch, giving false confidence in coverage reports.
- **High coverage masking boundary gaps:** `common.ts` reports 96% line coverage, yet `getBarFromTime()` and `getTimeFromBar()` — functions called at 60 Hz during playback — lack boundary tests for exact tempo change points and the final bar. High line coverage does not imply edge case coverage for hot-path functions.
- **Tests documenting buggy behaviour:** `common.test.ts` asserts `toNum(-1, true)` returns `-1`, documenting that negative values pass through when no `max` is provided. This is the behaviour that allows `MusicElement.setBar()` to accept negative bars (Workbench #61). Tests that assert current buggy behaviour silently lock it in place.
- **Test asserting buggy behaviour:** `e2e/smoke.spec.ts` asserts that bar input clamps to 137, but `e2e/bar-navigation.spec.ts` confirms bar 139 is valid. This discrepancy suggests the test documents incorrect application behaviour rather than verifying correct behaviour. See Workbench #121.
- **Coverage fallacy:** Line coverage alone is an insufficient metric for test quality. Branch coverage (95.83% for `common.ts`) is closer, but neither captures whether boundary conditions and inverse properties are tested.
