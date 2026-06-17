- **Generated:** 2026-05-24 13:50 UTC
- **Updated:** 2026-06-17 03:32 UTC
- **Commit:** c569fb3
- **Scope:** packages/pwa/vite.config.ts
- **Target file hash:** c5215d06f724475459ee691ef299272491dc5c63d99983df926316e48b3d1898

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 8
- Investigations: 0
- False Positives: 4
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-17
- BT-v2 reclassified: 2026-06-17

## 1. File-level summary

`packages/pwa/vite.config.ts` (170 lines) is the Vite build configuration for the PWA package. It exports a single `defineConfig` object with six concerns: module resolution (the `@lilypond` alias to the sibling `@spem/scores` workspace), asset inclusion (`.ohm`, `.ly` files), dev/preview server ports via `worktree-ports.ts`, Vitest test configuration, three custom Vite plugins (`commonjs` transform for the Ohm grammar bundle, `html-version` injector, `manifest-version` patcher), and the PWA/service-worker configuration via `vite-plugin-pwa`.

The file was moved into `packages/pwa/` during the workspace restructure ([#599](https://github.com/wainwmr/spem-player/issues/599)/[#600](https://github.com/wainwmr/spem-player/issues/600)) and gained the `@lilypond` alias in [#610](https://github.com/wainwmr/spem-player/issues/610) to replace a Windows-breaking tracked symlink. It reads `package.json` at module load time and detects the current git branch via `execSync`.

## 2. Code character

Low error proneness for a configuration file. The dominant risks are:

- **Filesystem assumptions:** `readFileSync` assumes `package.json` and `dist/site.webmanifest` exist.
- **Command execution:** `execSync` assumes `git` is available and the cwd is a git repository.
- **Regex fragility:** Multiple regex-based replacements assume strict formatting.
- **Hardcoded paths:** `manifest-version` assumes the output directory is always `dist/`.

No markers (TODO, HACK, BUG). No console output. No commented-out code.

## 3. Markers and attack vectors

- **Mapped:** None.
- **Unmapped:** None.
- **Placeholder:** None.
- **Defensive inconsistency:** `readFileSync` is called without checking file existence first, while `execSync` is wrapped in try/catch. Attack vector: delete or rename `package.json` and run `npm run build`.

## 4. Test coverage

- **File:** No direct test file exists for `packages/pwa/vite.config.ts`.
- **Coverage:** N/A (configuration files are excluded from coverage reporting).
- **Status:** The config is exercised implicitly on every `npm run dev`, `npm run build`, and `npm run test` invocation.
- **Gap:** Zero automated test coverage for the `html-version` plugin logic, branch detection, or error handling paths.

## 5. Call frequency

- `packages/pwa/vite.config.ts` is imported by the Vite CLI on every dev server start (`npm run dev`) and every production build (`npm run build`).
- The `commonjs` plugin is invoked during module resolution for `packages/pwa/src/ohmjs/ly-grammar.ohm-bundle.js` only.
- The `transformIndexHtml` plugin runs on every HTML request in dev mode and once during the production build.
- The `defineConfig` object is also imported by Vitest on every test run.

## 6. Static analysis findings

1. The `commonjs` plugin filter regex (`/[/]src[/]ohmjs[/]ly-grammar.ohm-bundle.js/`) uses forward-slash path separators only. Probe (2026-06-14): fails on Windows backslash paths, bare relative paths, and throws on `null`/`undefined` inputs.
2. The `html-version` plugin uses three independent regex replacements. Probe (2026-06-14): single-quoted or spaced `data-branch` attributes are not replaced.
3. `new Date().getFullYear()` uses the system local timezone. A build near the year boundary in a negative-offset timezone could produce the wrong copyright year.

## 7. Defects

None identified.

## 8. Tech Debt

1. `readFileSync` assumes package.json exists

   **Location:** Lines 14-16.

   If `package.json` is missing or unreadable, the build crashes with an unhelpful error. Add a try/catch or existence check with a descriptive error message.

   BT-v2 (2026-06-17): re-confirmed RR-only. Not broken in normal use — `package.json` is always present in a complete checkout; a missing one is a corrupted-build state (Q2-excluded). Trivial guard, rides along.

2. Stale comment references non-existent npm script

   **Location:** Line 88.

   ```typescript
   // (npm run ohm)
   ```

   The script `npm run ohm` does not exist. The correct command is `npm run build:ohm`. A developer following this comment gets a "missing script" error.

   BT-v2 (2026-06-17): re-confirmed RR-only. Misleading comment = Q7 Maintainable, but a one-line fix rides along rather than earning a standalone ticket.

3. html-version regex is fragile against HTML formatting variations

   **Location:** Lines 99-106.

   The regex `/data-branch="%BRANCH%"/g` requires double quotes and no whitespace around `=`. Single quotes or `data-branch = "%BRANCH%"` would fail to match. Consider parsing the HTML with a lightweight parser or using a more permissive regex.

   BT-v2 (2026-06-17): re-confirmed RR-only. Not broken — the matched HTML (`index.html`) is team-controlled source written to the exact placeholder; the fragility is a latent coupling, not a reachable failure.

4. `new Date().getFullYear()` uses local time

   **Location:** Line 100.

   ```typescript
   .replace(/%YEAR%/g, new Date().getFullYear().toString())
   ```

   Use `new Date().getUTCFullYear()` to avoid year-boundary timezone issues.

   BT-v2 (2026-06-17): re-confirmed RR-only. Production builds run on UTC CI runners, so the shipped copyright year is never wrong; the local-time path affects only unshipped local builds. Trivial robustness nicety.

5. No automated tests for packages/pwa/vite.config.ts

   **Location:** Entire file.

   The config file has zero unit tests. Consider adding tests for the `html-version` transform, branch detection logic, and error handling paths.

   BT-v2 (2026-06-17): re-confirmed RR-only. Absence of tests is not a wrong result; config files are not unit-tested by convention. Weak Q7, not worth a standalone ticket.

6. `execSync` stderr leaks into build log on git failure

   **Location:** Lines 20-27.

   `execSync` inherits the parent process's stderr by default. When git fails, the error message is printed to the build log even though the catch block handles the failure gracefully. Add `stdio: "pipe"` to suppress the leak.

   BT-v2 (2026-06-17): re-confirmed RR-only. Build output is correct (catch sets `branch = ""`); only a cosmetic stderr line leaks. Not broken. Trivial.

7. `manifest-version` plugin lacks error handling for missing manifest

   **Location:** Lines 111-116.

   `readFileSync` throws if `dist/site.webmanifest` is missing or unreadable. Add a try/catch with a descriptive warning so the failure mode is explicit rather than a stack trace.

   BT-v2 (2026-06-17): re-confirmed RR-only. `dist/site.webmanifest` is present in every normal build (passing builds prove it); a missing one is a misconfigured-build state. Not broken.

8. `manifest-version` plugin hardcodes the output directory

   **Location:** Line 112.

   ```typescript
   const manifestPath = resolve(__dirname, "dist", "site.webmanifest");
   ```

   The plugin assumes the output directory is always `dist/`. Use the `dir` argument supplied to the `writeBundle` hook so the plugin tracks the actual build output directory.

   BT-v2 (2026-06-17): re-confirmed RR-only. `dist` is the actual (default, unchanged) outDir, so the hardcode matches reality. Not broken. Trivial robustness.

## 9. Investigations

None identified.

## 10. False Positives

1. Branch name HTML injection — XSS exploitability

   A branch name containing `"` or `>` could break the generated HTML attribute syntax. Both `data-branch` attribute injection and `%VERSION%` text injection now use `escapeHtml` (source lines 99, 104). Probe (2026-06-14) confirmed malicious input is escaped.

   BT-v2 (2026-06-17): confirmed False Positive — guard-defended by `escapeHtml` on current main.

2. Coverage exclusions hide only test-only code

   **Location:** Lines 74-82.

   The coverage exclude list includes `**/test/**`, which excludes the entire `packages/pwa/src/test/` directory.

   BT-v2 (2026-06-17): Tech Debt → False Positive. Guard-trace: no application code imports from `packages/pwa/src/test/` (grep, 2026-06-17) — the directory holds only test files and test-only helpers (`helpers.ts`, `fixtureScore.ts`, `setup.ts`), which coverage *should* exclude. Nothing real is hidden.

3. commonjs filter regex relies on Vite path normalisation

   **Location:** Lines 91-93.

   ```typescript
   return id.match(/[/]src[/]ohmjs[/]ly-grammar.ohm-bundle.js/) !== null;
   ```

   BT-v2 (2026-06-17): Tech Debt → False Positive. Guard-trace: Vite/Rollup normalise module ids to POSIX forward slashes and always pass a string, so the "fails on Windows backslash" / "throws on null" failure modes are inputs the application never generates (the 2026-06-14 probe tested the regex in isolation). The Windows build passes.

4. `@lilypond` alias path contains a space

   **Location:** Line 41.

   ```typescript
   "@lilypond": resolve(__dirname, "../scores/src/Hugh Keyte"),
   ```

   BT-v2 (2026-06-17): Tech Debt → False Positive. The value is a JS string literal; `resolve()` and Node fs handle embedded spaces, and Vite URL-encodes served paths internally. The finding itself admits it "resolves correctly in practice"; the "unquoted / not URL-encoded" risk is hypothetical, with no reachable failure.

## 11. Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## 12. Resolved

### Previously tracked

- Item [#45](https://github.com/wainwright1000/spem-tools/issues/45) — (closed — completed) Does the build work correctly outside a git repository?
- Item [#48](https://github.com/wainwright1000/spem-tools/issues/48) — (closed — completed) What is the impact of the commonjs plugin on build performance?
- Item [#148](https://github.com/wainwright1000/spem-tools/issues/148) — (closed — completed) Branch name HTML injection via html-version plugin
- Tech-debt item 10 (previous report) — `maxWorkers: 4` and `testTimeout: 10000` restored in `ecbfa12`; no longer open.

### BT-v2 reclassification (2026-06-17)

- Architecture-Tooling.md does not document the `@lilypond` alias — Resolved. `tests-local/architecture-tooling.md` § Vite Configuration now documents the alias, its `packages/scores/src/Hugh Keyte` target, and the #610 symlink-replacement rationale (line 56 on `origin/main@c569fb3`).
- Architecture-Tooling.md does not document the `worktree-ports.ts` setup — Resolved. The same page now documents the port import, the `SPEM_PORT_OFFSET` → `.worktree-offset` resolution order, and the `playwright.config.ts` `PREVIEW_PORT` relationship (line 78).
