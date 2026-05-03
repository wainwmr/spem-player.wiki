# Refactor Report: config.ts

- **Generated:** 2026-05-03
- **Commit:** 97a6aa2
- **Target file hash:** 2f82f6cc4978671a98dd14f6392ebb6c0d8bf06e

## File

`src/ts/config.ts` (25 lines)

## Coverage

Not directly tested (static data module).

## Bugs Found

0 bugs.

## Refactor Opportunities

### 1. No runtime validation

The `barno` and `bartime` arrays are manually maintained and must stay in sync. A build-time or runtime check that each recording's `barno` and `bartime` arrays have the same length would catch copy-paste errors.

### 2. `choirs` array structure is implicit

`config.choirs[0]` contains display names, and `config.choirs[0].length` is used as the canonical choir count throughout the app. This is fragile. Consider adding an explicit `choirCount` property.
