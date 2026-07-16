# Refactor report — packages/pwa/e2e/third-party-stall.spec.ts

- **Generated:** 2026-07-16 18:30 UTC
- **Updated:** 2026-07-16 18:30 UTC
- **Commit:** 92d6b37
- **Scope:** packages/pwa/e2e/third-party-stall.spec.ts
- **Target file hash:** 4623bb205351bdf871be6be59afef0a564c1fd1a397efea1ae4d745b99cb8f60
- **Reviewers:** spawned: spem-code-reviewer, spem-type-design-analyzer, spem-silent-failure-hunter, spem-pr-test-analyzer (per-file, risk medium + the test-file addition)

## Summary

- Defects: 0 (user-facing: 0, internal: 0)
- Tech Debt: 9
- Investigations: 0
- False Positives: 1
- Known / Yeah-We-Know: 0
- Bugs filed: TBD
- Tech debt filed: TBD
- Audited: 2026-07-16

## a. File-level summary

`third-party-stall.spec.ts` is the Playwright regression suite for
[#799](https://github.com/wainwmr/spem-player/issues/799) (merged as PR
[#860](https://github.com/wainwmr/spem-player/pull/860), 2026-07-16): the app's
render and interactivity must not depend on third-party hosts. It has three
jobs, deliberately cohesive around that ticket: a generated stall matrix (per
listed host, three tests holding the host's route open forever and asserting
the DOM builds, `init()` ran — the `choir` attribute probe — and deep links
apply), a hand-written donation-button suite (our own markup, measured WCAG
contrast in both themes, no vendor fetch), and two page-hygiene self-checks (no
parser-blocking classic script; the completeness pair proving every third-party
host named in the served page is in `THIRD_PARTY_HOSTS` and conversely).

Consumption path: Playwright `testDir: e2e`, all three projects
(chromium/firefox/webkit), invoked by `.github/workflows/pwa-e2e.yml` (nightly
cron 02:00 + `workflow_dispatch`) and locally via `pnpm e2e`. The suite is a
nightly detector, not a merge gate. Executed live during this hunt: 18 passed,
3 fixme-skipped, on chromium.

The unit twin `packages/pwa/src/test/third-party-markup.test.ts` pins the same
invariants at the source level at PR time (vendor absence, beacon `async`, the
#839 premise pin); the two suites were treated as one coverage system in this
hunt to avoid double-counting.

## b. Code character

Long (563 lines) but disciplined: every non-obvious decision carries a
comment stating what would break without it (`waitUntil: "commit"` in the stall
tests, the `:defined` upgrade probe vs `toBeVisible`, the route-precedence
coupling with the page-errors fixture). The file states its own honesty
doctrine, twice: the host list's completeness is itself tested, and declared
gaps (fonts.gstatic.com; the fixme'd fonts.googleapis trio for
[#839](https://github.com/wainwmr/spem-player/issues/839)) are named rather
than silent. The hunt's findings are almost all places where the code is
narrower than the doctrine it states.

Sound by construction, verified this hunt: the host-is-the-test-title rule is
unrepresentable-illegal (no display-name field exists); `matchesHost` is shared
by the stall router and both completeness checks, so the two cannot diverge on
what "this host" means; duplicate list entries fail at Playwright collection
(duplicate titles); the `choir` probe at :294 is a true `init()`-ran probe
(verified against `index.ts:342-350` and `url.ts:31-33`); the URL-parse catch
in the completeness scrape is honest (failures push to `unparseable`, asserted
empty); fixme gating is correct and `test.fail()` is not an available
alternative (a known-failing stall test hangs rather than fails); the #839
premise pin in the unit twin closes the fixme-rot loop.

## c. Markers and attack vectors

- `test.fixme` / `fixmeIfKnownFailure` (:155, :216-224, :247-251) — the
  documented knownFailure mechanism for #839. Mapped; not a defect signal.
- No TODO/FIXME/HACK, no `@ts-` escapes, no lint disables, no `.skip`/`.only`.
- Changed once ever (created by `282a7d7`, PR #860).

## d. Test coverage

The target is itself an e2e spec; instrumented coverage was skipped (not
meaningful — the buildScores.integration precedent). The meaningful question is
mutation coverage of the guarded behaviour, assessed by the spawned
spem-pr-test-analyzer and confirmed against source: re-adding a parser-blocking
classic script is caught twice (live-DOM scrape + unit twin); reverting
`init()` to `window load` is caught by the `choir` probes under stall; beacon
`async`→`defer` is caught twice; a new third-party `script[src]`/`link[href]`
is forced into the list by the completeness pair, which auto-generates its
stall tests; a blind scrape is caught by the `listedButNotFound` converse. The
gaps that survive are the Tech Debt items below.

## e. Call frequency

Invoked on every e2e run: nightly via `.github/workflows/pwa-e2e.yml`, on
`workflow_dispatch`, and locally via `pnpm e2e` (all three browser projects, no
`testMatch` filter). 21 tests collected (12 generated + 3 fixme'd + 6
hand-written across the three suites at current list size).

## f. Static analysis findings

- Windows anti-pattern grep (`grep_windows_antipatterns.py`): clean.
- File is UTF-8, 26,954 bytes.
- Cross-file: the file's `contrastRatio` is being lifted into
  `e2e/helpers/computed-style.ts` by
  [#840](https://github.com/wainwmr/spem-player/issues/840) (in flight), which
  imports it back here. Findings against that function (item 8 below) belong to
  the moved home once #840 lands.

## g. Defects

None identified. Cold-verified: every finding of this hunt was ruled
real-but-not-broken (refactor) or false-positive by the `defect-verifier`
gate; no finding produced a detectably wrong result on a path the suite drives
today.

## h. Tech Debt

Items 1-2 are filed on the board as one bundled ticket,
[#864](https://github.com/wainwmr/spem-player/issues/864) (the completeness
scrape's read fidelity); items 3-9 are refactor-report-only ride-alongs
(smell-weigher: qualifying-but-ride-along, or rr-only).

1. [#864](https://github.com/wainwmr/spem-player/issues/864) —
   `third-party-stall.spec.ts:501-503` — the completeness test's inline-style
   regex matches only `url(...)`; a string-form `@import "https://host/x.css"`
   in an inline `<style>` is equally blocking, produces no `url(`, and ships
   with zero stall coverage while both completeness assertions stay green. Fix:
   extend the regex to match both `@import` forms. Q7, app-weighted (the
   test-of-record ruling); smell-weigher: ticketable.
2. [#864](https://github.com/wainwmr/spem-player/issues/864) —
   `third-party-stall.spec.ts:495` — any `link[href]` counts as a found host,
   including `rel="preconnect"`/`dns-prefetch` hints that fetch nothing; a
   leftover hint for a removed script host keeps `listedButNotFound` green
   while the three stall tests exercise a host the page never fetches. Fix:
   filter link elements to fetching rels. Q7, app-weighted; smell-weigher:
   ticketable. Bundled with item 1 (same read model).
3. `third-party-stall.spec.ts:495-507`, `:477-483` — the scrape's element
   scope is narrower than the docstring's "hosts NAMED in the served markup":
   hosts via `img[src]`/`iframe[src]`/`srcset`/`source[src]`/`object[data]`
   escape coverage accounting, and the scrape reads the live post-init DOM, so
   runtime-removed or runtime-injected tags escape too. Widen the selector
   where cheap and declare the DOM-time gap beside the transitive-host caveat.
   Q7; rides naturally with #864 when worked.
4. `third-party-stall.spec.ts:238-243` — nothing asserts the stall route ever
   intercepted a request; the cloudflareinsights stalls additionally rest on
   page-route-over-context-route precedence against the page-errors fixture's
   204 stub (:231-236), assumed but never evidenced. Fix: set a flag at
   handler entry inside `stall()` and assert engagement after the behavioural
   assertions (~10-15 lines). Q7, app-weighted; ride-along.
5. `third-party-stall.spec.ts:419-423` — `waitForLoadState("load")` is a no-op
   after the default-load goto at :344, and its comment claims an ordering
   guarantee it does not provide; a just-issued vendor request's event can
   still be in transit when `donationRequests` is asserted empty. Fix: replace
   with the flush round trip (`page.evaluate(() => undefined)`, the
   page-errors.ts:186 pattern) and correct the comment. Q7; ride-along.
6. `third-party-stall.spec.ts:356-364` — `target="_blank"` is unpinned while
   its dependent `rel="noopener"` is pinned; dropping `target` navigates the
   player away in-tab on a donation click with no red test in either suite.
   One-line `toHaveAttribute`. Q7, app-weighted; ride-along.
7. `third-party-stall.spec.ts:216-224`, `:251` — the fixme coupling is
   positional (a beforeEach in the generated describe); a future hand-written
   test calling `stall()` on the known-failing host would hang to timeout
   instead of being declared. Moving the `test.fixme` call into `stall()`
   deletes `fixmeIfKnownFailure` and the hook (~6 lines net). Q6+Q7;
   ride-along.
8. `third-party-stall.spec.ts:65-82`, `:40-60` — `backgroundBehind` composites
   `backgroundColor` only: an ancestor painting an opaque `background-image`
   with transparent background-colour is walked past, ancestor `opacity` is
   unmodelled, and `parse`'s `[\d.]+` admits multi-dot tokens that become NaN
   (fail direction safe: false red). All states reachable today throw loudly
   (no gradient/opacity sits on any ancestor of the two measured labels). Fix:
   throw on `backgroundImage !== "none"` and reject non-finite channels —
   in the helper home once [#840](https://github.com/wainwmr/spem-player/issues/840)
   moves the function. Q7; ride-along.
9. `third-party-stall.spec.ts:4-8` and the `@import` family list — two
   comment/pin notes: the `MIN_CONTRAST` rationale hard-codes style.scss facts
   (28px label, 0.75/0.65 scaling) that
   [#853](https://github.com/wainwmr/spem-player/issues/853) is changing (the
   4.5 conclusion survives every outcome; update the comment when #853 lands);
   and the Cookie font family is unpinned (removing it degrades the button
   face to a fallback font with no red test — a single computed-style
   assertion if ever worth it). Q7 at most; rr-only.

## i. Investigations

None identified.

## j. False Positives

1. `third-party-stall.spec.ts:139-163` — **"THIRD_PARTY_HOSTS entry invariants
   are enforced only by a comment and one per-call guard."** Raised by the
   type-design reviewer; refuted by the cold `defect-verifier`'s guard-trace:
   the completeness test itself enforces the entry invariants on every run — a
   malformed entry (empty, schemed, uppercase, own-origin, stale) matches no
   served hostname, so `listedButNotFound` (:553-561) fails loudly, and an
   own-origin entry additionally hangs the stall tests rather than passing
   vacuously. The undefended residue (`KnownFailure.ticket`/`why` shape) is
   developer-typo-only and cosmetic. Recorded so it is not re-flagged.
2. (Recorded within Tech Debt item context, not counted separately:) the
   "no aggregate all-hosts-stalled case" suggestion was refuted by the cold
   verifier — `window load` waits on every subresource, so any single-host
   stall already catches behaviour gated on all hosts settling; both guarded
   mechanisms are single-host-triggered.

## k. Known / Yeah-We-Know

None identified.

## l. Resolved

None identified.
