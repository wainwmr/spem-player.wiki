- **Generated:** 2026-06-23 20:50 UTC
- **Updated:** 2026-06-23 20:50 UTC
- **Commit:** 3981fb2
- **Target file hash:** 0f4c9ba5c77b20e8fdaea2cd95d2bd613989f84fe3469d6a1f4433b8a1c3a3c2
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)
- **Scope:** packages/pwa/eslint.config.js

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 3
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 0
- Audited: 2026-06-23

## File-level summary

`packages/pwa/eslint.config.js` (71 lines, 2829 bytes) is the ESLint flat configuration for the Spem Player PWA. It composes the base configs (`@eslint/js` recommended, `typescript-eslint` recommended, `eslint-config-prettier`) with project-specific overrides for application source (`src/**/*.ts`, `*.ts`) and a small unit-test override (`src/**/*.test.ts`). A final config object honours `.gitignore` via `includeIgnoreFile` (imported from the bundled `eslint/config`), so the manual `ignores` array lists only the non-gitignored paths (`tests-local/`, `probes/`, `.dependency-cruiser.cjs`, `src/ohmjs/ly-grammar.ohm-bundle.*`).

**Post-[#625](https://github.com/wainwmr/spem-player/issues/625) (merged via #666, 2026-06-18):** `@typescript-eslint/no-unused-expressions` is now **enabled** as `['error', { allowTernary: true }]` in the `src/**/*.ts` block (whose glob also covers `src/**/*.test.ts`), and the old blanket `'off'` override was removed from the test block (which now relaxes only `ban-ts-comment`). Test files therefore enforce the rule again, so a no-op `expect(...).not.toBeNull` (without call parens) is caught. This resolves the former Tech-Debt item 2.

The file moved to `packages/pwa/` in the workspace restructure (#599/#601) and is consumed by `eslint . --max-warnings 0` (via the package's `check:lint` script) run **from `packages/pwa`**, and by the VS Code ESLint extension. No root, CI, or workspace-wide lint invocation exists, so `eslint .` only ever traverses `packages/pwa`.

## Code character

Low complexity, high change frequency. The #599/#601 restructure shifted every line; #616 removed a dead monitor/scripts override block (monitor now has its own config), #621 removed the unused type-aware parsing, #637 relocated the Ohm-bundle lint-exclusion here from a stale `.gitignore` line, and #625/#666 re-enabled `no-unused-expressions` for test code. Remaining risks:

- **Restructure leftover (Tech Debt 2):** the `ignores` entries `tests-local/` and `probes/` are dead — they were live when eslint ran from the repo root, but post-#599/#601 eslint runs from `packages/pwa` and those dirs sit a level above it. Benign (a dead ignore never wrongly lints or skips), but the accompanying comment frames them as live.
- **Latent silent-skip (Tech Debt 3):** `includeIgnoreFile` is called without a `basePath`, so the imported repo-root `.gitignore` path-anchored patterns are re-anchored to `packages/pwa`. Dormant today; a future `packages/pwa/scripts/` or `packages/pwa/temp/` would be silently unlinted.
- **Version drift (Tech Debt 1):** `ecmaVersion: 'latest'` tracks the newest ECMAScript version automatically. **(REFUTED 2026-07-28, False Positive: inert for these TS-only globs; see Tech Debt 1 below.)**

No markers (TODO, HACK, BUG). Comments acknowledge technical debt explicitly (and one comment is now stale — see Tech Debt 2).

## Markers and attack vectors

- **Mapped:** None.
- **Unmapped:** None.
- **Pattern gap:** `files: ['src/**/*.ts', '*.ts']` (line 24) only matches root-level and `src/` `.ts` files. Files in `packages/pwa/e2e/` receive the default recommended rules without the project's relaxations — **intentional** (#621): newer code keeps the stricter baseline.
- **Ignore-reachability (verified this hunt):** of the four `ignores` entries, `.dependency-cruiser.cjs` and `src/ohmjs/ly-grammar.ohm-bundle.*` are live (suppress 3 real files; without them `--max-warnings 0` fails); `tests-local/` and `probes/` are dead (suppress 0 files — confirmed by running ESLint's programmatic API from `packages/pwa`).

## Test coverage

- **File:** No direct test file (configuration files are excluded from coverage reporting).
- **Coverage:** N/A.
- **Status:** validated implicitly by `eslint . --max-warnings 0` passing (re-run clean this hunt, exit 0).

## Call frequency

- Read by the ESLint engine on every `check:lint` / `fix:lint` invocation, run from `packages/pwa`.
- Read by the VS Code ESLint extension on every file open and edit.
- Never invoked at application runtime.

## Static analysis findings

### 1. Inconsistent rule application across file locations — documented in [#621](https://github.com/wainwmr/spem-player/issues/621)

The src override block applies custom rules only to `src/**/*.ts` and `*.ts`. Files in `packages/pwa/e2e/` match the global recommended configs but not this block. #621 resolved this as *documented, not collapsed*: the divergence (legacy-src relaxations vs clean new e2e) is recorded in an in-config comment rather than unified.

### 2. `no-unused-expressions` re-enabled for test files — [#625](https://github.com/wainwmr/spem-player/issues/625) (merged via #666)

`@typescript-eslint/no-unused-expressions` is now `['error', { allowTernary: true }]` on the `src/**/*.ts` block (line 48); since that glob covers `src/**/*.test.ts`, test files enforce it, and the test block's former blanket `'off'` was removed. No-op assertion guards in test files are caught again. (Former Tech-Debt item 2 — now Resolved.)

### 3. Unnecessary type-aware parsing — fixed in [#621](https://github.com/wainwmr/spem-player/issues/621)

`parserOptions.project` was removed in #621 (no type-aware rule consumed it), eliminating the per-file TypeScript-program overhead; an in-config comment now records it is intentionally omitted.

### 4. Unstable ECMAScript target

`ecmaVersion: 'latest'` (line 26) defers the ECMAScript version to the installed ESLint, making parser behaviour unstable across upgrades. (Tech Debt 1.) **REFUTED (2026-07-28): false for `.ts` files. The `typescript-eslint` parser ignores `ecmaVersion`; the parser version, pinned by `pnpm-lock.yaml`, is the real gate. See Tech Debt 1.**

### 5. Dead `ignores` entries (`tests-local/`, `probes/`)

`eslint .` runs from `packages/pwa`, so flat-config `ignores` are matched relative to that cwd. `tests-local/` and `probes/` resolve to `packages/pwa/tests-local`/`packages/pwa/probes`, which do not exist (those dirs live only at the repo root, are local-only via the enclosing `Spem` repo's `.git/info/exclude`, and do not exist in CI). Measured suppression delta = 0 files. A pre-#599/#601 leftover (eslint then ran from the repo root, where they were live). Same class as the #616 dead override block, but benign. (Tech Debt 2.)

### 6. Imported `.gitignore` patterns mis-anchored to `packages/pwa`

`includeIgnoreFile(gitignorePath)` is called with a path only (no `basePath`). In `@eslint/config-helpers@0.6.0` the returned config object then has no `basePath` key, so ESLint anchors the imported repo-root `.gitignore` patterns at its base path (the config dir, `packages/pwa`). Bare-name patterns are emitted as `**/…` and match anywhere (fine); path-anchored ones (`temp/*`, `scripts/`, `src/scss/*.css`, `playwright/.cache/`) bind to `packages/pwa`. Harmless today (those pwa paths don't exist; the intended root targets aren't traversed). (Tech Debt 3.)

## Defects

None identified. The package lints clean (`eslint . --max-warnings 0` → exit 0); no reachable silent failure (a missing root `.gitignore` throws ENOENT loudly at config load — verified by the silent-failure reviewer).

## Tech Debt

### 1. Pin `ecmaVersion` to a fixed version

**Location:** Line 26 (the `src/**/*.ts` block).

`ecmaVersion: 'latest'` defers the ECMAScript target to the installed ESLint, unstable across upgrades. Replace with `'2022'`/`'2023'`. Re-confirmed RR-only (BT-v2): real but not broken — `'latest'` parses current source correctly; the concern is future parser drift. Weak Q7 Maintainable, a one-line change that rides along rather than earning a standalone ticket. The code-simplifier reviewer this hunt rated `'latest'` "appropriate for a no-type-aware setup", reinforcing the weak-ticketability call. **Judged 2026-07-22 by the cold smell-weigher, SUPERSEDING the verdict recorded above:** matched maintainable, area weight build-tooling; Ticket: Tech Debt, filed as [#892](https://github.com/wainwmr/spem-player/issues/892).

**REFUTED and closed 2026-07-28 (Tech Debt 1 -> False Positive).** Work on #892 (KIMI, job #33) found the premise false. This block gates `files: ['src/**/*.ts', '*.ts']`, which the `typescript-eslint` parser handles, and that parser ignores `ecmaVersion` (an espree option), so the pin is inert on these files. The negative control proved it: setting `ecmaVersion: 2021` did NOT turn lint red on an ES2022 class private field, where a real pin must. The concern the finding names, a tool upgrade silently shifting what lints clean, is real but already handled: the gate is the `typescript-eslint` parser version, pinned by `pnpm-lock.yaml`. Nothing to fix. #892 closed not-planned; verified by SAURON via the config, the negative control, and a parser probe.

### 2. Dead `ignores` entries `tests-local/` and `probes/` (+ stale comment)

**Location:** Lines 65-66 (the entries) and 57-63 (the comment above them).

`eslint .` runs from `packages/pwa`; flat-config `ignores` are cwd-relative, and neither `packages/pwa/tests-local` nor `packages/pwa/probes` exists, so both entries match zero files (measured: 0-file suppression delta via ESLint's programmatic API). They are a #599/#601 restructure leftover (live when eslint ran from the repo root). The comment block (lines 57-63) still frames them as load-bearing local-only exclusions, which makes a reader keep them. Q6 Simplify (remove 2 dead lines) + Q7 comment-accuracy (trim the stale clause), but trivial and tooling-side ([#630](https://github.com/wainwmr/spem-player/issues/630): maintainability is weaker for ticketing in tooling code) → RR-only, rides along with adjacent work. Removal is a proven behavioural no-op (`eslint .` output byte-identical). One weak defensive counter: a future `probes/` junction under `packages/pwa` would then be linted, but the current convention keeps probes (`.cjs`) at the repo root.

### 3. Imported `.gitignore` patterns mis-anchored to `packages/pwa` (latent silent-skip)

**Location:** Line 14 (`includeIgnoreFile(gitignorePath)`).

The call passes no `basePath`, so the imported repo-root `.gitignore`'s path-anchored patterns (`temp/*`, `scripts/`, `src/scss/*.css`, `playwright/.cache/`) are re-anchored to `packages/pwa`. Harmless today (the mis-anchored pwa paths don't exist; the intended root paths aren't traversed; `src/scss/*.css` lands correctly only by coincidence). **Latent hazard:** if anyone later adds `packages/pwa/scripts/` or `packages/pwa/temp/` containing lintable code, the root `.gitignore` lines would silently exclude it from linting — a contributor-facing silent skip. Real but **not broken now** (the wrong result is reachable only after a future dir is added), so RR-TD under Q7 (a specific footgun removed). Borderline-ticketable; held RR-TD because it is latent, tooling-side (#630), and the fix is itself debatable. Fix if addressed: pass an explicit repo-root basePath, or accept that root-anchored patterns are meaningless for a pwa-scoped lint and rely on the explicit `ignores` block plus a one-line comment. Caught this hunt by the silent-failure-hunter tracing `@eslint/config-helpers@0.6.0`; it survived the 2026-06-14 and 2026-06-17 audits (the reviewer insurance catching a latent class the line-level screen missed).

## Investigations

None identified.

## False Positives

### A. W04 anti-pattern hit on `fileURLToPath`

The Windows anti-pattern screen flags `fileURLToPath(new URL('../../.gitignore', import.meta.url))` (lines 8, 10) under W04 (`fileURLToPath`/`file://` without drive-letter handling). This is a false positive: `fileURLToPath` is precisely the drive-letter-safe conversion — using it (rather than `.pathname` or string-slicing the `file://` URL) is the correct Windows pattern. The screen is deliberately mechanical; review clears it. Re-confirmed this hunt (W-grep still flags lines 8 + 10; standing FP).

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#509](https://github.com/wainwmr/spem-player/issues/509) — (closed — completed) packages/pwa/eslint.config.js: honour .gitignore via includeIgnoreFile
- [#544](https://github.com/wainwmr/spem-player/issues/544) — (closed — not_planned) eslint: no-op expect guard disabled for test files. Superseded by [#625](https://github.com/wainwmr/spem-player/issues/625).
- Item [#131](https://github.com/wainwright1000/spem-tools/issues/131) — (closed — completed) Build scripts in build/ are excluded from ESLint

### Resolved this hunt (2026-06-23)

- Tech-debt finding (former item 2) — `@typescript-eslint/no-unused-expressions` disabled for test files — Resolved. [#625](https://github.com/wainwmr/spem-player/issues/625) (merged via #666, commit 6f0c4b1, 2026-06-18): the rule is re-enabled as `['error', { allowTernary: true }]` on the `src/**/*.ts` block (covering `src/**/*.test.ts`), and the blanket `'off'` override was removed from the test block. Confirmed on `origin/main@3981fb2`.

### BT-v2 reclassification (2026-06-17)

- Defect 1 — monitor package `.mjs` files unlinted after the workspace restructure — Resolved. [#616](https://github.com/wainwmr/spem-player/issues/616) (closed — completed) removed the dead override block and gave `packages/monitor` its own ESLint config; `packages/monitor/eslint.config.js` exists on `origin/main`, wired via `pnpm --filter @spem/monitor lint`. Superseded Item #521.
- Tech-debt finding — unify rule overrides across all TypeScript files — Resolved (documented, not collapsed). [#621](https://github.com/wainwmr/spem-player/issues/621) (closed — completed): the in-config comment on the `src/**/*.ts` block records the deliberate legacy-`src/`-only scoping ("Do not widen this glob… (#621)").
- Tech-debt finding — remove/justify `parserOptions.project` — Resolved. [#621](https://github.com/wainwmr/spem-player/issues/621): `parserOptions.project` is removed, with a comment recording the intentional omission.
- Investigation A — build scripts excluded from linting — Resolved. [#509](https://github.com/wainwmr/spem-player/issues/509) rewrote `ignores` to honour `.gitignore` via `includeIgnoreFile`; Item [#131](https://github.com/wainwright1000/spem-tools/issues/131) closed as the settled decision.
