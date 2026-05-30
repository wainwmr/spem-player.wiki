- **Generated:** 2026-05-20 10:50 local time
- **Updated:** 2026-05-25 08:15 local time
- **Commit:** `2bfcfdf`
- **Scope:** All `.ly` files in `src/lilypond/` (Hugh Keyte and OUP editions)

## Summary

- Refactor items: 12
- Investigation items: 5
- Bugs filed: 2
- Audited: 2026-05-25

## Group-level summary

The Spem Player repository contains 41 LilyPond source files organised into two independent editions (Hugh Keyte and OUP), each with two notation variants (early and modern). Only the Hugh Keyte edition is consumed by the application. The OUP edition is present in full — source files, generated SVG scores, and lyrics — but is never built by default, never parsed by the Ohm grammar, and never loaded by the UI.

The Hugh Keyte edition is actively maintained (last modified May 2026) and drives both the audio-sync canvas (`music-canvas` via `lily.ts`) and the rendered scores (`music-score` via generated SVGs). The OUP edition was last modified April 2024 and has drifted from Hugh Keyte in several layout and notational choices.

## File inventory

**Hugh Keyte edition (`src/lilypond/Hugh Keyte/`)**

- `spem.ly` (67 707 bytes, UTF-8, last modified 2025-09-24) — Main source file containing all note data for all choirs and parts. Consumed by `src/ts/lily.ts` via Vite raw import. Defines variables as `notesIASoprano`, `notesIAAlto`, etc.
- `spem words.ly` (58 532 bytes, UTF-8, last modified 2025-09-24) — Lyrics data. Included by part files.
- `basic.ly` (678 bytes, UTF-8, last modified 2025-09-24) — Shared macros (`leadMark`, `ficta`, `emphasize`, `normal`). Included by `spem.ly`.
- `early/Choir I A.ly` through `early/Choir IV B.ly` (8 files, ~1 200 bytes each, UTF-8, last modified 2025-09-22 to 2025-09-24) — Score rendering files for mensural notation. Include `layout.ly`, `../spem.ly`, and `../spem words.ly`. Built by `build/buildScores.mjs`.
- `modern/Choir I A.ly` through `modern/Choir IV B.ly` (8 files, ~1 300 bytes each, UTF-8, last modified 2025-09-22 to 2025-09-24) — Score rendering files for modern notation. Same include structure as early variants.
- `early/layout.ly` (1 747 bytes, UTF-8, last modified 2025-09-24) — Mensural notation layout overrides (`petrucci` note heads, mensural rests, hidden barlines, larger accidentals).
- `modern/layout.ly` (748 bytes, UTF-8, last modified 2025-09-22) — Modern notation layout overrides (`Completion_heads_engraver`, `shiftFirstNote` definition).

**OUP edition (`src/lilypond/OUP/`)**

- `spem.ly` (65 640 bytes, UTF-8, last modified 2024-04-29 or earlier) — Main source file. Defines variables as `notesISoprano`, `notesIAlto`, etc. (no letter suffix). Self-contained (defines `ficta` inline, does not include `basic.ly`). Never consumed by the application.
- `spem words.ly` (56 773 bytes, UTF-8, last modified 2024-04-29 or earlier) — Lyrics data. Never consumed.
- `early/Choir 1.ly` through `early/Choir 8.ly` (8 files, ~1 100 bytes each, UTF-8, last modified 2024-04-29 or earlier) — Score rendering files for mensural notation.
- `modern/Choir 1.ly` through `modern/Choir 8.ly` (8 files, ~1 300 bytes each, UTF-8, last modified 2024-04-29 or earlier) — Score rendering files for modern notation.
- `early/layout.ly` (1 439 bytes, UTF-8, last modified 2024-04-29 or earlier) — Mensural layout overrides. Similar to HK early layout but without `shiftFirstNote` definition.
- `modern/layout.ly` (604 bytes, UTF-8, last modified 2024-04-29 or earlier) — Modern layout overrides. Lacks `shiftFirstNote` definition and `pointAndClickOn`.

## Static errors

- No static errors identified. All 41 files are valid UTF-8 without BOM. `lilypond --svg` has not been run during this audit, but the presence of successfully generated SVGs in `src/scores/` for both editions suggests the source files are syntactically valid.

