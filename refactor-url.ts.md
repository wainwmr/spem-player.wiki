<!-- authoritative: true -->
<!-- canonical_source: wiki -->
<!-- last_reviewed: 2026-06-17 -->

> [!CAUTION]
> **Authoritative source.** This refactor report is maintained in the wiki. The agent reads this page directly. Edits here affect how the agent investigates and specifies tickets.

<div style="background-color: #fff8dc; padding: 12px; border-left: 4px solid #f0ad4e;">

**Why this matters:** If you find a bug, attack vector, or stale observation in this file, edit it here. The agent will see your changes on the next `specify` or `bug-hunt` session.

</div>

- **Generated:** 2026-06-13 09:50 UTC
- **Updated:** 2026-06-17 04:06 UTC
- **Commit:** `c569fb3`
- **Target file hash:** 555074541b93f29a5c74b5a6d1ddc2a31df462ffdc91d117889944c8316b4983

## Summary

- Defects: 0
- Tech Debt: 1
- Investigations: 0
- False Positives: 2
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Audited: 2026-06-17
- BT-v2 reclassified: 2026-06-17

## 1. File-level summary

`packages/pwa/src/ts/url.ts` parses the page's URL query string into a `ParsedURL` (recording, choir, part, bar, dark, early). Its single exported function, `parseURLSearch`, is the seam between an untrusted URL and the application's initial state. This report was created post-merge for [#241](https://github.com/wainwmr/spem-player/issues/241), which had no prior refactor report.

## 2. Code character

A small, pure, synchronous function of about fifty lines, with no DOM access and no side effects. It splits the query string on `&`, walks the parameters through an if/else chain keyed on the parameter name, and then derives the default initial bar from the parsed recording. It exports one interface (`ParsedURL`) and one function.

## 3. Markers and attack vectors

- The entire query string is user-controlled, so every branch parses untrusted input, and the validation each parameter receives is uneven (the source of the refactor items below).
- `recording` coerces silently: any value other than `"alc"` is treated as CotE.
- `choir` and `bar` are passed through without an in-parser bounds check, but their consumers (`setChoir`/`setBar`) clamp them, so no out-of-range value reaches indexing (see False Positives).

## 4. Test coverage

`packages/pwa/src/test/url.test.ts` covers `parseURLSearch`, and was extended in #241 to assert the recording-keyed default initial bar (`1 - intro_beats[r] / 4`) and the explicit `?bar=` override (including `?bar=0`). The input-validation edge cases in the refactor items below are not yet covered.

## 5. Call frequency

Called once, at application startup, to seed the initial state from the page URL. It is not on any hot path.

## Defects

None identified.

## 6. Tech Debt

1. **`recording` else-branch silently coerces unknown values to CotE.** Any value that is not `"alc"` falls through to `r = 1` (CotE) with no log or validation, so a typo, the wrong case, or an empty value silently selects the wrong recording. Candidate fix: a tight `alc`/`cote` allowlist with a defined behaviour for an unmatched value. Surfaced (not introduced) at the #241 Vera gate, out of scope for #241. **Examined 2026-06-15: confirmed rr-only — the wrong recording is reachable only by a hand-edited URL, not normal use, so real-but-not-broken; clears no #484 category, no ticket.**

   BT-v2 (2026-06-17): re-confirmed RR-only against live source (`url.ts:42-44` on `origin/main@c569fb3`). The `else r = 1` branch is real; reachable only by hand-editing `?recording=` to a non-`alc` value, which the application never generates — Q2 excludes malformed input, so real-but-not-broken. Qualifies under no Q5–Q7 category. Stays RR-only.

## 7. Investigations

None identified.

## False Positives

1. **`choir` accepts any non-NaN number with no range check — but the consumer clamps it (was Tech Debt 2).** `parseURLSearch` does set `choir` verbatim (unlike the `part` branch's `0 <= n < config.parts.length` guard), so `?choir=99` / `?choir=-1` pass through the parser. But `setChoir` (`index.ts:120`) clamps on entry — `Math.min(Math.max(0, c), config.choirs[0].length - 1)` — so the value is corrected before any `config.choirs[...]` access; the claimed out-of-bounds cannot occur. A parser-side guard would be dead code. Reclassified 2026-06-15 after tracing the consumer.

   BT-v2 (2026-06-17): re-confirmed False Positive — the clamp is live on `origin/main@c569fb3` (`setChoir`, `index.ts:120`: `Math.min(Math.max(0, c), config.choirs[0].length - 1)`). Guard-defended; not real.

2. **`?bar=` override is unbounded — but the consumer clamps/wraps it (was Tech Debt 3).** `parseURLSearch` accepts any numeric `?bar=` verbatim, so `?bar=-500` / `?bar=99999` pass through. But `setBar` (`index.ts:153-159`) guards the range: `>= 140` pauses and resets to bar 0, `< 0` jumps to bar 139. No out-of-range value reaches bar indexing; the claimed unchecked flow does not occur. Reclassified 2026-06-15 after tracing the consumer.

   BT-v2 (2026-06-17): re-confirmed False Positive — the range guard is live on `origin/main@c569fb3` (`setBar`, `index.ts:152+`: `>= 140` pauses and resets to 0, `< 0` jumps to 139). Guard-defended; not real.

**Root.** Both share one cause: `url.ts` is a pure parser, and range validation lives in the setters (`setChoir`/`setBar`), which clamp. The original #241-gate findings flagged the parser's missing guards without tracing the consumers that defend them.

## Known / Yeah-We-Know

Regenerated by `audit-refactor-reports`.

## Resolved

### Previously tracked

- [#241](https://github.com/wainwmr/spem-player/issues/241) — (closed — completed) Use the requested recording's intro_beats for the initial bar. Fixed in PR [#576](https://github.com/wainwmr/spem-player/pull/576): `parseURLSearch` now keys the default initial bar off the *parsed* recording `r` (`1 - intro_beats[r] / 4`) after the parameter loop, with a `barParam` sentinel so an explicit `?bar=` (including `0`) overrides; the dead pre-loop `recording` local was removed.
