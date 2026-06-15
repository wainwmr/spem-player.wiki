- **Generated:** 2026-06-14 08:06 UTC
- **Updated:** 2026-06-15
- **Commit:** 96cfce4
- **Target file hash:** 8ee0c7809ff2525da833524a0cd8cc2ac62434ba6d20f475c15dc6e36f2718d5
- **Scope:** packages/pwa/eslint.config.js

## Summary

- Defects: 1 (user-facing: 0, internal: 1)
- Tech Debt: 4
- Investigations: 1
- False Positives: 1
- Dispositions: open 2, fixed 1, accepted 0, resolved 4
- Bugs filed: 1
- Audited: 2026-06-14

## File-level summary

`packages/pwa/eslint.config.js` (73 lines, 2230 bytes) is the ESLint flat configuration for the Spem Player PWA. It composes the base configs (`@eslint/js` recommended, `typescript-eslint` recommended, `eslint-config-prettier`) with project-specific overrides for application source (`src/**/*.ts`, `*.ts`), unit tests (`src/**/*.test.ts`), and a block targeting monitor/scripts `.mjs` files. A final config object honours `.gitignore` via `includeIgnoreFile` (imported from the bundled `eslint/config`), so the manual `ignores` array lists only the non-gitignored paths (`tests-local/`, `probes/`, `.dependency-cruiser.cjs`).

