# Refactor Report — ci group (GitHub workflows + Netlify config)

- **Generated:** 2026-07-04 18:50 UTC
- **Updated:** 2026-07-12 23:20 UTC
- **Commit:** 7f314e3
- **Scope:** .github/workflows/*.yml (10 files), netlify.toml

## Summary

- Defects: 0
- Tech Debt: 4
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 1
- Audited: 2026-07-04

## 1. Group-level summary

The CI/CD surface: ten GitHub Actions workflows plus the Netlify build
configuration, 466 lines total. Three CI gates partitioned by path filters
(pwa-ci, monitor-ci, scores-ci) with a `test-noop` complement so every PR gets a
required check named `test`; a push-helper regression workflow (#727); two
scheduled runs (pwa-e2e nightly, monitor-run daily); a merge-time usage refresh
(monitor-refresh, #699); dependabot patch auto-merge; and the spine-on-close
labeller (#674). Deploys are Netlify-native (`netlify.toml`); the two-stage
build (scores-ci commits SVGs, Netlify builds the app) is documented in
`Architecture-Build`. First hunt on this group (2026-07-04); canonical repo doc
is `doc/CI.md`.

## 2. File inventory

How each file is invoked: workflows are invoked by GitHub Actions on their
trigger events below; `netlify.toml` is read by Netlify on every push and PR.

- `.github/workflows/pwa-ci.yml` (44 lines) — the required `test` gate: clean
  install (`pnpm ci`, the pnpm builtin), check+build, unit tests. Push/PR on pwa
  paths + nightly 00:00 UTC cron (top-of-hour delay accepted in a comment).
- `.github/workflows/test-noop.yml` (36) — the paths-ignore complement giving a
  green `test` when no gated package changed.
- `.github/workflows/monitor-ci.yml` (26) — monitor package tests, job `test`.
- `.github/workflows/scores-ci.yml` (63) — LilyPond SVG regeneration; actor
  guard against self-trigger; git-timestamp restore so mtime caching works in
  CI; commits SVGs deliberately WITHOUT `[skip ci]` (Netlify must rebuild;
  Ticket [#751](https://github.com/wainwmr/spem-player/issues/751) fixes the
  doc/CI.md line that claims otherwise).
- `.github/workflows/pwa-e2e.yml` (27) — nightly Playwright run, report
  artifact on failure.
- `.github/workflows/monitor-run.yml` (50) — daily usage check; PAT checkout
  for the series commit (`[skip ci]`, `--no-verify`).
- `.github/workflows/monitor-refresh.yml` (74) — merge-time series refresh;
  hourly cap via `git log --grep` (fetch-depth 0 supports it); loop-safe.
- `.github/workflows/reset-spine-on-close.yml` (69) — terminal `.WSx` painter
  ([#674](https://github.com/wainwmr/spem-player/issues/674)).
- `.github/workflows/push-helper-test.yml` (23) — push-with-rebase regression
  test ([#727](https://github.com/wainwmr/spem-player/issues/727)).
- `.github/workflows/dependabot-auto-merge.yml` (23) — native auto-merge for
  dependabot patch PRs.
- `netlify.toml` (31) — build command, publish dir, ignore filter (see Tech
  Debt 1-2).

All UTF-8, LF, no markers.

## 3. Static errors

- None identified.

## 4. Cross-file inconsistencies

- **Verified sound — the required-check partition.** Every PR path yields at
  least one job named `test`: the pwa/monitor/scores path filters, the
  push-helper paths, and test-noop's paths-ignore complement partition the tree
  with no uncovered class. Empirically confirmed on monitor-only PR
  [#743](https://github.com/wainwmr/spem-player/pull/743) (`test pass` via
  monitor-ci). The one theoretical hole — a bot-authored scores PR suppressed by
  scores-ci's actor guard — has no real producer.
- **Verified sound — install variants.** `pnpm ci` (builtin clean-install) in
  pwa workflows, filtered installs in monitor workflows, full install in
  scores-ci: all effectively frozen-lockfile (pnpm auto-enables it when CI=true),
  so the explicit-flag variation is cosmetic, not drift.
- **Missing `branches: [main]` on two PR triggers** — Tech Debt item 4.

## 5. Workflow-specific checks

- Self-committing workflows are loop-safe by three different mechanisms, each
  correct for its trigger: scores-ci's actor guard (its own paths would match
  the SVG commit), monitor-run/refresh's `[skip ci]` plus paths that no
  workflow watches, and monitor-refresh's hourly cap.
- Cron staggering is deliberate: 00:00 pwa-ci, 02:00 e2e, 02:29 monitor-run
  (off-hour per its comment, #454).

## 6. Defects

None identified.

## 7. Tech Debt

Items 1-2 were bundled into board ticket
[#761](https://github.com/wainwmr/spem-player/issues/761) (tech debt, Tooling,
XS, ~maint ~simp), closed not-planned 2026-07-12 after the cold
ticketability judge ruled them qualifying-but-ride-along; both are now
RR-only and ride along with adjacent work.

1. **Netlify ignore filter omits three build-changing inputs.** `netlify.toml:14`
   watches an explicit path list that misses the ROOT `package.json` (owns the
   `build` script chain Netlify runs), `.nvmrc` (node version selection), and
   `packages/pwa/tsconfig.json` (esbuild settings). A merge changing only one of
   these skips the build and production silently serves the previous deploy
   until the next qualifying push. Latent (no such wrong merge on main today);
   the Architecture-Build Known-fragility note names this drift class
   generically — these are the live specifics. Q7. RR-only.
   [#761](https://github.com/wainwmr/spem-player/issues/761)

2. **Dead `functions` config.** `netlify.toml:16` points at `netlify/functions`,
   which does not exist; the feedback form posts to `/` (Netlify forms,
   `index.ts:633`) and no function is referenced anywhere. Q6, one-line
   deletion. RR-only.
   [#761](https://github.com/wainwmr/spem-player/issues/761)

3. **Root `ci` script is shadowed by the pnpm builtin (the W08 class, live).**
   `package.json:21` names a script `ci`, but `pnpm ci` resolves to pnpm v11's
   builtin clean-install alias, so `pnpm ci` and `pnpm run ci` silently do
   entirely different things. Every current consumer uses the right form
   (workflows mean the builtin; docs and methods say `pnpm run ci`;
   `doc/CI.md:32` is correct), but the collision already misled the
   Architecture-Build page into claiming the test job runs everything twice
   (corrected this hunt). RR-only: the W08 screen signature plus correct docs
   mitigate, and a rename (e.g. `verify`) sweeps package.json, doc/BUILD.md,
   doc/CONTRIBUTING and several method files for a confusion with one recorded
   casualty; maintainability is area-weighted down in build tooling
   ([#630](https://github.com/wainwmr/spem-player/issues/630)). Revisit if it
   misleads again.

4. **Two PR triggers lack the `branches: [main]` filter.**
   `scores-ci.yml:9-11` and `push-helper-test.yml:11-14`, where pwa-ci,
   monitor-ci and test-noop all carry it. Harmless today (every PR targets
   main); align whichever file is next touched. RR-only.

## 8. Investigations

None identified.

## 9. False Positives

1. **Install-flag drift.** monitor-ci's bare `pnpm install --filter` looked
   like a missing `--frozen-lockfile` next to monitor-run/refresh's explicit
   flag; not real — pnpm auto-enables frozen-lockfile when CI=true, so all
   installs are frozen and the variation is cosmetic. Recorded so it is not
   re-flagged.

## 10. Known / Yeah-We-Know

None identified.

## 11. Resolved

None identified.

## Cross-file notes

- The `pnpm ci` misdescription in `tests-local/architecture-build.md` (claimed
  the test job runs check/build/tests twice) was corrected in-hunt via
  apply-shared and the wiki mirror synced; `doc/CI.md:32` was already correct.
- Known adjacent tickets, not re-found: Ticket
  [#751](https://github.com/wainwmr/spem-player/issues/751) (doc/CI.md's wrong
  `[skip ci]` claim, specified) and Ticket
  [#726](https://github.com/wainwmr/spem-player/issues/726) (cron jobs have no
  failure notification, In Progress).
