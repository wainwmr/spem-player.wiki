<!-- authoritative: true -->
<!-- canonical_source: wiki -->
<!-- last_reviewed: 2026-06-13 -->

> [!CAUTION]
> **Authoritative source.** This refactor report is maintained in the wiki. The agent reads this page directly. Edits here affect how the agent investigates and specifies tickets.

<div style="background-color: #fff8dc; padding: 12px; border-left: 4px solid #f0ad4e;">

**Why this matters:** If you find a bug, attack vector, or stale observation in this file, edit it here. The agent will see your changes on the next `specify` or `bug-hunt` session.

</div>

- **Generated:** 2026-06-13 09:50 UTC
- **Updated:** 2026-06-13
- **Commit:** `75a9071`
- **Target file hash:** 555074541b93f29a5c74b5a6d1ddc2a31df462ffdc91d117889944c8316b4983

## Summary

- Refactor items: 3
- Investigation items: 0
- Bugs filed: 0
- Audited: 2026-06-13

## 1. File-level summary

`packages/pwa/src/ts/url.ts` parses the page's URL query string into a `ParsedURL` (recording, choir, part, bar, dark, early). Its single exported function, `parseURLSearch`, is the seam between an untrusted URL and the application's initial state. This report was created post-merge for [#241](https://github.com/wainwmr/spem-player/issues/241), which had no prior refactor report.

## 2. Code character

A small, pure, synchronous function of about fifty lines, with no DOM access and no side effects. It splits the query string on `&`, walks the parameters through an if/else chain keyed on the parameter name, and then derives the default initial bar from the parsed recording. It exports one interface (`ParsedURL`) and one function.

## 3. Markers and attack vectors

- The entire query string is user-controlled, so every branch parses untrusted input, and the validation each parameter receives is uneven (the source of the refactor items below).
- `recording` coerces silently: any value other than `"alc"` is treated as CotE.
- `choir` and `bar` accept out-of-range numbers with no bounds check.

## 4. Test coverage

`packages/pwa/src/test/url.test.ts` covers `parseURLSearch`, and was extended in #241 to assert the recording-keyed default initial bar (`1 - intro_beats[r] / 4`) and the explicit `?bar=` override (including `?bar=0`). The input-validation edge cases in the refactor items below are not yet covered.

## 5. Call frequency

Called once, at application startup, to seed the initial state from the page URL. It is not on any hot path.

## 6. Refactor items

1. **`recording` else-branch silently coerces unknown values to CotE.** Any value that is not `"alc"` falls through to `r = 1` (CotE) with no log or validation, so a typo, the wrong case, or an empty value silently selects the wrong recording. Candidate fix: a tight `alc`/`cote` allowlist with a defined behaviour for an unmatched value. Surfaced (not introduced) at the #241 Vera gate, out of scope for #241.

2. **`choir` accepts any non-NaN number with no range check.** The `choir` branch accepts any value for which `Number(val)` is not `NaN`, unlike the adjacent `part` branch which guards `n >= 0 && n < config.parts.length`. So `?choir=99` or `?choir=-1` passes through and can index out of `config.choirs[r]` downstream. Candidate fix: mirror the `part` branch's range guard. Surfaced at the #241 Vera gate, out of scope for #241.

3. **`?bar=` override is unbounded.** The explicit `?bar=` value is accepted verbatim once it parses as a number, so `?bar=-500` or `?bar=99999` flows through unchecked. Candidate fix: clamp the override to the valid bar range. Surfaced at the #241 Vera gate, out of scope for #241.

## 7. Investigation items

None identified.

## 8. Already tracked

- [#241](https://github.com/wainwmr/spem-player/issues/241) — (closed — completed) Use the requested recording's intro_beats for the initial bar. Fixed in PR [#576](https://github.com/wainwmr/spem-player/pull/576): `parseURLSearch` now keys the default initial bar off the *parsed* recording `r` (`1 - intro_beats[r] / 4`) after the parameter loop, with a `barParam` sentinel so an explicit `?bar=` (including `0`) overrides; the dead pre-loop `recording` local was removed.
