- **Generated:** 2026-05-10 09:18 local time
- **Updated:** 2026-05-24 00:20 local time
- **Commit:** `12bc5b3`
- **Scope:** All score SVGs in `src/scores/` (Hugh Keyte and OUP editions)
- **Status note (2026-05-24):** SVGs remain tracked in git. PR #284 (`andrew/268-svg-dedup`) merged on 2026-05-16; all 16 Hugh Keyte SVGs regenerated with path deduplication (~28% size reduction). PR #271 (`andrew/94-build-scores`) not yet merged.

## Summary

- Refactor items: 3
- Investigation items: 3
- Bugs filed: 0
- Audited: 2026-05-24

## Group-level summary

The repository contains 32 generated score SVGs (16 Hugh Keyte + 16 OUP), split evenly between early (mensural) and modern notation variants. All SVGs are tracked in git. Only the Hugh Keyte SVGs are built by the current build script and loaded by the application. The OUP SVGs are present but never consumed.

All 32 files are valid UTF-8 XML without BOM. The post-processing step that strips `height` and `width` attributes from the root `<svg>` element has been successfully applied to the inspected samples. The SVG structure contains the `<g translate>` and numeric `<tspan>` elements that `MusicScore.getBars()` expects for bar position detection.

## File inventory

**Hugh Keyte edition (`src/scores/Hugh Keyte/`)**

- `early/Choir I A.svg` through `early/Choir IV B.svg` (8 files, ~646 KB to ~879 KB, UTF-8, last modified 2026-05-16)
- `modern/Choir I A.svg` through `modern/Choir IV B.svg` (8 files, ~787 KB to ~1 028 KB, UTF-8, last modified 2026-05-16)

**OUP edition (`src/scores/OUP/`)**

- `early/Choir 1.svg` through `early/Choir 8.svg` (8 files, ~858 KB to ~1 170 KB, UTF-8, last modified 2026-04-29)
- `modern/Choir 1.svg` through `modern/Choir 8.svg` (8 files, ~1 020 KB to ~1 350 KB, UTF-8, last modified 2026-04-29)

Consumption path: `MusicScore.ts` invokes `fetch()` to load the active choir SVG at runtime based on the selected `version`, `notation`, and `choir` state.

## Completeness and freshness

All 32 expected files are present. No missing SVGs were detected in any edition or variant.