## Cross-file inconsistencies

### Variable naming divergence

Hugh Keyte and OUP use incompatible variable naming conventions for the same musical content:

- HK: `notesIASoprano`, `notesIBSoprano`, `notesIIASoprano`, etc. (choir number as Roman numeral + letter suffix)
- OUP: `notesISoprano`, `notesIISoprano`, etc. (choir number as Roman numeral only)

This means the two editions cannot be interchanged without modifying either the source files or the consumption code in `lily.ts` (which hard-codes the HK naming pattern in its `key` construction: `"notes" + choir.replace(/ /g, "") + part`).

### Clef divergence in modern notation

Hugh Keyte modern uses `treble_8` for both tenor and baritone parts. OUP modern uses `treble_8` for tenor but `bass` for baritone. If OUP modern were ever rendered and displayed, the baritone part would appear in bass clef instead of octave-down treble clef, changing the visual presentation for singers.

### `pointAndClickOn` vs `pointAndClickOff`

Hugh Keyte layout files (both early and modern) use `\pointAndClickOn`, which embeds clickable anchor elements in the generated SVG. OUP layout files (both early and modern) use `\pointAndClickOff`, which suppresses these anchors. The `build/postprocessSvg.mjs` script relies on point-and-click anchors to determine voice part boundaries and inject `data-part` attributes. If OUP SVGs were ever post-processed, part annotation would fail silently because no anchors exist to parse.

### `shiftFirstNote` usage divergence

Hugh Keyte defines `shiftFirstNote` in both early and modern layout files. It is used consistently in all 8 early choir files (5 occurrences per file, one per voice part). However, in the modern notation files, only `Choir I A.ly` contains `\shiftFirstNote` (5 occurrences); the other 7 modern choir files (`Choir I B.ly` through `Choir IV B.ly`) omit it entirely. This means the first note in each voice part collides with the clef symbol in 7 of 8 modern scores.

Additionally, `Hugh Keyte/early/Choir II B.ly` contains 6 `shiftFirstNote` occurrences instead of 5, suggesting a copy-paste error.

OUP does not define `shiftFirstNote` and never uses it.

### `Completion_heads_engraver` duplication in modern files

In Hugh Keyte modern, `\remove Note_heads_engraver` and `\consists Completion_heads_engraver` appear in both `modern/layout.ly` and every modern choir file's `\score` block. In early files, these overrides appear only in `layout.ly`. This duplication violates the single-source principle and creates a maintenance hazard if the two sources diverge.

### `time 4/2` duplication in modern files

Similarly, `\time 4/2` appears in both `modern/layout.ly` (inside the `\Score` context) and in each modern choir file's `\score` block. Early files set `\time 4/2` only in `layout.ly`.

### `Ambitus_engraver` only in OUP modern

OUP modern layout includes `\consists Ambitus_engraver`, which adds a pitch-range indicator (ambitus) to each staff. Hugh Keyte modern does not use this engraver. The ambitus elements would appear in OUP-generated SVGs as additional graphical primitives that the UI does not expect or handle.

### `leadMark` only in Hugh Keyte

Hugh Keyte `spem.ly` includes `basic.ly`, which defines `\leadMark` — a visual marker for lead entries. It appears 88 times in the Hugh Keyte score. OUP does not define or use `leadMark`. The visual distinction between lead and non-lead entries is therefore present only in Hugh Keyte scores.

### Modern layout identity (previous finding, still current)

`src/lilypond/Hugh Keyte/modern/layout.ly` and `src/lilypond/OUP/modern/layout.ly` were byte-identical in the 2025-05-10 audit. They have since diverged: OUP modern is now 604 bytes vs Hugh Keyte modern at 748 bytes. The difference is that Hugh Keyte added `shiftFirstNote` definition and `pointAndClickOn` (present in both HK layouts), while OUP lacks both.

### Early layout drift

HK early layout (1 747 bytes) is larger than OUP early layout (1 439 bytes). The difference includes:

- HK defines `shiftFirstNote`; OUP does not
- HK adds overrides for `AccidentalSuggestion.font-size` and `AccidentalCautionary.font-size` (added in commit `327387b` on 2025-09-24)
- HK adds `\autoBeamOff` explicitly in the `\Score` context; OUP also has it but the surrounding context differs slightly

