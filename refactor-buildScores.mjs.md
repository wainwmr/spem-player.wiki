- **Generated:** 2026-07-04 18:38 UTC
- **Updated:** 2026-07-13 (post-merge [#760](https://github.com/wainwmr/spem-player/issues/760), merge commit d2fd7d3; Item [#1215](https://github.com/wainwright1000/spem-tools/issues/1215): Section 7 items 3-6 and hunt TD-4/TD-7 flipped to Resolved, new RR-TD item 7 (Vera 760-19), target hash re-baselined)
- **Commit:** d2fd7d3
- **Scope:** packages/scores/build/buildScores.mjs
- **Target file hash:** e9e6dc3054a51dc76a3b17aaa322c6c838d72383b91705aa9492897a0e820483
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 1 (user-facing: 0, internal: 1)
- Tech Debt: 18
- Investigations: 1
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: 3
- Tech debt filed: 1
- Audited: 2026-07-04
- BT-v2 reclassified: 2026-06-17
- spem-performance repass: 2026-07-04 (TELE) -- reviewers-only backfill (#1060). Content unchanged since 2026-06-15 (the stored-hash mismatch was a worktree eol-renormalisation artifact, Item [#1194](https://github.com/wainwright1000/spem-tools/issues/1194); hash re-baselined this update). 2 Ticketable-TD bundled into Ticket [#760](https://github.com/wainwmr/spem-player/issues/760) (items 5-6 below); 1 RR-TD note to refactor-lilypond.md (parseVariables memo); the OUP-edition postprocess flag independently re-derived, already refactor-lilypond.md TD item 1. Cleared below the bar: per-file process startup, findPartIndex scan, double nonTransformAttrs, sort/statSync. W04 re-confirmed FP; W10 correctly suppressed (fixed guard form).
- Post-merge [#760](https://github.com/wainwmr/spem-player/issues/760) (2026-07-13, merge d2fd7d3): split rebuild invalidation landed with kept-raw `.raw/` fast path (gitignored, not committed) and a bounded parallel render pool (`min(availableParallelism(), 4)`, floor 1, `SCORES_CONCURRENCY` override). CI (`scores-ci.yml`) still skips unchanged scores via the committed final SVG; only a `postprocessSvg.mjs` change re-renders all on CI. Pool output is byte-identical to the serial build (per the #803 PR's verification with real LilyPond 2.26.0). Section 7 items 3-6 and the 2026-06-22 hunt's TD-4/TD-7 are Resolved; one new RR-TD (item 7, Vera 760-19).
- bh fast-path re-confirm: 2026-06-24 (TELE) -- byte-identical to 06-22 (target hash unchanged); 2 reviewers (silent-failure + code-simplifier, .mjs fit) re-run, both productive, 0 false all-clears; +1 NEW RR-TD (Section 7 item 4, the strict-`>` mtime gate / W05 stale-SVG, missed by 06-22); 0 defects; W04 re-confirmed FP

## 2026-06-22 hunt (TELE, Item #367 defect-path dogfood)

Re-hunt on the (line-ending-only) unchanged file. **0 defects** (defect path not
exercised — all historic defects fixed/accepted; see Resolved). The 5/2/0 toolkit
reviewers (HIGH risk, coverage 15%) surfaced **8 new tech-debt findings** the
2026-06-17 sweep missed, all real-but-not-broken (RR-TD; F4/F10/F11 borderline,
surfaced to the coherent-unit gate, default RR-only per #630 build/tooling weighting):

- **TD-4** `POSTPROCESS_SVG_MTIME` IIFE (lines 14-20) swallows a `statSync` error and
  returns `0`, inverting the rebuild fail-safe: a present-but-unreadable
  `postprocessSvg.mjs` then silently ships stale SVGs (`needsRebuild` never fires on
  a post-processor change). Not normal-use-reachable (line-9 import would fail a
  missing file first), so not a defect; fix: return `Infinity` (force rebuild) + warn.
  *(Resolved 2026-07-13 by [#760](https://github.com/wainwmr/spem-player/issues/760), merge d2fd7d3: the IIFE (now `buildScores.mjs:93-105`) returns `Infinity` (fail-safe, not open) plus a warning.)*
- **TD-5** dead `|| defaults.{version,outDir,srcDir}` fallbacks (lines 280-282) —
  `options` is seeded from defaults and validated; 3 unreachable OR branches. Q6.
- **TD-6** `parseArgs` (41-61) accepts unknown `--keys` silently (`--notaton` -> ignored,
  builds against defaults); reject unknown keys. Q7.
- **TD-7** stale comment (lines 248-249): "`src/scores/` is gitignored post-#318" —
  reversed by #461 (`a01e56b`); SVGs are tracked now. Q7 comment accuracy.
  *(Resolved 2026-07-13 by [#760](https://github.com/wainwmr/spem-player/issues/760): removed when `buildScore`'s comment was rewritten; no `#318` reference remains in the file.)*
- **TD-8** `buildScores.d.mts` declares only `parseArgs`/`buildPattern` but the `.mjs`
  exports five names; tests get `any` on the rest. Q7.
- **TD-9** `["early","modern"]`/version value-sets duplicated 3x (lines 69, 85, 284-286);
  hoist single consts. Q6.
- **TD-10** (design) `options` is an untyped open bag; `validateOptions` narrows in place
  and returns void, so the validated invariant lives in comments, not types. Split
  RawOptions/ValidatedOptions. Q7.
- **TD-11** `compareVersions`/`parseLilypondVersion` (the version-floor logic) are
  unexported, so untestable in isolation; `lilypondCommand`/`validateOptions` have no
  fast unit test. Export the two + add unit tests. Q7.

**False Positive:** Windows anti-pattern grep W04 fired on `fileURLToPath(import.meta.url)`
(lines 8/11/320) — the canonical drive-safe API; the W04 signature over-fires on correct usage.

## 1. File-level summary

`packages/scores/build/buildScores.mjs` is the LilyPond-to-SVG build script. It loops over `.ly` source files, invokes `lilypond --svg`, and post-processes each output via `packages/scores/build/postprocessSvg.mjs`. It supports selective builds by `--notation`, `--version`, and `--choir`. Rebuild decisions are mtime-based: an SVG is rebuilt when the max mtime of its `.ly` dependencies or the postprocessor script exceeds the SVG's mtime. LilyPond is invoked via `execFileSync` (no shell); the binary defaults to `lilypond` and can be overridden with the `LILYPOND_CMD` env var (a JSON array, `[binary, ...prefixArgs]`).

Consumption paths:

- `npm run build:scores` (local development)
- `.github/workflows/lilypond.yml` (CI)
- Vitest integration tests (`packages/scores/test/buildScores.integration.test.ts`)

## 2. Code character

Small, procedural Node.js script (327 lines). Nine helper functions (`parseArgs`, `validateOptions`, `parseLilypondVersion`, `compareVersions`, `lilypondCommand`, `checkLilypond`, `maxLyMtimeFor`, `needsRebuild`, `buildPattern`) plus two effectful ones (`buildScore`, `main`). (`lilypondCommand` and the value whitelist were added by #624; line count updated at the 2026-06-17 BT-v2 sweep.) The style is defensive: early exits on missing LilyPond, stale version, or invalid flags. Comments explain the mtime over-approximation strategy. CRLF line endings.

## 3. Markers and attack vectors

- `#318` comment at line 184 (mkdir before lilypond — already resolved).
- Shell invocation hardened in [#624](https://github.com/wainwmr/spem-player/issues/624): the build now uses `execFileSync` (no shell, array-form arguments) plus a `--version`/`--notation` value whitelist, replacing the old `execSync` string interpolation of `outDir` and `ly`.
- No SIGINT/SIGTERM handler; an interrupted lilypond run may leave a partial SVG.

## 4. Test coverage

Unit tests (`packages/scores/test/buildScores.test.ts`): 15.47% statements, 10.76% branches, 15% functions, 12.08% lines. Covers only `parseArgs` and `buildPattern`.

Integration tests (`packages/scores/test/buildScores.integration.test.ts`): full build cycle, mtime caching, notation isolation, directory creation, version checking, error handling, and postprocessor mtime invalidation. The Windows-only failure (and a flaky timeout) were **fixed in [#539](https://github.com/wainwmr/spem-player/issues/539)** (merged 7fe3191 / PR #550); the suite is now green on both platforms — see finding 4. Core logic (`maxLyMtimeFor`, `needsRebuild`, `checkLilypond`, `compareVersions`) is exercised only through integration tests, not unit tests.

Untested branches (unit perspective):

- `validateOptions` with each flag type — Must
- `checkLilypond` with missing, old, and pre-release versions — Must
- `compareVersions` with unequal-length version strings — Should
- `maxLyMtimeFor` with empty glob results — Should
- `needsRebuild` with missing SVG and postprocessor-mtime trigger — Should

## 5. Call frequency

Invoked manually during development and automatically in CI when `packages/scores/src/` or `packages/scores/build/` changes. Not a hot path at runtime.

## 6. Static analysis findings

1. **compareVersions NaN on pre-release** (line 80-90). `Number("0-rc1")` yields `NaN`; `NaN < num` and `NaN > num` are both false, so the function returns `0` (equal) instead of `-1` (less than). A pre-release LilyPond version incorrectly passes the minimum-version check. Already tracked: [#519](https://github.com/wainwmr/spem-player/issues/519). (BT-v2 2026-06-17: still real on `main`; [#519](https://github.com/wainwmr/spem-player/issues/519) closed not_planned — declined. A pre-release LilyPond is not a normal-use input, so this is a known, accepted edge; see Resolved.)

2. **Command string interpolation in execSync — fixed in [#624](https://github.com/wainwmr/spem-player/issues/624)** (was line 186). `execSync(\`lilypond --svg -o "${outDir}/" "${ly}"\`)` uses a template string. While `ly` comes from `globSync` (safe), `outDir` contains `version` and `notation` which are user-controlled CLI flags. `validateOptions` only checks they are not bare booleans; it does not whitelist values or escape shell metacharacters.

3. **Unused parameter in checkLilypond** (line 92). The `version` parameter is passed but never referenced inside the function. The caller passes the score edition name (`"Hugh Keyte"` or `"OUP"`) where a LilyPond version string was probably intended. Currently harmless because the parameter is ignored. (BT-v2 2026-06-17: still real; bucketed → Tech Debt 2, RR-only.)

4. **Failing integration test on Windows** (line 616-680 of `buildScores.integration.test.ts`). The test creates a failing fake lilypond as a Unix shell script only; on Windows the PATH lookup falls through to the original `lilypond.bat`, which succeeds, causing the assertion `expect(result2.status).not.toBe(0)` to fail. **Fixed in [#539](https://github.com/wainwmr/spem-player/issues/539)** (merged 7fe3191 / PR #550): the failure fake is single-sourced through `_fake_lilypond.js` for both platforms, the `chmod` rethrow is platform-guarded at both sites, stderr provenance is pinned, and all spawn-heavy tests (including OUP) run at a 60s timeout. Cross-references from the verification: [#548](https://github.com/wainwmr/spem-player/issues/548) (`test:lilypond` glob broken on Windows — fixed in #548, PR #597: `test:lilypond` now uses a vitest substring filter, not a shell glob) and [#549](https://github.com/wainwmr/spem-player/issues/549) (`checkLilypond` discards error evidence — fixed, see finding 6).

5. **Entry-point guard can throw ENOENT at module scope** (line 249-250). `realpathSync(process.argv[1])` runs unguarded at module evaluation; any context that imports this module while `argv[1]` is truthy but not an existing path (preload via `--import`, embedders, wrappers rewriting argv) crashes the importer with an unhandled ENOENT. Same exposure was fixed in `postprocessSvg.mjs` by #555's exported `isMainModule()` (ENOENT caught as not-main, other errors rethrown); reuse it here rather than duplicating the pattern. (BT-v2 2026-06-17: still real (line 321); bucketed → Tech Debt 3, RR-only; borderline ticketable, surfaced to the coherent-unit gate.)

6. **checkLilypond now surfaces error evidence** (probe/version path). **Fixed in [#549](https://github.com/wainwmr/spem-player/issues/549)** (merged f5cdca7): on probe failure `checkLilypond` now reports `error.message` plus a status/signal line, and echoes raw stdout when the version banner cannot be parsed — previously all failure evidence was discarded.

## Defects

1. **internal** [#786](https://github.com/wainwmr/spem-player/issues/786) — **The build-failure `catch`'s unguarded `rmSync` destroys the diagnostic.** `buildScores.mjs:256-260`: `catch (error) { rmSync(svg, {force:true}); console.error(`
Error building ${choirName}:
${error.message}`); process.exit(1); }`. The sibling postprocess `catch` twelve lines below (`:265-273`) wraps the identical `rmSync` in `try { ... } catch { /* ignore cleanup failure */ }`. The author knew cleanup can throw, guarded one of the two, and left the other bare. `{force: true}` swallows `ENOENT` but not `EPERM`/`EBUSY`, so when the SVG is locked (open in a viewer on Windows, a read-only mount, a permissions problem) the cleanup throws, the exception escapes `buildScore` entirely, and **neither the `console.error` nor the `process.exit(1)` on the following two lines runs**. The developer loses LilyPond's actual error message and gets an unhandled `EPERM` stack trace. Real, broken, reachable in ordinary developer use, contributor-facing → Tooling bug. `spem-silent-failure-hunter` executed the failure with `rmSync` throwing `EPERM`: `console.error` fired zero times and `process.exit(1)` never ran. No suite can see it: the `catch` is unreachable under the security suite's mocks (v8 confirms `:256-259` uncovered), and the integration suite's `#394` test exercises only the successful-cleanup path. Fix: move the `console.error` above the `rmSync`, or guard `:257` exactly as `:266-270` already is. Surfaced by the `buildScores.security.test.ts` hunt, 2026-07-08.

The former command-injection defect (`execSync` string interpolation of user-controlled `version`/`notation`) was fixed in [#624](https://github.com/wainwmr/spem-player/issues/624) — `execFileSync` (no shell, array-form) plus a `--version`/`--notation` value whitelist, both confirmed live (lines 85-94, 148, 255). Recorded in Resolved. **BT-v2 2026-06-17:** verified fixed against `main`.

## 7. Tech Debt

The 2026-06-17 BT-v2 sweep re-judged every finding against the corrected bar and
bucketed two static-analysis findings (3 and 5) that had not been placed. This is
a build script (`packages/scores/build/`), not user-facing, so a *broken* finding
would be a Tooling bug; none of the three is broken in normal use. All are
real-but-not-broken Tech Debt, each a trivial change that rides along RR-only
under the worth-the-cost rule (#484) — none earns a standalone ticket.

1. **`error.stdout` not printed in the catch path** (`checkLilypond`, lines 152-160; Vera gate finding 549-08). Node appends only stderr to `error.message`, so a wrapper that emits its diagnostic on stdout produces no evidence beyond the status line. Cheap fix: print `error.stdout` when non-empty. Testing it honestly needs a dual-platform (`.bat` + `.sh`) stdout-emitting fail-fake. **BT-v2:** RR-only — real, not broken (the catch still prints `error.message` + status/signal, so the build fails with a breadcrumb; only the stdout channel is lost, and only for wrappers that use it); #549's stdout echo covers the version-parse path, not this catch path. Q7 maintainability, no ticket.

2. **Unused `version` parameter in `checkLilypond` (line 140)** (was static finding 3, unbucketed). `checkLilypond(version)` takes the edition name (`"Hugh Keyte"`/`"OUP"`) but never references it; the caller passes it at line 283. Dead parameter — drop it and the argument. **BT-v2:** RR-only — real, not broken (harmless); Q6 simplify (remove dead code), one-line, no ticket. **Judged 2026-07-22 by the cold smell-weigher, SUPERSEDING the verdict recorded above:** matched simplify, area weight build-tooling; Ticket: Tech Debt, filed as [#890](https://github.com/wainwmr/spem-player/issues/890).

3. **Entry-point guard runs `realpathSync(argv[1])` unguarded at module scope (line 321)** (was static finding 5, unbucketed). `process.argv[1] && realpathSync(process.argv[1]) === realpathSync(__filename)` throws ENOENT if `argv[1]` is truthy but names a non-existent path (preload via `--import`, embedders, argv-rewriting wrappers), crashing the importer. The sibling `postprocessSvg.mjs` fixed the same exposure in [#555](https://github.com/wainwmr/spem-player/issues/555) by extracting an exported `isMainModule(argv1, importMetaUrl)` (ENOENT caught as not-main, other errors rethrown); reuse it here rather than duplicating the pattern. **BT-v2:** RR-only — real, not broken in normal use (`node buildScores.mjs` and vitest imports both have an existing `argv[1]`, so the throw is unreachable on every real invocation); Q7 maintainability + Q6 simplify (reuse the existing helper, remove the duplicated fragile guard). **Borderline ticketable** — coherent unit with #555's `isMainModule` — surfaced to the coherent-unit gate; my verdict is RR-only ride-along (unreachable harm, ~3-line fix), not a standalone ticket. *(Resolved 2026-07-13 by [#760](https://github.com/wainwmr/spem-player/issues/760), merge d2fd7d3: the guard now reuses `isMainModule` (`buildScores.mjs:508`, imported at `:18`).)*

4. **`needsRebuild` strict-`>` mtime gate can silently skip a rebuild on equal mtimes (line 220; dependency at line 201)** (silent-failure-hunter, 2026-06-24). `needsRebuild` returns `maxLyMtime > svgMtime || POSTPROCESS_SVG_MTIME > svgMtime`; on an *equal* mtime it returns false, so `buildScore` logs "SVG is up to date" and skips -- a genuinely changed source then ships a stale SVG with a green exit. Reachable only when a `.ly`'s mtime equals the SVG's: on coarse filesystems (FAT/exFAT, 2s granularity -- USB checkouts, some CI/container mounts) or a `.ly` edited inside the LilyPond-render -> postprocess-in-place-rewrite window. **BT-v2:** RR-only -- real, not broken on a normal-use filesystem (NTFS/ext4/APFS are fine-grained, so edit-then-build always has the `.ly` newer than the prior SVG); the project's own **W05** anti-pattern (strict mtime as a cache gate) names exactly this class, and `buildScores.integration.test.ts` uses explicit `+2000ms` offsets to dodge it. Q7 maintainability (build-tooling-weighted per #630). Fix: change `>` to `>=` (force rebuild on tie, matching the file's over-approximation philosophy and TD-4's force-rebuild-on-doubt direction), or document the strict-`>` as a deliberate W05 acceptance. **Borderline ticketable** -- a one-char fix that closes a W05 stale-SVG gap -- but latent (coarse-FS only), so RR-only ride-along by default. **Fold-in route (2026-07-04):** Ticket [#760](https://github.com/wainwmr/spem-player/issues/760) restructures `needsRebuild`; its spec names this `>=` fix as a ride-along. *(Resolved 2026-07-13 by #760, merge d2fd7d3: both gates now use `>=` (`buildScores.mjs:321` and `:341`), so an equal mtime forces the work.)*

5. **Postprocess-only change forces a full LilyPond re-render.** Ticket [#760](https://github.com/wainwmr/spem-player/issues/760). `postprocessSvg` overwrites the raw render in place (`postprocessSvg.mjs:261`), so a changed postprocessor can only re-apply by re-rendering: any `postprocessSvg.mjs` edit invalidates all 16 SVGs via `POSTPROCESS_SVG_MTIME` (`buildScores.mjs:220`) and re-runs lilypond 16 times (tens of minutes serial) where re-postprocessing kept raw SVGs takes seconds. The edge is correct; the granularity is the waste. Fix: render to a kept gitignored raw location, split `needsRebuild` into render-stale vs postprocess-stale. Performance -- Q5. Ticketable-TD. spem-performance repass, 2026-07-04. *(Resolved 2026-07-13 by #760, merge d2fd7d3: exactly that split landed -- raw renders are kept under `<outDir>/.raw/` (`buildScores.mjs:372-373`) and reused via `rawNeedsRender` (`:386`, `:429-436`), so a postprocessor-only change re-postprocesses the kept raw without re-rendering.)*

6. **Independent renders serialised on a multi-core runner.** Ticket [#760](https://github.com/wainwmr/spem-player/issues/760). Blocking `execFileSync` per score in serial loops (`buildScores.mjs:255`, `:288`/`:309`) idles 3 of 4 vCPUs on the routine full-rebuild path (a `spem.ly` edit invalidates both notations, 16 renders); a ~3-way pool cuts wall time roughly 2.5-3x. Fix: promisified execFile pool, buffered per-file output, fail-fast abort. Performance -- Q5. Ticketable-TD. spem-performance repass, 2026-07-04. *(Resolved 2026-07-13 by #760, merge d2fd7d3: a bounded parallel pool landed -- bound `min(availableParallelism(), 4)` with floor 1 (`buildScores.mjs:40`), overridable via the `SCORES_CONCURRENCY` env var (`:28-38`), pool implementation `runPool` (`:68-88`), wired at `:491-495`.)*

7. **`rawNeedsRender` trusts the raw's mtime, so a hard-killed render can ship a partial SVG** (RR-TD, Maintainable; Vera 760-19 pass 2, surfaced by #760 and not fixed there). LilyPond writes directly into `.raw/` (`buildScores.mjs:403`) with no temp+rename, and the reuse gate (`rawNeedsRender`, `:317-322`) trusts only the raw file's mtime, so a SIGKILL or power-loss mid-render can leave a truncated `.raw/*.svg` with a current mtime. A later run where `finalNeedsRebuild` is true but `rawNeedsRender` is false then `copyFileSync`s the partial raw to final (`:435`) with no integrity check, and xmldom's lenient `DOMParser` does not throw on truncation, so the partial content ships. Pre-existing mtime-trust class (the old code trusted the final's mtime the same way); rare hard-kill trigger, and mitigated: if the committed final is still current, `finalNeedsRebuild` short-circuits the whole score (`:379`), so a corrupt raw propagates only when the final is independently invalidated (postprocessor change or `.ly` touch). Eventual fix: write the raw to a temp path and rename atomically, or a trailing-`</svg>` integrity check before reuse. RR-only (Q7; pre-existing class, rare trigger). **Judged 2026-07-22 by both cold judges, SUPERSEDING the verdict recorded above:** defect-verifier ruled it real but NOT broken (a hard-killed render is an incidental OS state, not how the build is driven, per [#786](https://github.com/wainwmr/spem-player/issues/786)); smell-weigher then matched Q7 maintainable at the raised build-code bar, since the artefact at risk is a user-facing score SVG. Ticket: Tech Debt, filed as [#898](https://github.com/wainwmr/spem-player/issues/898).

8. **The LilyPond command is resolved from global env at two independent depths** (`lilypondCommand` `:210-225`; called by `checkLilypond` at `:230` and inside `buildScore` at `:400`, once per pool worker). The version gate's invariant (the binary probed is the binary rendered) holds only by `main()`'s call order; `lilypondCommand()`'s `process.exit(1)` (`:218`, `:222`) is reachable from inside an in-flight pool worker if `main()` is reordered or the exported `buildScore` (`:520`) gains a second caller, bypassing the pool's fail-fast accounting and the cleanup catch. Fix shape: resolve once in `main()`, pass down as a run-config argument (roughly +4/-2 production lines); the security suite's env-stubbing then becomes argument-passing. **BT-v2:** RR-only. Real, not broken (cannot fire today: `checkLilypond` exits first on the same input); Q7 maintainability, area-weighted down per [#630](https://github.com/wainwmr/spem-player/issues/630). Was ticket [#846](https://github.com/wainwmr/spem-player/issues/846), closed to rr under the retired verdict; re-judged 2026-07-21 under the corrected Q5-Q7 test: Ticket: Tech Debt, and the ticket is REOPENED.

9. **`lilypondCommand()` has no `@returns` type in a package that type-checks** (`:210`). `parsed` comes from `JSON.parse`, so it is `any`, and the non-empty-tuple invariant that makes `const [bin, ...prefix] = lilypondCommand()` safe is invisible to the compiler. Add `/** @typedef {readonly [string, ...string[]]} LilypondCmd */` and `/** @returns {LilypondCmd} */`; `bin` then types as `string`, and a future edit that could return `[]` fails at the boundary rather than at `execFile` time inside a parallel render. The runtime check stays (it validates a JSON string from the environment). One-liner; rides with any touch of the file. (From [#846](https://github.com/wainwmr/spem-player/issues/846), 2026-07-14.)

10. **`LILYPOND_CMD='[""]'` passes validation and produces a misleading diagnostic** (`:220-222`). `parsed.every((s) => typeof s === "string")` admits the empty string; `execFile("", ...)` then throws ENOENT, which `checkLilypond` reports as lilypond not being installed or on PATH, sending the developer to inspect `PATH` when `LILYPOND_CMD` is the problem. Tighten to `typeof s === "string" && s.length > 0` with a message naming `LILYPOND_CMD`. One line. (From [#846](https://github.com/wainwmr/spem-player/issues/846), 2026-07-14.)

### 2026-07-08 buildScores.security.test.ts hunt (CLAUDE) — module findings

1. **`--choir` is interpolated unescaped into a glob pattern.** `buildPattern` (`:228-230`) builds `` `${lyDir}/Choir ${choir}.ly` `` and hands it to `globSync`. Unlike `--version` and `--notation`, whitelisted at `:85-93` because they become output-directory path segments, and unlike `--outDir`, which reaches `execFileSync` as a literal argv element, `--choir` is bounded by nothing: `*`, `?`, `[]`, `{}` and `..` all pass through. `--choir '*'` silently widens a one-score build to all eight; `--choir '*/../*'` traverses, bounded only by the literal `Choir` prefix (with its trailing space) and the `.ly` suffix, and any matched `.ly` is then compiled by LilyPond, which executes embedded Guile because `-dsafe` is not passed. **Classified RR-TD by the ten questions, not escalated.** Q1 real: yes. Q2 broken: **no** — no CI workflow passes `--choir` (verified: `grep -rn -- --choir .github/` is empty), and the security widening of "reachable" fails, because anyone who can set `--choir` is already executing this build script and therefore already has command execution: no privilege boundary is crossed and no attacker gains anything. Real but not broken. Q5 no, Q6 no, Q7 only weakly (a fragile structure made robust), and [#630](https://github.com/wainwmr/spem-player/issues/630) area-weights maintainability down in build code. Clears no #484 category that earns a standalone ticket. If it is ever hardened, `:72-74`'s own help text (`"I A", "I B", ...`) already documents the bound: `/^[A-Za-z0-9 ]+$/`. Note `doc/BUILD.md:80` enumerates the flags that cannot inject and omits `--choir`. Glob-pattern injection, not shell injection. RR-only; rides along with adjacent work. spem-pr-test-analyzer, 2026-07-08.

2. **`lilypondCommand` accepts an array of empty strings.** `:133` checks `Array.isArray`, `length !== 0`, and `every(s => typeof s === "string")`, so `LILYPOND_CMD='[""]'` returns `[""]` and `bin` becomes `""`. The error message promises "a non-empty JSON array of strings" and the check delivers a non-empty array of possibly-empty strings. `execFileSync("")` then throws `ERR_INVALID_ARG_VALUE` synchronously, which `checkLilypond`'s catch (`:152`) misreports as "lilypond is not installed or not on PATH": a malformed environment variable is misdiagnosed as a missing binary. It fails closed, so no shell is reached; this is diagnostic quality, not a vulnerability. Fix: `&& s.length > 0`, and add the test in the same commit rather than pinning the wart. Maintainability — Q7. RR-only. spem-pr-test-analyzer, 2026-07-08.

3. **`process.exit` used as control flow, with a fallthrough.** `lilypondCommand`'s `JSON.parse` catch (`:129-132`) calls `process.exit(1)` with no `return` or `throw`, then falls into the array check at `:133` on `parsed === undefined`. Correct in production, because `process.exit` never returns. Under a no-op exit stub, **both** `console.error` branches fire and the function returns `undefined`; `mjs:254`'s `const [bin, ...prefix] = lilypondCommand()` would then destructure a string into characters, giving `bin === "l"` for `LILYPOND_CMD='"lilypond"'`. The function is not safely reusable in-process. Fix: `return`/`throw` after the exit, or route both failures through one `fail(msg)` helper. Maintainability — Q7. RR-only. spem-silent-failure-hunter, 2026-07-08.

4. **`checkLilypond`'s `version` parameter is dead.** `:140` declares `function checkLilypond(version)` and `:283` passes an argument, but the bare identifier `version` is never read in the body (verified: its only other occurrences there are a comment, the `--version` CLI string, and the `'lilypond --version'` message text). It misleads a reader into thinking the whitelisted version gates the LilyPond check. Fix: drop the parameter. Simplify — Q6. RR-only. spem-pr-test-analyzer, 2026-07-08. **DUPLICATE of item 2 above, 2026-07-22:** the same dead parameter, recorded twice in this report. Judged and filed once, as [#890](https://github.com/wainwmr/spem-player/issues/890). Do not re-judge or re-file this entry.

## 8. Investigations

1. Item [#408](https://github.com/wainwright1000/spem-tools/issues/408) — Investigate command injection risk in buildScores.mjs execSync. Verify whether untrusted input can reach `--version` or `--notation`, and whether `execSync` should be switched to array-form invocation or `validateOptions` should whitelist allowed values. **Resolved** (both done in #624).
   - **Resolved 2026-06-15:** `isitabug(packages/scores/build/buildScores.mjs:200): new-ticket — filed Ticket [#624](https://github.com/wainwmr/spem-player/issues/624) (tooling bug).`

### 2026-07-08 audit downgrade (VERA)

- **Unguarded `rmSync` in the build-failure `catch` (was Ticket [#786](https://github.com/wainwmr/spem-player/issues/786), closed not-planned).** `:257` runs a bare `rmSync(svg, {force:true})` before its `console.error` and `process.exit(1)`, whereas the guarded twin at `:265-273` wraps the same call in its own `try`, so an `EPERM`/`EBUSY` on the SVG throws past the diagnostic. Real, and a genuine oversight (the twin proves intent), but **not broken in normal use** (Q2): it needs a LilyPond build failure and a simultaneous lock on that exact SVG, a conjunction the build never generates, and `{force:true}` already swallows `ENOENT`. The #786 body also overstated the benefit twice (both verified by CLAUDE, job #56): an uncaught exception exits 1 anyway, so there is no exit-code change; and `execFileSync` runs `stdio:"inherit"`, so LilyPond's real error never reaches `error.message` (which is `"Command failed: ..."`). Genuine benefit is only the `console.error` line printing and a clean exit rather than a stack dump. An XS defensive-hardening ride-along for the next `buildScores.mjs` touch, not a standalone ticket.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#519](https://github.com/wainwmr/spem-player/issues/519) — (closed — not_planned) compareVersions fails on pre-release LilyPond versions. (Todo)
- [#521](https://github.com/wainwmr/spem-player/issues/521) — (closed — duplicate) Partial SVG not cleaned up on LilyPond build failure. (Todo)
- [#539](https://github.com/wainwmr/spem-player/issues/539) — (closed — completed) buildScores integration test: two Windows-only defects (merged 7fe3191 / PR #550; finding 4).
- [#549](https://github.com/wainwmr/spem-player/issues/549) — (closed — completed) checkLilypond discards error evidence (merged f5cdca7; finding 6).
- [#548](https://github.com/wainwmr/spem-player/issues/548) — (closed — completed) test:lilypond script finds no test files on Windows (unquoted glob; fixed in #548, PR #597 — vitest substring filter) — found during #539 verification.
- [#624](https://github.com/wainwmr/spem-player/issues/624) — (closed — completed) Command injection via execSync (fixed: execFileSync array-form + value whitelist; PR #629).
