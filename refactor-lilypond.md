- **Generated:** 2026-05-10 09:18 local time
- **Commit:** `9b6bc37`
- **Scope:** All `.ly` files in `src/lilypond/` (Hugh Keyte and OUP editions)

## Summary

- Refactor items: 4
- Investigation items: 4
- Bugs filed: 0
- Audited: 2026-05-20

## Group-level summary

The Spem Player repository contains 41 LilyPond source files organised into two independent editions (Hugh Keyte and OUP), each with two notation variants (early and modern). Only the Hugh Keyte edition is consumed by the application. The OUP edition is present in full — source files, generated SVG scores, and lyrics — but is never built, never parsed by the Ohm grammar, and never loaded by the UI. This makes the OUP corpus dead data.

The Hugh Keyte edition is actively maintained (last modified September 2025) and drives both the audio-sync canvas (`music-canvas` via `lily.ts`) and the rendered scores (`music-score` via generated SVGs). The build pipeline uses a Bash script with macOS-specific `sed` syntax, creating a platform compatibility risk.

## File inventory

**Hugh Keyte edition (`src/lilypond/Hugh Keyte/`)**

- `spem.ly` (67 707 bytes, UTF-8, last modified 2025-09-24) — Main source file containing all note data for all choirs and parts. Consumed by `src/ts/lily.ts` via Vite raw import. Defines variables as `notesIASoprano`, `notesIAAlto`, etc.
- `spem words.ly` (58 532 bytes, UTF-8, last modified 2025-09-24) — Lyrics data. Included by part files.
- `basic.ly` (678 bytes, UTF-8, last modified 2025-09-24) — Shared macros (`leadMark`, `ficta`, `emphasize`, `normal`). Included by `spem.ly`.
- `early/Choir I A.ly` through `early/Choir IV B.ly` (8 files, ~1 100 bytes each, UTF-8, last modified 2025-09-22 to 2025-09-24) — Score rendering files for mensural notation. Include `layout.ly`, `../spem.ly`, and `../spem words.ly`. Built by `build/buildScores.mjs` (replaced `build/buildAllScores.sh` in #94).
- `modern/Choir I A.ly` through `modern/Choir IV B.ly` (8 files, ~1 300 bytes each, UTF-8, last modified 2025-09-22 to 2025-09-24) — Score rendering files for modern notation. Same include structure as early variants.
- `early/layout.ly` (1 685 bytes, UTF-8, last modified 2025-09-24) — Mensural notation layout overrides (`petrucci` note heads, mensural rests, hidden barlines, larger accidentals).
- `modern/layout.ly` (639 bytes, UTF-8, last modified 2025-09-22) — Modern notation layout overrides (`Ambitus_engraver`, `Completion_heads_engraver`).

**OUP edition (`src/lilypond/OUP/`)**

- `spem.ly` (65 640 bytes, UTF-8, last modified 2024-04-29 or earlier) — Main source file. Defines variables as `notesISoprano`, `notesIAlto`, etc. (no letter suffix). Self-contained (defines `ficta` inline, does not include `basic.ly`). Never consumed by the application.
- `spem words.ly` (56 773 bytes, UTF-8, last modified 2024-04-29 or earlier) — Lyrics data. Never consumed.
- `early/Choir 1.ly` through `early/Choir 8.ly` (8 files, ~1 100 bytes each, UTF-8, last modified 2024-04-29 or earlier) — Score rendering files for mensural notation. Never built by the build pipeline.
- `modern/Choir 1.ly` through `modern/Choir 8.ly` (8 files, ~1 300 bytes each, UTF-8, last modified 2024-04-29 or earlier) — Score rendering files for modern notation. Never built.
- `early/layout.ly` (1 498 bytes, UTF-8, last modified 2024-04-29 or earlier) — Mensural layout overrides. Similar to HK early layout but without the enlarged `AccidentalSuggestion` and `AccidentalCautionary` overrides added in HK.
- `modern/layout.ly` (639 bytes, UTF-8, last modified 2024-04-29 or earlier) — Modern layout overrides. **Byte-identical to Hugh Keyte `modern/layout.ly`.**

## Static errors

None identified. All 41 files are valid UTF-8 without BOM. `lilypond --svg` has not been run during this audit, but the presence of successfully generated SVGs in `src/scores/` for both editions suggests the source files are syntactically valid.

## Cross-file inconsistencies

### Variable naming divergence

Hugh Keyte and OUP use incompatible variable naming conventions for the same musical content:

- HK: `notesIASoprano`, `notesIBSoprano`, `notesIIASoprano`, etc. (choir number as Roman numeral + letter suffix)
- OUP: `notesISoprano`, `notesIISoprano`, etc. (choir number as Roman numeral only)

This means the two editions cannot be interchanged without modifying either the source files or the consumption code in `lily.ts` (which hard-codes the HK naming pattern in its `key` construction: `"notes" + choir.replace(/ /g, "") + part`).

### Modern layout identity

`src/lilypond/Hugh Keyte/modern/layout.ly` and `src/lilypond/OUP/modern/layout.ly` are byte-identical (639 bytes). This suggests one was copied from the other, or both were generated from a common template. If the layout ever needs to change, the duplication creates a maintenance risk.

### Early layout drift

HK early layout (1 685 bytes) is larger than OUP early layout (1 498 bytes). The difference is that HK adds overrides for `AccidentalSuggestion.font-size` and `AccidentalCautionary.font-size` (added in commit `327387b` on 2025-09-24). OUP early layout lacks these overrides, so if OUP were ever rendered, its cautionary and ficta accidentals would appear at the default size.

### `basic.ly` inclusion

HK `spem.ly` includes `basic.ly`, which defines `icta`, `
ormal`, `icta`, and `leadMark`. OUP `spem.ly` defines `icta` inline and does not use `leadMark` or `emphasize/normal` at all. The OUP edition is therefore self-contained, while the HK edition depends on an external file for some of its macros.

### Bar check count difference

HK `spem.ly` contains 366 `\barNumberCheck` markers. OUP `spem.ly` contains 329. Both editions represent the same 140-bar piece, so the difference indicates a divergence in editorial practice (how frequently bar numbers are explicitly asserted) rather than a missing-bar bug. However, the discrepancy is large enough to warrant verification that both editions span the full 140 bars.

## Ohm grammar compatibility

The application parser (`src/ts/lily.ts`) consumes only `Hugh Keyte/spem.ly`. It does not parse part files or OUP source. The Ohm grammar (`src/ohmjs/ly-grammar.ohm`) supports a strict subset of LilyPond:

- Notes, rests, barlines, bar checks, comments, and generic `\command` tokens
- Durations: `\longa`, `\breve`, `1`, `2`, `4`, `8`, `16`, `32`, `64` with dots and multipliers
- Octave modifiers: `'` and `,`
- Accidentals: `is` and `es`
- Expressions attached to notes: `^`, `_`, and `\letter+`

**Constructs that are safely ignored by the parser:**

- `\ficta` — parsed as a generic `command` with no semantic action
- `\leadMark` — parsed as an `expression` attached to a note, ignored
- `\barNumberCheck #NN` — parsed as `BarCheck`, ignored
- `% tie comments` — treated as whitespace

**Constructs that could cause parse failures if present:**

- The grammar does not support `"quoted strings"` inside music (only in `\include`). If a note name or expression contained a quote, parsing would fail.
- The grammar does not support chord syntax (`<c e g>`). Chords are not used in `spem.ly`.
- The grammar does not support `\relative` with an explicit starting pitch other than a single note (`\relative c` works; `\relative c'` works; complex pitch expressions would not).

**Assessment:** The current `spem.ly` content is fully compatible with the Ohm grammar. No parse failures are expected.

## Bar count and structural integrity

All expected part files are present:

- Hugh Keyte: 8 early + 8 modern = 16 part files (Choir I A through Choir IV B)
- OUP: 8 early + 8 modern = 16 part files (Choir 1 through Choir 8)

No missing files were detected in any variant. A full bar-by-bar count was not performed, but the presence of `\barNumberCheck` markers at bars 15, 26, 66, 85, 93, and 121 in HK `spem.ly` suggests the piece is structurally complete.

## Refactor items

1. **Consolidate modern layout.** Since HK and OUP `modern/layout.ly` are identical, consider maintaining a single shared file or symlinking one to the other. If upstream prefers duplication, document the relationship in a comment.

2. **Document edition naming.** The difference between HK (`notesIA...`) and OUP (`notesI...`) variable naming should be documented in `AGENTS.md` or a README so that future editors understand why the editions are not interchangeable.

3. **Sync OUP early layout with HK.** If OUP is retained, its early layout should receive the same `AccidentalSuggestion` and `AccidentalCautionary` font-size overrides that HK received in September 2025, to ensure visual parity.

4. **~~Add `lilypond` version check to build script.~~** Addressed by Ticket #94. `build/buildScores.mjs` now calls `checkLilypond()` which runs `lilypond --version` and exits with a clear error if LilyPond is absent.

## Investigation items

1. **OUP edition purpose.**
**Investigation document:** `scripts/investigations/lilypond-oup-edition-purpose.md` (status: unprocessed) The OUP edition occupies 20 source files, 16 generated SVGs, and 1 lyric file (37 files total, ~220 KB), yet it is never built, parsed, or loaded. Was it intended as a future feature? Should it be deleted, or should the UI be extended to support edition switching? Investigation needed: check GitHub issues and project board for edition-switching tickets.

2. **OUP SVG provenance.**
**Status (2026-05-15): Moot.** OUP SVGs are no longer tracked in git. They can be regenerated on demand with `node build/buildScores.mjs --version OUP`.

3. **Bar check count gap.**
**Investigation document:** `scripts/investigations/lilypond-bar-check-count-gap.md` (status: unprocessed) HK has 366 `\barNumberCheck` markers; OUP has 329. A 37-marker difference is large. Investigation needed: does OUP skip bar checks in some sections, or does HK add redundant checks? A programmatic count of actual barlines (`|` and `\bar`) in both files would clarify.

4. **`sed -i ''` cross-platform behaviour.**
**Status (2026-05-15): Resolved by Ticket #94.** The shell scripts (`buildScore.sh`, `buildAllScores.sh`) have been replaced by the cross-platform Node.js script `build/buildScores.mjs`, which delegates post-processing to `build/postprocessSvg.py`. The macOS-specific `sed` step is no longer used.

## Already tracked

- [#89](https://github.com/wainwmr/spem-player/issues/89) — (closed — completed) "Visual effect for false relations" (In Progress). This touches on the `\ficta` markup and musica ficta accidentals, which are present in both editions.
- The `sed -i ''` macOS-specific syntax is documented as a known issue in `AGENTS.md` under "Build scripts". **Resolved by [#94](https://github.com/wainwmr/spem-player/issues/94).**
- **[#94](https://github.com/wainwmr/spem-player/issues/94) — "build: generate SVG from lilypond as part of build process" (Review, PR #271).** Replaced shell scripts with cross-platform Node.js build script, added lilypond version check, and removed tracked SVGs from git.
- Item [#56](https://github.com/wainwright1000/spem-tools/issues/56) — (Todo) OUP edition purpose.