### `basic.ly` inclusion

HK `spem.ly` includes `basic.ly`, which defines `ficta`, `emphasize`, `normal`, and `leadMark`. OUP `spem.ly` defines `ficta` inline and does not use `leadMark`, `emphasize`, or `normal` at all. The OUP edition is therefore self-contained, while the HK edition depends on an external file for some of its macros.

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

1. **Consolidate modern layout.** Since HK and OUP `modern/layout.ly` are no longer byte-identical, the previous recommendation to consolidate is moot. Instead, document the differences (`shiftFirstNote`, `pointAndClickOn`, `Ambitus_engraver`) in a comment at the top of each layout file.

2. **Document edition naming.** The difference between HK (`notesIA...`) and OUP (`notesI...`) variable naming should be documented in `AGENTS.md` or a README so that future editors understand why the editions are not interchangeable.

3. **Sync OUP early layout with HK.** If OUP is retained, its early layout should receive the same `AccidentalSuggestion` and `AccidentalCautionary` font-size overrides that HK received in September 2025, to ensure visual parity.

4. **Align OUP modern baritone clef with Hugh Keyte.** OUP modern uses `bass` for baritone where Hugh Keyte uses `treble_8`. For consistency and singer familiarity, OUP should use `treble_8`.

5. **Add `shiftFirstNote` to OUP layout files or remove from HK.** The `shiftFirstNote` macro is defined and used in Hugh Keyte but absent from OUP. Either add it to OUP for parity, or document why OUP does not need it.

6. **Document `pointAndClickOn` / `pointAndClickOff` rationale.** Hugh Keyte enables point-and-click anchors (needed by postprocessSvg.mjs); OUP disables them. Document this dependency so that future editors understand that enabling OUP in the UI requires either switching OUP to `pointAndClickOn` or rewriting the post-processor.

7. **Decide on `Ambitus_engraver`.** OUP modern includes it; Hugh Keyte does not. If ambitus indicators are desirable, add them to Hugh Keyte. If not, remove them from OUP to reduce SVG complexity.

8. **~~Add `lilypond` version check to build script.~~** Addressed by Ticket #94. `build/buildScores.mjs` now calls `checkLilypond()` which runs `lilypond --version` and exits with a clear error if LilyPond is absent.

9. **Standardise `basic.ly` usage.** Hugh Keyte includes `basic.ly`; OUP is self-contained. If both editions are retained, consider whether OUP should also include a shared macro file for consistency, or whether HK should inline its macros.

10. **Remove `Completion_heads_engraver` duplication from modern choir files.** The override is already present in `modern/layout.ly`; it should not also appear in each `Choir *.ly` file. Remove the duplicated `\remove Note_heads_engraver` / `\consists Completion_heads_engraver` blocks from the 8 modern choir files.

11. **Remove `\time 4/2` duplication from modern choir files.** The time signature is already set in `modern/layout.ly`; it should not also appear in each `Choir *.ly` file's `\score` block. Remove the duplicated `\time 4/2` from the 8 modern choir files.

12. **Fix `shiftFirstNote` count in `early/Choir II B.ly`.** This file contains 6 `\shiftFirstNote` occurrences instead of 5. Remove the extra occurrence to match all other early files.

## Investigation items

