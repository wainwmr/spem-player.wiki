# Architecture — Test

- **Generated:** 2026-05-16 (stub)
- **Updated:** 2026-05-16
- **Commit:** _stub — to be populated by first bug-hunt covering these files_

This page documents the test architecture — unit tests via Vitest, end-to-end tests via Playwright, and shared dependencies. It is the canonical reference for any ticket touching `src/test/`, `e2e/`, or the test configuration.

## Overview

_(stub — populated by bug-hunt sessions)_

## Files in scope

- `src/test/*.test.ts` — Vitest unit tests (jsdom environment).
- `e2e/*.spec.ts` — Playwright end-to-end tests (real browser).
- See `Architecture-Tooling` for test configuration details (vite.config.ts, playwright.config.ts).

## Test pyramid

_(stub — populated by bug-hunt sessions; expected: which behaviours are unit-tested vs e2e, jsdom limitations, MusicElement lifecycle constraints)_

## Prerequisites

Per CLAUDE.md:

- `npm run build:ohm` must be run at least once before unit tests pass.
- `npx playwright install chromium` must be run after `npm install` before E2E tests.

## Coverage

_(stub — populated by bug-hunt sessions)_

## Known fragility

_(stub — populated by bug-hunt sessions; expected topics: Ohm bundle staleness causing test failures, jsdom DOM lifecycle, Playwright flakiness)_
