# Refactor report — packages/pwa/worktree-ports.ts

- **Generated:** 2026-07-09 23:10 UTC
- **Updated:** 2026-07-09 23:10 UTC
- **Commit:** b19898c
- **Scope:** packages/pwa/worktree-ports.ts
- **Target file hash:** 7a2e94d213e469f4ecb3a49ddace54867e32b22b315e12df35bce275f42b0dc3
- **Reviewers:** spawned: spem-code-reviewer, spem-type-design-analyzer, spem-silent-failure-hunter

## Summary

- Defects: 1 (user-facing: 0, internal: 1)
- Tech Debt: 7
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: TBD
- Tech debt filed: TBD
- Audited: 2026-07-09

## 1. File-level summary

`packages/pwa/worktree-ports.ts` resolves a per-worktree port offset so multiple agent worktrees can run Vite dev/preview servers concurrently without colliding. The offset is read from `SPEM_PORT_OFFSET` first, then from a `.worktree-offset` file found by walking up from the module's own location to the worktree root. It exports `DEV_PORT` (base 5173) and `PREVIEW_PORT` (base 4173) as module-load constants. The file is imported at config-eval time by `packages/pwa/vite.config.ts` and `packages/pwa/playwright.config.ts`.

## 2. Code character

Small, defensive, import-time configuration module. Heavily commented (the file explains the env-vs-file precedence, the module-relative walk, and the never-throw guarantee). Uses synchronous filesystem calls at module load, which is intentional for config-eval but means failures are baked into the constants. Tests are worktree-agnostic and mock the filesystem where needed.

## 3. Markers and attack vectors

- **Filesystem input:** `readWorktreeOffset` walks the tree and reads `.worktree-offset`. A present-but-unreadable file is silently treated as absent.
- **Environment input:** `SPEM_PORT_OFFSET` is read from `process.env` at module load.
- **Unbounded integer arithmetic:** `parseOffset` accepts any non-negative integer, and the constants add it to fixed base ports, so an oversized offset produces invalid TCP ports.
- **Import-time side effects:** `DEV_PORT` and `PREVIEW_PORT` resolve the offset once at import; callers cannot re-resolve or observe the resolution source.

## 4. Test coverage

- Statements: 95%
- Branches: 92.85%
- Functions: 100%
- Lines: 100%
- Untested branch: line 67, the filesystem-root backstop (`parent === dir`), deliberately left uncovered because mocking `dirname` to reach it is judged more brittle than the guard itself.

The suite covers `parseOffset` value cases, `readWorktreeOffset` walk/ceiling/nearest-wins/unreadable cases, and `portOffset` env-vs-file precedence.

## 5. Call frequency

- `packages/pwa/vite.config.ts` imports `DEV_PORT` and `PREVIEW_PORT` at config-eval.
- `packages/pwa/playwright.config.ts` imports `PREVIEW_PORT` at config-eval.
- `portOffset()` is invoked twice at module load (once per constant) when `SPEM_PORT_OFFSET` is unset, causing the filesystem walk to run twice.

## 6. Static analysis findings

Reviewers applied:

- `spem-code-reviewer`: no high-confidence findings.
- `spem-type-design-analyzer`: six improvement/design findings (unbounded offset, import-time constants, plain `number` types, 1000-gap magic constants, file-content normalisation, repeated `portOffset()` calls).
- `spem-silent-failure-hunter`: three findings (silent unreadable offset, malformed offset collapse, baked constants).

Windows anti-pattern screen **W04** fired on `fileURLToPath` but was classified as a known false positive: the usage is the canonical `fileURLToPath(import.meta.url)` pattern and is drive-letter-safe.

## 7. Defects

- **internal** — `parseOffset` imposes no upper bound, so a large offset (e.g. `70000`) produces TCP ports outside the valid 0-65535 range and breaks Vite/Playwright bind. Tracked as ticket [#792](https://github.com/wainwmr/spem-player/issues/792) — *Large port offset breaks dev/preview server bind*.

## 8. Tech Debt

- `packages/pwa/worktree-ports.ts:50-54` — `readWorktreeOffset` silently swallows any `readFileSync` error as `undefined`, making present-but-unreadable offset files indistinguishable from absent ones. Concern: `maint`.
- `packages/pwa/worktree-ports.ts:78-81` — `parseOffset` silently maps malformed, negative, or non-integer values to `0`, hiding typos in `SPEM_PORT_OFFSET` or `.worktree-offset`. Concern: `maint`.
- `packages/pwa/worktree-ports.ts:104-105` — `DEV_PORT` and `PREVIEW_PORT` are import-time snapshots of impure state; callers cannot inspect the resolution outcome or re-resolve after env changes. Concern: `none` (design).
- `packages/pwa/worktree-ports.ts:104-105` — The 1000-gap between dev and preview ports relies on two magic constants (`5173`, `4173`) only guarded by a test assertion. Concern: `maint`.
- `packages/pwa/worktree-ports.ts:104-105` — `portOffset()` is called twice at module load, so the `.worktree-offset` filesystem walk runs twice when the env var is unset. Concern: `simp`.
- `packages/pwa/worktree-ports.ts:51` — `readWorktreeOffset` returns `readFileSync(...).trim()` verbatim; multi-line files or comments pass downstream and `parseOffset` silently degrades them to `0`. Concern: `maint`.
- `packages/pwa/src/test/worktree-ports.test.ts:21-24` — The test "DEV_PORT / PREVIEW_PORT apply the resolved offset to the base ports" is tautological because it asserts the constants equal their own definition. Concern: `maint`.

## 9. Investigations

None identified.

## 10. False Positives

- Windows anti-pattern **W04** (`fileURLToPath` without drive-letter handling) fired at lines 27 and 46, but the parameter is `metaUrl` defaulting to `import.meta.url`, which is the canonical drive-letter-safe pattern. No action needed.

## 11. Known / Yeah-We-Know

None identified.

## 12. Resolved

None identified.
