# Refactor Report: packages/pwa/src/test/controls.test.ts

**Generated:** 2026-06-10
**Scanned by:** KIMI
**Last run:** 2026-06-10

## 1. Scope

Vitest unit tests for `MusicControls` custom element. 25 tests, ~639 lines.

## 2. Invariants

- Tests must accurately assert event detail and DOM state.
- `waitForEvent` helper must resolve/reject correctly.
- No test should silently pass a broken assertion.

## 3. Markers and attack vectors

No TODO/HACK/BUG/FIXME markers found.

## 4. Findings

### Refactor items

- **`matchesWildcard` lacks regex escaping** (lines 11–14). The helper converts `*` to `.*` but does not escape other regex metacharacters (`.`, `?`, `+`, etc.). Current usage (`/audio/*/default.mp3`) is safe, but the helper is fragile if reused.

- **Unnecessary Promise wrapping in event handlers** (lines 146–158, 247–263). `handleAudioStarted` and `handleChange` are already `async`; wrapping their bodies in `new Promise((resolve, reject) => { ... })` is redundant. The `try/catch` around `expect` calls is also unnecessary — Vitest catches assertion errors in async handlers automatically.

### Investigations

- **Mutable global state in `waitForEvent`** (helpers.ts, tracked by Item #270). `expectedBar`, `expectedChoir`, `expectedPart` are module-level mutable globals. Two overlapping `waitForEvent` calls race on these variables. The architecture page documents this as a known fragility.

## 5. Cross-cutting implications

The broken `.not.toBeNull` assertion (found during this hunt, filed as Ticket #541) affects 12 call sites within this file. Fixing it validates that event detail assertions actually guard against null-detail regressions.

## 6. Already tracked

- Item #270 — redesign `waitForEvent` to closure-based expectations.

## 7. Action items

| Priority | Item | Owner |
|---|---|---|
| High | Fix Ticket #541 (broken assertion) | — |
| Low | Simplify `handleAudioStarted`/`handleChange` Promise wrapping | — |
| Low | Escape regex metacharacters in `matchesWildcard` or replace with a robust matcher | — |
