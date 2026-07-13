- **Generated:** 2026-06-23 21:16 UTC
- **Updated:** 2026-07-13 09:31 UTC
- **Commit:** 3981fb2
- **Scope:** packages/pwa/vite.config.ts
- **Target file hash:** c5215d06f724475459ee691ef299272491dc5c63d99983df926316e48b3d1898
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 1 (user-facing: 1, internal: 0)
- Tech Debt: 10
- Investigations: 0
- False Positives: 4
- Known / Yeah-We-Know: 0
- Bugs filed: 1
- Tech debt filed: 0
- Audited: 2026-06-23

> 2026-06-23 reviewer-pass (file byte-identical to the 2026-06-17 audit): the two `silent-failure-hunter` + `type-design-analyzer` reviewers found one cross-file/cross-doc DEFECT the prior line-level audits missed — the `skipWaiting`/`prompt` contradiction now ticketed as [#710](https://github.com/wainwmr/spem-player/issues/710) — plus two new RR-TD (items 9-10). The 8 prior Tech-Debt items and 4 False Positives were re-confirmed unchanged.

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

### 1. `skipWaiting`/`clientsClaim` contradict the `registerType: "prompt"` update model — user-facing — [#710](https://github.com/wainwmr/spem-player/issues/710)

**Location:** Lines 165-166 (`clientsClaim: true`, `skipWaiting: true`), contradicting line 119 (`registerType: "prompt"`).

The workbox config bakes `self.skipWaiting()` + `clients.claim()` into the generated service worker, so a new SW activates immediately on install and claims open tabs — it does **not** wait. But the app is built on prompt-to-refresh: `pwa-update.ts` shows an "Update available" toast and activates only on the user's Refresh click via `updateSW(true)`; `pwa-update-toast.test.ts` asserts that contract; and `doc/BUILD.md:189` documents it verbatim ("new service workers wait in the background; the app surfaces a toast for the user to refresh"). `skipWaiting: true` deterministically defeats the wait, so updates apply without/before the user's consent — and, with `clientsClaim`, mid-session against a live tab. `skipWaiting`/`clientsClaim` belong to the **autoUpdate** recipe, not **prompt**; added with `registerType:"prompt"` in one commit (db117a33, a workbox-boilerplate copy-paste). Reachable on every deploy after first install. Fix: set both `false` (the prompt defaults; `updateSW(true)` performs the skip-waiting handshake). Caught by the 2026-06-23 silent-failure reviewer; the exact user-visible symptom warrants a two-deploy confirmation, but the config-vs-contract contradiction is established.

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

   BT-v2 (2026-06-17): re-confirmed RR-only. Build output is correct (catch sets `branch = ""`); only a cosmetic stderr line leaks. Not broken. Trivial. (Updated 2026-07-13, index.html hunt: added the masquerade consequence — detached HEAD legitimately yields an empty branch, so a local verification build of a feature branch renders with no branch banner, no dev overlay, and no version suffix, visually identical to production; the agent worktrees rest detached, exactly this state. Netlify deploys are unaffected (BRANCH env set). Fix shape: a build warning when branch resolution falls through to empty, or an env/symbolic-ref fallback. Still RR-only.)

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

9. `pkg` is `any`; the version string is unchecked end to end

   **Location:** Lines 14-16 (`const pkg = JSON.parse(...)`), consumed L30, L99, L114.

   `JSON.parse` returns `any`, so `pkg.version` is `any`, `versionWithBranch` infers `any`, and the `escapeHtml(versionWithBranch)` call (L99) has its `(str: string)` constraint silently satisfied. If `package.json`'s `version` were ever missing/renamed/mistyped, the failure is silent: a non-main branch yields `"undefined-<branch>"`; main sets `versionWithBranch = undefined`, flowing to `manifest.version = undefined` (JSON null) and the HTML. Not broken now (`version` is always present; repo tooling bumps it) — a latent footgun. New 2026-06-23 (type-design reviewer; `vite.config.ts` is in tsconfig `include`, `strict: true`). RR-only, Q7: 1-line `as { version: string }` propagates `string` to `versionWithBranch`, re-arms the L99 check, and turns a future regression into a compile error. Trivial + tooling-side ([#630](https://github.com/wainwmr/spem-player/issues/630)) → rides along. (The L113 `manifest` parse is the same pattern but locally scoped/self-set — not worth a typed shape.)

10. Audio `CacheFirst` + `statuses: [0, 200]` + 1-year expiry pins a bad-but-200 body

    **Location:** Lines 124-137 (audio `runtimeCaching`).

    If the server ever returns HTTP 200 with corrupt/truncated audio (a transient glitch that still yields 200), `CacheFirst` + 1-year `maxAgeSeconds` pins that body for up to a year with no revalidation — the user hears corrupt audio, no error surfaced. Not broken in normal use: audio is **same-origin** (`/audio/`, `HTMLAudioElement.src`, no `crossOrigin`), so the `status:0` opaque-cache path is unreachable for audio, and a same-origin 404/500 returns a non-`[0,200]` status and is not cached; the `[0,200]` on `google-fonts-static` is the documented workbox recipe (gstatic is legitimately cross-origin). New 2026-06-23 (silent-failure reviewer), theoretical-leaning, LOW. RR-only, Q7: a `StaleWhileRevalidate` or shorter audio `maxAge` would self-heal a bad-200, but it is a genuine edge — note, do not ticket.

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
