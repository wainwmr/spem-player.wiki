- **Generated:** 2026-06-14 08:06 UTC
- **Updated:** 2026-06-14 08:06 UTC
- **Commit:** dba3164
- **Target file hash:** 8ee0c7809ff2525da833524a0cd8cc2ac62434ba6d20f475c15dc6e36f2718d5
- **Scope:** packages/pwa/eslint.config.js

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 5
- Investigations: 2
- False Positives: 1
- Dispositions: open 6, fixed 0, accepted 0, resolved 2
- Bugs filed: TBD
- Audited: 2026-06-14

## File-level summary

`packages/pwa/eslint.config.js` (73 lines, 2230 bytes) is the ESLint flat configuration for the Spem Player PWA. It composes the base configs (`@eslint/js` recommended, `typescript-eslint` recommended, `eslint-config-prettier`) with project-specific overrides for application source (`src/**/*.ts`, `*.ts`), unit tests (`src/**/*.test.ts`), and a block targeting monitor/scripts `.mjs` files. A final config object honours `.gitignore` via `includeIgnoreFile` (imported from the bundled `eslint/config`), so the manual `ignores` array lists only the non-gitignored paths (`tests-local/`, `probes/`, `.dependency-cruiser.cjs`).

The file moved to `packages/pwa/` in the workspace restructure (#599/#601) and is consumed by `eslint . --max-warnings 0` (via the package's `check:lint` script) run **from `packages/pwa`**, and by the VS Code ESLint extension. No root, CI, or workspace-wide lint invocation was found, so `eslint .` only ever traverses `packages/pwa`.

## Code character

Low complexity, high change frequency (14 commits over its life; recent activity from #509 and the #599/#601 workspace restructure). The restructure shifted every line and added a monitor/scripts override block whose globs no longer resolve (see Tech Debt 5). Dominant risks:

- **Pattern fragility:** the `files` arrays use narrow globs that do not cover all TypeScript files, creating an implicit two-tier lint regime.
- **Dead post-restructure config:** the monitor/scripts override block targets paths that do not exist relative to the new location and are out of `eslint .` scope.
- **Version drift:** `ecmaVersion: 'latest'` (twice) tracks the newest ECMAScript version automatically.

No markers (TODO, HACK, BUG). Comments acknowledge technical debt explicitly.

## Markers and attack vectors

- **Mapped:** None.
- **Unmapped:** None.
- **Pattern gap:** `files: ['src/**/*.ts', '*.ts']` (line 19) only matches root-level and `src/` `.ts` files. Files in `packages/pwa/e2e/` receive the default recommended rules without the project's relaxations.
- **Dead-glob attack vector:** the monitor/scripts block (lines 52-62) targets `../packages/monitor/*.mjs` and `../scripts/*.mjs`, which resolve to nonexistent paths from `packages/pwa/` and are unreachable by `eslint .` run there — so monitor's `.mjs` files are linted by nothing (see Investigation B / Item #521).

## Test coverage

- **File:** No direct test file (configuration files are excluded from coverage reporting).
- **Coverage:** N/A.
- **Status:** validated implicitly by `eslint .` passing.

## Call frequency

- Read by the ESLint engine on every `check:lint` / `fix:lint` invocation, run from `packages/pwa`.
- Read by the VS Code ESLint extension on every file open and edit.
- Never invoked at application runtime.

## Static analysis findings

### 1. Inconsistent rule application across file locations

The src override block (lines 19-44) applies custom rules only to `src/**/*.ts` and `*.ts`. Files in `packages/pwa/e2e/` match the global recommended configs but not this block, so `no-var`, `@typescript-eslint/no-explicit-any`, `no-this-alias`, and `no-unused-vars` apply inconsistently.

### 2. Unnecessary type-aware parsing

`parserOptions: { project: true }` (lines 27-29) enables type-aware parsing, but the config uses the type-unaware recommended set and enables no type-aware rules. The performance cost is incurred with no benefit.

### 3. Unstable ECMAScript target

`ecmaVersion: 'latest'` appears twice (line 21, src block; line 55, monitor/scripts block). It defers the ECMAScript version to the installed ESLint, making parser behaviour unstable across upgrades.

### 4. Dead monitor/scripts override block

The override block at lines 52-62 (`files: ['../packages/monitor/*.mjs', '../scripts/*.mjs']`) sets node globals + `fetch` for those files, but the globs resolve to `packages/packages/monitor` and `packages/scripts` (neither exists; real locations are `../monitor` and repo-root `scripts`), and `eslint .` from `packages/pwa` cannot reach a sibling/parent package regardless. The block never applies.

## Defects

None identified.

## Tech Debt

### 1. Unify rule overrides across all TypeScript files `open`

**Location:** Lines 19, 31-43.

Either expand `files` to cover `packages/pwa/e2e/**/*.ts`, or add an explicit `e2e/` config object applying the same relaxations. If e2e files are intentionally stricter, document the rationale.

### 2. Remove or justify `parserOptions: { project: true }` `open`

**Location:** Lines 27-29.

If type-aware rules are not planned, remove `parserOptions.project` to eliminate the TypeScript program overhead. If they are desired, add them (for example `recommendedTypeChecked`) and verify the performance impact.

### 3. Pin `ecmaVersion` to a fixed version `open`

**Location:** Lines 21 and 55.

`ecmaVersion: 'latest'` appears in both the src block (line 21) and the monitor/scripts block (line 55). Replace both with `'2022'`/`'2023'` to make lint behaviour predictable across ESLint updates.

### 4. `@typescript-eslint/no-unused-expressions` is disabled for test files `open`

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

Turning this rule off for test files removes the barrier that would catch no-op `expect(...).not.toBeNull` expressions (without call parentheses). Ticket [#544](https://github.com/wainwmr/spem-player/issues/544) was closed as tech debt under the bug-tightening cleanup ([#483](https://github.com/wainwmr/spem-player/issues/483) / Epic [#481](https://github.com/wainwmr/spem-player/issues/481)); the finding is captured here. Prefer keeping the rule on in test files with a targeted exemption over disabling it wholesale.

### 5. Remove the dead monitor/scripts override block `open`

**Location:** Lines 52-62.

The block can never apply (wrong globs after the #599/#601 restructure, and out of `eslint .`-from-`packages/pwa` scope). Remove it. If monitor/scripts `.mjs` should be linted, that belongs in their own package config, not here — tracked separately as Investigation B / Item #521.

## Investigations

### A. Build scripts excluded from linting `resolved`

`ignores` includes `packages/scores/build/`, excluding `buildScores.mjs` from lint coverage. **Resolved 2026-06-13 (#509):** the `ignores` array was rewritten to honour `.gitignore` via `includeIgnoreFile`; the tracked `packages/scores/build/` is intentionally retained. Item [#131](https://github.com/wainwright1000/spem-tools/issues/131) is closed — the exclusion stands as the settled decision.

### B. monitor package .mjs unlinted after the workspace restructure `open`

Item [#521](https://github.com/wainwright1000/spem-tools/issues/521) — monitor package .mjs unlinted after workspace restructure (#599/#601). After the restructure, `packages/monitor`'s four `.mjs` files have no lint config that reaches them (monitor has no config of its own; this file's override block targeting them is dead — see Tech Debt 5). Gather evidence (force-lint under a node env) and decide where monitor/scripts lint config should live.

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