The file moved to `packages/pwa/` in the workspace restructure (#599/#601) and is consumed by `eslint . --max-warnings 0` (via the package's `check:lint` script) run **from `packages/pwa`**, and by the VS Code ESLint extension. No root, CI, or workspace-wide lint invocation was found, so `eslint .` only ever traverses `packages/pwa`.

## Code character

Low complexity, high change frequency. The #599/#601 restructure shifted every line and had added a dead monitor/scripts override block; #616 removed it (monitor now has its own config) and #621 removed the unused type-aware parsing. Remaining risks:

- **Pattern fragility:** the `files` arrays use narrow globs that do not cover all TypeScript files, creating an implicit two-tier lint regime.
- **Resolved (#616 / #621):** the dead override block and the unused type-aware parsing are gone.
- **Version drift:** `ecmaVersion: 'latest'` tracks the newest ECMAScript version automatically (Tech Debt 3).

No markers (TODO, HACK, BUG). Comments acknowledge technical debt explicitly.

## Markers and attack vectors

- **Mapped:** None.
- **Unmapped:** None.
- **Pattern gap:** `files: ['src/**/*.ts', '*.ts']` (line 19) only matches root-level and `src/` `.ts` files. Files in `packages/pwa/e2e/` receive the default recommended rules without the project's relaxations.
- **Dead-glob attack vector — fixed in [#616](https://github.com/wainwmr/spem-player/issues/616):** the dead monitor/scripts override block was removed and `packages/monitor` now has its own ESLint config, so its `.mjs` files are linted again.

## Test coverage

- **File:** No direct test file (configuration files are excluded from coverage reporting).
- **Coverage:** N/A.
- **Status:** validated implicitly by `eslint .` passing.

## Call frequency

- Read by the ESLint engine on every `check:lint` / `fix:lint` invocation, run from `packages/pwa`.
- Read by the VS Code ESLint extension on every file open and edit.
- Never invoked at application runtime.

## Static analysis findings

### 1. Inconsistent rule application across file locations — documented in [#621](https://github.com/wainwmr/spem-player/issues/621)

The src override block (lines 19-44) applies custom rules only to `src/**/*.ts` and `*.ts`. Files in `packages/pwa/e2e/` match the global recommended configs but not this block. #621 resolved this as *documented, not collapsed*: the divergence (legacy-src relaxations vs clean new e2e) is recorded in an in-config comment rather than unified.

### 2. Unnecessary type-aware parsing — fixed in [#621](https://github.com/wainwmr/spem-player/issues/621)

`parserOptions.project` was removed in #621 (no type-aware rule consumed it), eliminating the TypeScript-program overhead; an in-config comment now records it is intentionally omitted.

### 3. Unstable ECMAScript target

`ecmaVersion: 'latest'` appears twice (line 21, src block; line 55, monitor/scripts block). It defers the ECMAScript version to the installed ESLint, making parser behaviour unstable across upgrades.

### 4. Dead monitor/scripts override block — fixed in [#616](https://github.com/wainwmr/spem-player/issues/616)

The override block at lines 52-62 (`files: ['../packages/monitor/*.mjs', '../scripts/*.mjs']`) sets node globals + `fetch` for those files, but the globs resolve to `packages/packages/monitor` and `packages/scripts` (neither exists; real locations are `../monitor` and repo-root `scripts`), and `eslint .` from `packages/pwa` cannot reach a sibling/parent package regardless. The block never applies.

## Defects

### 1. monitor package .mjs files are unlinted after the workspace restructure `internal` `fixed #616`

**Location:** `packages/pwa/eslint.config.js` lines 52-62; `packages/monitor/*.mjs`.

The override block targets `../packages/monitor/*.mjs` and `../scripts/*.mjs`, which resolve to nonexistent paths from `packages/pwa/` and are unreachable by `eslint .` run there. `packages/monitor` has no eslint config of its own, so its `.mjs` files are unlintable (ESLint errors "couldn't find an eslint.config file"). A quality gate that covered them before #599/#601 was silently lost. **Fixed in [#616](https://github.com/wainwmr/spem-player/issues/616):** the dead override block was removed and `packages/monitor` now has its own ESLint config (`packages/monitor/eslint.config.js`), invoked via `pnpm --filter @spem/monitor lint` and wired into `pnpm run check`. Supersedes Item #521.

## Tech Debt

### 1. Unify rule overrides across all TypeScript files `resolved #621`

**Location:** Lines 19, 31-43.

Either expand `files` to cover `packages/pwa/e2e/**/*.ts`, or add an explicit `e2e/` config object applying the same relaxations. If e2e files are intentionally stricter, document the rationale.

### 2. Remove or justify `parserOptions: { project: true }` `resolved #621`

**Location:** Lines 27-29.

If type-aware rules are not planned, remove `parserOptions.project` to eliminate the TypeScript program overhead. If they are desired, add them (for example `recommendedTypeChecked`) and verify the performance impact.

### 3. Pin `ecmaVersion` to a fixed version `open`

**Location:** Lines 21 and 55.

`ecmaVersion: 'latest'` defers the ECMAScript target to the installed ESLint, unstable across upgrades. Replace with `'2022'`/`'2023'`. (The monitor/scripts occurrence went away with that block in #616.)

### 4. `@typescript-eslint/no-unused-expressions` is disabled for test files `open` (tracked: [#625](https://github.com/wainwmr/spem-player/issues/625))

**Location:** Line 48.

```javascript
{
  files: ['src/**/*.test.ts'],
  rules: {
    '@typescript-eslint/no-unused-expressions': 'off',
    ...
  },
}
```

Turning this rule off for test files removes the barrier that would catch no-op `expect(...).not.toBeNull` expressions (without call parentheses). Ticket [#544](https://github.com/wainwmr/spem-player/issues/544) was closed as tech debt under the bug-tightening cleanup ([#483](https://github.com/wainwmr/spem-player/issues/483) / Epic [#481](https://github.com/wainwmr/spem-player/issues/481)); the finding is captured here. Prefer keeping the rule on in test files with a targeted exemption over disabling it wholesale. Split out as a Mark-facing proposal in Ticket [#625](https://github.com/wainwmr/spem-player/issues/625) (needs sign-off).

## Investigations

### A. Build scripts excluded from linting `resolved`

`ignores` includes `packages/scores/build/`, excluding `buildScores.mjs` from lint coverage. **Resolved 2026-06-13 (#509):** the `ignores` array was rewritten to honour `.gitignore` via `includeIgnoreFile`; the tracked `packages/scores/build/` is intentionally retained. Item [#131](https://github.com/wainwright1000/spem-tools/issues/131) is closed — the exclusion stands as the settled decision.

## False Positives

### A. W04 anti-pattern hit on `fileURLToPath` `resolved`

The Windows anti-pattern screen flags `fileURLToPath(new URL('../../.gitignore', import.meta.url))` (lines 8, 10) under W04 (`fileURLToPath`/`file://` without drive-letter handling). This is a false positive: `fileURLToPath` is precisely the drive-letter-safe conversion — using it (rather than `.pathname` or string-slicing the `file://` URL) is the correct Windows pattern. The screen is deliberately mechanical; review clears it.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#509](https://github.com/wainwmr/spem-player/issues/509) — (closed — completed) packages/pwa/eslint.config.js: honour .gitignore via includeIgnoreFile
- [#544](https://github.com/wainwmr/spem-player/issues/544) — (closed — not_planned) eslint: no-op expect guard disabled for test files. Closed as tech debt under #483 / Epic #481; captured in Tech Debt 4 above.
- Item [#131](https://github.com/wainwright1000/spem-tools/issues/131) — (closed — completed) Build scripts in build/ are excluded from ESLint
