- **Generated:** 2026-06-14 08:06 UTC
- **Updated:** 2026-06-17 03:58 UTC
- **Commit:** c569fb3
- **Target file hash:** 8ee0c7809ff2525da833524a0cd8cc2ac62434ba6d20f475c15dc6e36f2718d5
- **Scope:** packages/pwa/eslint.config.js

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 2
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: 1
- Audited: 2026-06-17
- BT-v2 reclassified: 2026-06-17

## File-level summary

`packages/pwa/eslint.config.js` (73 lines, 2230 bytes) is the ESLint flat configuration for the Spem Player PWA. It composes the base configs (`@eslint/js` recommended, `typescript-eslint` recommended, `eslint-config-prettier`) with project-specific overrides for application source (`src/**/*.ts`, `*.ts`), unit tests (`src/**/*.test.ts`), and a block targeting monitor/scripts `.mjs` files. A final config object honours `.gitignore` via `includeIgnoreFile` (imported from the bundled `eslint/config`), so the manual `ignores` array lists only the non-gitignored paths (`tests-local/`, `probes/`, `.dependency-cruiser.cjs`). **Post-[#637](https://github.com/wainwmr/spem-player/issues/637):** the array now also includes `src/ohmjs/ly-grammar.ohm-bundle.*` — the lint-exclusion for the generated-but-tracked Ohm bundle, relocated here from a stale path-wrong `.gitignore` line (dead for git, load-bearing for ESLint via `includeIgnoreFile`).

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

None identified.

## Tech Debt

### 1. Pin `ecmaVersion` to a fixed version

**Location:** Line 21 (the `src/**/*.ts` block).

`ecmaVersion: 'latest'` defers the ECMAScript target to the installed ESLint, unstable across upgrades. Replace with `'2022'`/`'2023'`. (The monitor/scripts occurrence went away with that block in #616, so only the one remains.)

BT-v2 (2026-06-17): re-confirmed RR-only. Real but not broken — `'latest'` parses current source correctly; the concern is future parser drift across upgrades. Weak Q7 Maintainable, a one-line change that rides along rather than earning a standalone ticket. Not part of the #524 eslint bundle.

### 2. `@typescript-eslint/no-unused-expressions` is disabled for test files — **Resolved in [#625](https://github.com/wainwmr/spem-player/issues/625)** (merged)

**Location:** Line 53 (the `src/**/*.test.ts` block).

```javascript
{
  files: ['src/**/*.test.ts'],
  rules: {
    '@typescript-eslint/no-unused-expressions': 'off',
    ...
  },
}
```

Turning this rule off for test files removes the barrier that would catch no-op `expect(...).not.toBeNull` expressions (without call parentheses). Ticket [#544](https://github.com/wainwmr/spem-player/issues/544) was closed as tech debt under the bug-tightening cleanup ([#483](https://github.com/wainwmr/spem-player/issues/483) / Epic [#481](https://github.com/wainwmr/spem-player/issues/481)). Prefer keeping the rule on in test files with a targeted exemption over disabling it wholesale. Split out as a Mark-facing proposal in Ticket [#625](https://github.com/wainwmr/spem-player/issues/625) (needs sign-off).

BT-v2 (2026-06-17): finding 3 of the #524 eslint bundle. Already ticketed as the open, Mark-facing [#625](https://github.com/wainwmr/spem-player/issues/625); not re-filed (de-dup). Kept here as a ticketed tech-debt finding pending Mark's sign-off.

## Investigations

None identified.

## False Positives

### A. W04 anti-pattern hit on `fileURLToPath`

The Windows anti-pattern screen flags `fileURLToPath(new URL('../../.gitignore', import.meta.url))` (lines 8, 10) under W04 (`fileURLToPath`/`file://` without drive-letter handling). This is a false positive: `fileURLToPath` is precisely the drive-letter-safe conversion — using it (rather than `.pathname` or string-slicing the `file://` URL) is the correct Windows pattern. The screen is deliberately mechanical; review clears it.

BT-v2 (2026-06-17): confirmed standing False Positive — the flagged code is the correct Windows-safe pattern; not "resolved", just not real.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#509](https://github.com/wainwmr/spem-player/issues/509) — (closed — completed) packages/pwa/eslint.config.js: honour .gitignore via includeIgnoreFile
- [#544](https://github.com/wainwmr/spem-player/issues/544) — (closed — not_planned) eslint: no-op expect guard disabled for test files. Superseded by the open Mark-facing proposal [#625](https://github.com/wainwmr/spem-player/issues/625) (Tech Debt 2 above).
- Item [#131](https://github.com/wainwright1000/spem-tools/issues/131) — (closed — completed) Build scripts in build/ are excluded from ESLint

### BT-v2 reclassification (2026-06-17)

- Defect 1 — monitor package `.mjs` files unlinted after the workspace restructure — Resolved. [#616](https://github.com/wainwmr/spem-player/issues/616) (closed — completed) removed the dead override block and gave `packages/monitor` its own ESLint config; `packages/monitor/eslint.config.js` exists on `origin/main@c569fb3`, wired via `pnpm --filter @spem/monitor lint`. Superseded Item #521.
- Tech-debt finding 1 — unify rule overrides across all TypeScript files — Resolved (documented, not collapsed). [#621](https://github.com/wainwmr/spem-player/issues/621) (closed — completed): the in-config comment on the `src/**/*.ts` block now records the deliberate legacy-`src/`-only scoping ("Do not widen this glob… (#621)"), confirmed on `origin/main@c569fb3`.
- Tech-debt finding 2 — remove/justify `parserOptions.project` — Resolved. [#621](https://github.com/wainwmr/spem-player/issues/621): `parserOptions.project` is removed, with a comment recording the intentional omission, confirmed on `origin/main@c569fb3`.
- Investigation A — build scripts excluded from linting — Resolved. [#509](https://github.com/wainwmr/spem-player/issues/509) rewrote `ignores` to honour `.gitignore` via `includeIgnoreFile`; Item [#131](https://github.com/wainwright1000/spem-tools/issues/131) closed as the settled decision.
