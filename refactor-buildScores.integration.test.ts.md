# Refactor report: buildScores.integration.test.ts

- **Generated:** 2026-07-07 23:47 UTC
- **Updated:** 2026-07-07 23:47 UTC
- **Commit:** b750665
- **Scope:** packages/scores/test/buildScores.integration.test.ts
- **Target file hash:** 0420972a03978ccf0fa3cce0e6cb763a8891539bf8ef0af51c6a8e3ae9fae053
- **Reviewers:** unrecorded (predates the field; hunt did not record reviewer coverage)

## Summary

- Defects: 1 (user-facing: 0, internal: 1)
- Tech Debt: 13
- Investigations: 0
- False Positives: 3
- Known / Yeah-We-Know: 0
- Bugs filed: 1
- Tech debt filed: 1
- Audited: 2026-07-08

## 1. File-level summary

`packages/scores/test/buildScores.integration.test.ts` (727 lines, 17 tests) is
the subprocess-heavy Vitest integration suite for the LilyPond score pipeline
(`packages/scores/build/buildScores.mjs` + `postprocessSvg.mjs`). It generates a
fake lilypond (a Node helper driven through `LILYPOND_CMD` as `[node, helper]`,
no shell, the #624 mechanism), builds an isolated `mkdtempSync` workspace per
test (build scripts, `.ly` sources, an xmldom copy for the ESM import), and
asserts SVG outputs, rebuild-by-mtime caching (the Vera-353 contract: 16 / +16 /
+8 / +8), CLI flag rejection, version checking, and delete-SVG-on-failure paths.
The fake logs each invocation to `temp/fake_lilypond_invocations.log` at the
repo root; `countScoreInvocations` reads it back for the caching assertions.

## 2. Code character

Purposeful and battle-scarred in the good sense: the fake deliberately models
real LilyPond's refusal to create output directories because leniency once
masked #318, and the file carries that lesson as a comment. Later tests
(#394, #549) adopt strong pinning idioms (pre-existence asserts, marker pins);
earlier tests predate that discipline, which is the headline finding class.
Heavy copy-paste of the spawnSync block; helpers are plain and readable.

## 3. Markers and attack vectors

- No TODO / HACK / FIXME / XXX markers found.

## 4. Test coverage

The target is itself a test file, so instrumented coverage was skipped by
judgement (a self-executing spec). What the suite covers of the module: full
build, clean-checkout mkdir (#318), mtime caching and the three rebuild-scope
contracts (Vera 353), bare-flag rejection (#306), version parse/too-old paths
(#549), delete-on-failure for both lilypond (#394) and postprocess, OUP
default-scoping, postprocessor-mtime invalidation (#393). Coverage-quality gaps
found by this hunt (accept-paths, vacuous-pass pins) are Tech Debt items 6-9
below, bundled into [#783](https://github.com/wainwmr/spem-player/issues/783).

## 5. Call frequency

Invoked via `pnpm --filter @spem/scores test:integration` (the package script),
the root alias `pnpm run test:lilypond`, and in CI by the Scores CI workflow
(`.github/workflows/scores-ci.yml:46`, `pnpm --filter @spem/scores test`, which
runs all package tests), path-filtered on `packages/scores/**`. Windows local
invocation of the package script is broken by a shell glob
([#763](https://github.com/wainwmr/spem-player/issues/763), parked fix); the CI
path is Linux and unaffected.

## 6. Static analysis findings

`grep_windows_antipatterns.py`: one W04 hit on the `fileURLToPath` import line;
the sole use is the canonical `fileURLToPath(import.meta.url)` form the screen
itself excludes (False Positive 1 below). No other signatures matched; the
mtime-offset tests use explicit `+2000ms` future touches, dodging W05 by
design.

## Defects

1. internal — Stale CI trigger-gap documentation, three surfaces
   [#782](https://github.com/wainwmr/spem-player/issues/782). `doc/TESTING.md:64`
   asserts "the `packages/scores/test/**` trigger gap (#558)" as current,
   contradicting its own § CI Behaviour section; `tests-local/architecture-test.md:16`
   claimed a `dorny/paths-filter` gate and cited a nonexistent
   `doc/CI.md § integration job`; `tests-local/method-work.md` step 10c cited the
   retired `lilypond.yml` and `lilypond/src/**` paths. Reality: scores-ci.yml's
   `packages/scores/**` filter covers tests, and #558 closed 2026-06-12. The
   ticket carries the repo-doc half; both local surfaces were corrected by this
   hunt (apply-shared, 2026-07-08).

## Tech Debt

**2026-07-12:** ticket [#783](https://github.com/wainwmr/spem-player/issues/783)
bundled items 1-4 and 6-13 into a standalone hardening ticket. The cold
ticketability judge ruled qualifying-but-ride-along (real and qualifying, not
worth a standalone ticket); closed not_planned per Andrew's ruling, 2026-07-12.
The findings stay RR-only as listed below; item 5 was always RR-only
(unmeasured). The closed ticket carries the per-item acceptance criteria and
mutation-verification sketches for whoever rides along.

1. Dead NODE_PATH plumbing in `envWithFakeLilypond` (lines 101-108)
   [#783](https://github.com/wainwmr/spem-player/issues/783). Node ESM ignores
   NODE_PATH; both build scripts are pure ESM, and the workspace xmldom copy
   exists precisely because of that. The comment asserts a mechanism that cannot
   work. Q6.

2. Twelve duplicated spawnSync call sites
   [#783](https://github.com/wainwmr/spem-player/issues/783). Identical option
   objects; a `runBuild` helper removes ~40 lines and one divergence surface
   (and is the natural home for the `result.error` check, item 10). Q6.

3. The fake-lilypond log is repo-level shared state (lines 27-31, 80-82)
   [#783](https://github.com/wainwmr/spem-player/issues/783). Lives outside the
   per-test workspaces, is never cleaned by afterAll, and its correctness rests
   on two undocumented invariants (sequential execution, single writer); a
   `.concurrent` conversion or second consumer would corrupt counts silently.
   Relocate into `fakeDir`. Q7. **Promoted to a defect and filed as
   [#910](https://github.com/wainwmr/spem-player/issues/910) (2026-07-31):** the
   invariant risk is observed, not latent — a timed-out test's orphaned build
   appends after the next test's rm (see Investigations 1).

4. Eight redundant per-test `, 60000` timeouts
   [#783](https://github.com/wainwmr/spem-player/issues/783). Duplicate the
   config default (`vitest.config.ts` `testTimeout: 60000`). Q6.

5. Per-test workspace rebuild copies xmldom ~14 times (lines 150-194). A
   template workspace built once and cloned per test does the same work once.
   Q5 waste named but unmeasured, so RR-only pending a measurement; revisit if
   the suite's CI time bites.

6. "deletes SVG on post-processing failure" can vacuous-pass (lines 506-542)
   [#783](https://github.com/wainwmr/spem-player/issues/783). No error-marker
   pin (any pre-build failure passes, including a `status: null` spawn error,
   which `.not.toBe(0)` accepts), and no pre-existence assert (rests on
   "Choir I A" sorting first). Convergent 4x across the reviewer panel; the
   #394 sibling shows the hardened shape. Q7.

7. "caches by mtime" never pins the first-run count (lines 266-297)
   [#783](https://github.com/wainwmr/spem-player/issues/783). A broken log path
   certifies `0 === 0`; every sibling pins `toBe(16)`. `countScoreInvocations`
   conflates log-missing / log-empty / zero-invocations. Q7.

8. "does not build OUP" assertions structurally cannot fail (lines 544-579)
   [#783](https://github.com/wainwmr/spem-player/issues/783). The workspace
   contains no OUP sources and pre-creates the empty dir; both assertion blocks
   are wrapped in `existsSync` guards that skip silently. The test pins a
   default, not an exclusion mechanism (buildScores has none). Q7.

9. Three accept-paths untested end to end
   [#783](https://github.com/wainwmr/spem-player/issues/783). Valid
   `--notation`, valid `--choir`, and the `files.length === 0` loud exit; a
   silent-continue regression would report "Done." having built nothing. Q7.

10. `result.error` never inspected on any spawnSync call
    [#783](https://github.com/wainwmr/spem-player/issues/783). A spawn failure
    debugs as "expected null to be 0" with no message. Q7.

11. Fake lilypond validates neither infile existence nor `--svg` (lines 59-78)
    [#783](https://github.com/wainwmr/spem-player/issues/783). A
    wrongly-computed source path still yields a plausibly-named stub SVG, and a
    dropped `--svg` (PDFs in production) stays green; extends the fake's own
    #318 strictness doctrine. Q7.

12. `createFakeLilypond` returns the dir; consumers need the helper path
    (lines 38-46 vs 99-100)
    [#783](https://github.com/wainwmr/spem-player/issues/783). The filename
    literal is duplicated and the bare-string parameter accepts any directory;
    the failing-lilypond test already shows the cleaner shape. Also: the
    undocumented log-clear side effect, and the LILYPOND_CMD JSON-encoding rule
    restated at two sites. Q7.

13. Small pins and residue
    [#783](https://github.com/wainwmr/spem-player/issues/783). The
    too-old-version test asserts the constant minimum, never the installed
    version; the dead `--version` filter in `countScoreInvocations` (the fake
    exits before logging version calls; substring-over-broad);
    version-above-minimum acceptance untested; per-SVG rebuild granularity via
    the missing-SVG path untested; `--outDir`/`--srcDir` honoured in main but
    untested anywhere (check callers, then test or remove). Q7.

14. Render-heavy integration tests carry the 60s `testTimeout` and `postprocessSvg.cli.integration.test.ts:92` a 10s `spawnSync` timeout; under a 6-process CPU/IO burn (2026-07-28 probe, `integ-modload-1.log`) three tests exceeded 60s (one needed 100s) and four node spawns returned `ETIMEDOUT`. Fixed wall-clock thresholds bounding variable-cost renders and spawns. (Q7 Maintainable, app weight; same cold-gate chain as the pwa sibling.) Filed as [#905](https://github.com/wainwmr/spem-player/issues/905).

## Investigations

1. **Invocation-count inflation under concurrent suites** (Item [#1441](https://github.com/wainwright1000/spem-tools/issues/1441)). Observed once (2026-07-28, E3 probe): nine count assertions failed with inflated counts (eight of them first-count-after-rm, expected 16, received 18 to 32; one afterSecond 27 vs 20; `fails fast` got 6 where <=2). Not reproduced in five subsequent E3-class runs, four of them journaled (`probes/flake1441-journal.py`): zero cross-test line interleaving. Ruled out: cross-test stragglers through the build pool (impossible by construction: `runPool` awaits all lanes, `main` awaits the pool, `spawnSync` blocks the worker, single render call site at buildScores.mjs:401); external writers (only this file's spawns carry the fake `LILYPOND_CMD`); cache misfire as the whole story (first counts after an rm cannot over-render via mtime). **Resolution: Resolved 2026-07-31 (JACKIE).** Ticket: Tooling Bug.
   Question 2 (broken?): Yes — cold `defect-verifier` verdict `defect`. The
   discriminating evidence the item asked for exists in the journals from the
   four loaded probe runs (L1/L2/L3/L5): each shows a previous test's workspace
   writing to the shared log AFTER the next test's GONE/rm event (journal-L1
   lines 265-272: seven lines for `spem-build-test-0wWLkx`, 17-29s post-GONE),
   and the same runs carry 60s-timeout teardowns (84s/70s/68s in L1) as the
   orphan-production channel. Every logged line names its own workspace's
   legitimate build, so genuine extra renders are ruled out; the branch is a
   test-isolation race, not a caching defect. Disposition: filed
   [#910](https://github.com/wainwmr/spem-player/issues/910) (per-test log),
   refactor item 3 annotated.

## False Positives

1. W04 anti-pattern hit (line 17) is the import statement; the sole use is the
   canonical drive-letter-safe form the screen excludes.

2. PATH-override suspicion refuted empirically (2026-07-08): on Windows,
   `{...process.env, PATH: ""}` yields exactly one PATH-like key, the child
   sees PATH empty, and `spawnSync("lilypond")` fails ENOENT, so the
   "fails gracefully without lilypond" simulation is sound even with LilyPond
   installed; the feared real-build-into-the-repo path does not exist.

3. Missing per-test-timeout worry is void: the package config sets
   `testTimeout: 60000` globally (see Tech Debt 4, the inverse finding).

## Known / Yeah-We-Know

None identified.

## Resolved

None identified.