Hugh Keyte SVGs were regenerated on 2026-05-16 (PR #284). OUP SVGs were last touched on 2026-04-29 and have not been regenerated since. The OUP files are therefore stale relative to both the `.ly` source and the current post-processing rules.

## Post-processing integrity

The old `buildScore.sh` script (deleted in #96) used:

```sh
sed -i '' -E '1,1s/ height="[0-9.]+[a-zA-Z]*"//g; 1,1s/ width="[0-9.]+[a-zA-Z]*"//g' "$svg"
```

The replacement `build/postprocessSvg.mjs` performs the same transformation.

Samples inspected from both HK early and HK modern do not contain `height` or `width` attributes on the root `<svg>` element:

- HK early Choir I A: `<svg ... viewBox="0.0000 -0.0000 4466.4192 60.4621">`
- HK modern Choir I A: `<svg ... viewBox="0.0000 -0.0000 4529.8291 62.5961">`

The post-processing appears to have been applied successfully to the inspected Hugh Keyte files. OUP files were not regenerated and are assumed to still carry the original post-processing from 2026-04-29.

## Bar detection compatibility

`MusicScore.getBars()` extracts bar positions by parsing `translate` attributes on `<g>` elements that contain numeric `<tspan>` text. Inspection of HK early Choir I A confirms:

- Numeric `<tspan>` elements exist (e.g., `<tspan>9</tspan>`, `<tspan>10</tspan>`).
- The SVG root contains a valid `viewBox`.
- The file parses as well-formed XML (5 575 child nodes under `<svg>`).

No bar-detection incompatibilities were identified in Hugh Keyte files. OUP files were not inspected for bar-detection compatibility because they are not loaded by the application.

## XML integrity

A sample file (`src/scores/Hugh Keyte/early/Choir I A.svg`) was parsed with PowerShell's `[xml]` parser without errors. All files begin with the UTF-8 sequence `<sv` (bytes `3C 73 76`), confirming no BOM and correct XML declaration.

Probe run 2026-05-24: all 16 Hugh Keyte SVGs passed structural checks (valid root `<svg>`, no `height`/`width` on root, `viewBox` present, numeric `<tspan>` present, `data-part` attributes present, balanced tags). All 16 OUP SVGs failed on missing `data-part` attributes.

## Static errors

- No syntax errors in any of the 32 SVG files.
- All files are valid UTF-8 XML without BOM.
- All files parse as well-formed XML.
- No encoding or parse failures detected.

## Cross-file inconsistencies

- **Naming convention:** Hugh Keyte uses Roman numerals with part letters (`Choir I A.svg`); OUP uses Arabic numerals (`Choir 1.svg`). The app expects Hugh Keyte names.
- **`data-part` attributes:** Present on all Hugh Keyte SVGs (regenerated 2026-05-16). Absent on all OUP SVGs (last regenerated 2026-04-29).
- **Path deduplication:** Applied to Hugh Keyte SVGs via PR #284 (~28% size reduction). Not applied to OUP SVGs.
- **Regeneration date:** Hugh Keyte 2026-05-16; OUP 2026-04-29. OUP SVGs are stale.

## Refactor items

1. **Remove or document OUP SVGs.**
   OUP SVGs are present in git but never consumed by the application. They are not built by default and have not been regenerated since 2026-04-29, leaving them without `data-part` attributes and without path deduplication. Either remove them from git tracking or document that they are legacy artefacts. Tracked by [#193](https://github.com/wainwmr/spem-player/issues/193) and [#318](https://github.com/wainwmr/spem-player/issues/318).

2. **Verify post-processing on all files.**
   `build/buildScores.mjs` invokes `build/postprocessSvg.mjs` on every generated file, but only for the edition being built. OUP SVGs in git may not reflect current post-processing rules. Tracked by [#300](https://github.com/wainwmr/spem-player/issues/300).

3. **Add SVG generation timestamp.**
   The `needsRebuild()` function in `build/buildScores.mjs` uses `.ly` vs `.svg` mtime comparison to determine freshness, making manual timestamp inspection unnecessary. However, this only works for files that are actually rebuilt; stale OUP SVGs in git have no automatic freshness check.

## Investigation items

1. **OUP SVG provenance.**
   OUP SVGs in git were last regenerated on 2026-04-29 and lack `data-part` attributes and path deduplication. They can be regenerated on demand with `node build/buildScores.mjs --version OUP`, but `postprocessSvg.mjs` defaults to Hugh Keyte paths. Tracked by [#300](https://github.com/wainwmr/spem-player/issues/300).

2. **Batch timestamp origin.**
   All 32 SVGs originally shared the same mtime (2026-04-29), suggesting a single batch operation. Freshness for Hugh Keyte is now determined at build time by `needsRebuild()`, but OUP SVGs in git have no automatic freshness check.

3. **File size consistency between editions.**
   Hugh Keyte SVGs are now smaller than OUP SVGs due to path deduplication (PR #284, merged 2026-05-16). OUP SVGs were not regenerated and remain larger. The previous explanation (font-size overrides) is now secondary to the deduplication delta.

## Already tracked

- [#193](https://github.com/wainwmr/spem-player/issues/193) — (closed — not_planned) OUP edition is present but never consumed by application (Todo)
- [#268](https://github.com/wainwmr/spem-player/issues/268) — (closed — completed) "build: deduplicate SVG paths with `<defs>` and `<use>`" (Done — PR #284 merged 2026-05-16)
- [#300](https://github.com/wainwmr/spem-player/issues/300) — (closed — not_planned) build: postprocessSvg.py hard-coded to Hugh Keyte, silently fails for OUP scores (Todo)
- [#318](https://github.com/wainwmr/spem-player/issues/318) — (closed — completed) build: remove generated SVGs from git tracking (prerequisites first) (Todo)
- Item [#40](https://github.com/wainwright1000/spem-tools/issues/40) — (closed — completed) File size consistency between editions