1. **OUP edition purpose.**
**Resolved 2026-05-27:** Refactor. The OUP edition is the original score set that existed before the Hugh Keyte edition was added. Commit `748704b` (2025-09-21) reorganised `src/lilypond/` by moving the existing flat files into `OUP/` and adding new `Hugh Keyte/` files. OUP is therefore dead code, not future work. Disposition (delete vs wire up) is tracked in board ticket [#193](https://github.com/wainwmr/spem-player/issues/193). No edition-switching UI tickets exist. Item [#56](https://github.com/wainwright1000/spem-tools/issues/56).

2. **Bar check count gap.**
**Resolved 2026-05-27:** False positive. The 37-marker difference is editorial annotation density, not structural divergence. When mapped correctly (HK IA→OUP I, IB→II, etc.), OUP has fewer `\barNumberCheck` verification markers but identical note durations and bar structure. The parser ignores `\barNumberCheck` entirely (`BarCheck` semantic action is empty). Item [#58](https://github.com/wainwright1000/spem-tools/issues/58).

3. **OUP SVG post-processing viability.**
If OUP were ever enabled in the UI, its SVGs would need post-processing for part annotation. However, OUP disables `pointAndClickOn`, so `postprocessSvg.mjs` would fail to identify part boundaries. Investigation needed: can the post-processor be adapted to work without point-and-click anchors (e.g., by Y-coordinate clustering), or must OUP switch to `pointAndClickOn`?
**Tracked:** Item [#173](https://github.com/wainwright1000/spem-tools/issues/173)
**Resolved 2026-05-21:** Not a bug — OUP is not consumed by the application, so the lack of point-and-click anchors causes no observable defect. If OUP is ever enabled, switching to `\pointAndClickOn` is the minimal fix; Y-coordinate clustering is feasible but unnecessary.
**Related:** Ticket [#300](https://github.com/wainwmr/spem-player/issues/300)

4. **OUP modern baritone clef.**
OUP modern uses `bass` clef for baritone where Hugh Keyte uses `treble_8`. Is this an intentional notational choice for the OUP edition, or should it be aligned with Hugh Keyte for singer consistency?
**Resolved 2026-05-30:** False positive. The clef difference is an intentional editorial choice between two distinct editions. OUP (original Oxford edition) and Hugh Keyte make different notational choices; both are valid. OUP is dead code (not consumed by the UI, per ticket #193), so there is no user-visible impact. Item [#235](https://github.com/wainwright1000/spem-tools/issues/235).

5. **OUP point-and-click anchor compatibility.**
OUP layout files use `\pointAndClickOff`, which suppresses the anchor elements that `postprocessSvg.mjs` relies on for voice-part annotation. If OUP is ever activated in the UI, enabling `\pointAndClickOn` is the minimal fix. Is there any reason OUP should remain off?
**Resolved 2026-05-30:** False positive. There is no compelling reason to keep `\pointAndClickOff`, but OUP is dead code (not consumed by the UI, per ticket #193), so the setting causes no observable defect. If OUP is ever wired up, switching to `\pointAndClickOn` would be part of the activation work (already noted in ticket #300). Item [#236](https://github.com/wainwright1000/spem-tools/issues/236).

## Already tracked

- [#89](https://github.com/wainwmr/spem-player/issues/89) — (closed — completed) "Visual effect for false relations" (In Progress). This touches on the `\ficta` markup and musica ficta accidentals, which are present in both editions.
- **[#94](https://github.com/wainwmr/spem-player/issues/94) — "build: generate SVG from lilypond as part of build process" (Done).** Replaced shell scripts with cross-platform Node.js build script, added lilypond version check, and removed tracked SVGs from git.
- **[#193](https://github.com/wainwmr/spem-player/issues/193) — "OUP edition is present but never consumed by application" (Todo).** Tracks the question of what to do with the orphaned OUP edition.
- **[#300](https://github.com/wainwmr/spem-player/issues/300) — "build: postprocessSvg.py hard-coded to Hugh Keyte, silently fails for OUP scores" (Todo).** The post-processor defaults to Hugh Keyte's `spem.ly` path and would not correctly handle OUP SVGs even if they were generated.
- **[#302](https://github.com/wainwmr/spem-player/issues/302) — "build: buildScores.mjs uses hardcoded python3, breaking on Windows" (In Progress).**
- **[#352](https://github.com/wainwmr/spem-player/issues/352) — "First note collides with clef in 7 of 8 modern scores" (In Progress).** `shiftFirstNote` is missing from 7 of 8 Hugh Keyte modern choir files, causing the first note of each part to collide with the clef. Fix implemented in PR #352. Item [#162](https://github.com/wainwright1000/spem-tools/issues/162).
- **[#353](https://github.com/wainwmr/spem-player/issues/353) — "buildScores.mjs ignores include file changes when deciding to rebuild SVGs" (Todo).** `needsRebuild()` only checks the individual `.ly` file's mtime, ignoring changes to shared includes (`layout.ly`, `spem.ly`, etc.).
- Item [#56](https://github.com/wainwright1000/spem-tools/issues/56) — (closed — completed) OUP edition purpose.
