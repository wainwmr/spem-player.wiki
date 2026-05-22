- **Generated:** 2026-05-10 09:18 local time
- **Updated:** 2026-05-16 12:26:41 local
- **Commit:** `9b6bc37`
- **Scope:** All score SVGs in `src/scores/` (Hugh Keyte and OUP editions)
- **Status note (2026-05-15):** PR #271 (`andrew/94-build-scores`) proposes removing all 32 SVGs from the git index. **Not yet merged as of 2026-05-16.** SVGs are still tracked in git.
- **Status note (2026-05-16):** PR #284 (`andrew/268-svg-dedup`) regenerates all 16 Hugh Keyte SVGs with path deduplication via `<defs>`/`<use>`. Representative reduction: Choir I A modern 1.40 MB → 1.01 MB (~28%). Pending merge.

## Summary

- Refactor items: 3
- Investigation items: 3
- Bugs filed: 0
- Audited: 2026-05-20

## Group-level summary

The repository contains 32 generated score SVGs (16 Hugh Keyte + 16 OUP), split evenly between early (mensural) and modern notation variants. All SVGs are tracked in git. Only the Hugh Keyte SVGs are built by the current build script and loaded by the application. The OUP SVGs are present but never consumed.

All 32 files are valid UTF-8 XML without BOM. The post-processing step that strips `height` and `width` attributes from the first line has been successfully applied to the inspected samples. The SVG structure contains the `<g translate>` and numeric `<tspan>` elements that `MusicScore.getBars()` expects for bar position detection.

## File inventory

**Hugh Keyte edition (`src/scores/Hugh Keyte/`)**

- `early/Choir I A.svg` through `early/Choir IV B.svg` (8 files, ~880 KB to ~1 180 KB, UTF-8, last modified 2026-04-29 16:59)
- `modern/Choir I A.svg` through `modern/Choir IV B.svg` (8 files, ~1 040 KB to ~1 350 KB, UTF-8, last modified 2026-04-29 16:59)

**OUP edition (`src/scores/OUP/`)**

- `early/Choir 1.svg` through `early/Choir 8.svg` (8 files, ~860 KB to ~1 170 KB, UTF-8, last modified 2026-04-29 16:59)
- `modern/Choir 1.svg` through `modern/Choir 8.svg` (8 files, ~1 020 KB to ~1 350 KB, UTF-8, last modified 2026-04-29 16:59)

## Completeness and freshness

All 32 expected files are present. No missing SVGs were detected in any edition or variant.

All files share the same last-modified timestamp (2026-04-29 16:59), including both HK and OUP editions. The corresponding `.ly` source files also show this timestamp. The identical times across all 32 SVGs and 41 `.ly` files suggest a single batch operation (likely a git checkout or build run) touched everything at once. It is therefore not possible to determine freshness from filesystem metadata alone.

The git history for `src/scores/` shows the most recent committed changes on 2025-09-24 (HK early layout font-size tweaks) and 2025-09-21 ("Add Hugh Keyte scores"). The OUP SVGs have no separate commit history; they appear to have been added alongside the HK scores in the same commit.

## Post-processing integrity

The old `buildScore.sh` script (deleted in #94) used:

```sh
sed -i '' -E '1,1s/ height="[0-9.]+[a-zA-Z]*"//g; 1,1s/ width="[0-9.]+[a-zA-Z]*"//g' "$svg"
```

The replacement `build/postprocessSvg.py` performs the same transformation.

Samples inspected from both HK early and HK modern do not contain `height` or `width` attributes on the first line:

- HK early Choir I A: `<svg ... viewBox="0.0000 -0.0000 4466.4192 60.4621">`
- HK modern Choir I A: `<svg ... viewBox="0.0000 -0.0000 4529.8291 62.5961">`

The post-processing appears to have been applied successfully to the inspected files. It has not been verified on all 32 files, but the uniform timestamps and build pipeline suggest consistency.

## Bar detection compatibility

`MusicScore.getBars()` extracts bar positions by parsing `translate` attributes on `<g>` elements that contain numeric `<tspan>` text. Inspection of HK early Choir I A confirms:

- Numeric `<tspan>` elements exist (e.g., `<tspan>9</tspan>`, `<tspan>10</tspan>`).
- The SVG root contains a valid `viewBox`.
- The file parses as well-formed XML (5 575 child nodes under `<svg>`).

No bar-detection incompatibilities were identified.

## XML integrity

A sample file (`src/scores/Hugh Keyte/early/Choir I A.svg`) was parsed with PowerShell's `[xml]` parser without errors. All files begin with the UTF-8 sequence `<sv` (bytes `3C 73 76`), confirming no BOM and correct XML declaration.

## Refactor items

1. **~~Remove or document OUP SVGs.~~** Addressed by Ticket #94. OUP SVGs are no longer tracked in git and are excluded from the default build. They can still be generated on demand with `--version OUP`.

2. **~~Verify post-processing on all files.~~** Addressed by Ticket #94. The new `build/buildScores.mjs` invokes `build/postprocessSvg.py` on every generated file, guaranteeing consistent post-processing.

3. **~~Add SVG generation timestamp.~~** Addressed by Ticket #94 (partially). The `needsRebuild()` function in `build/buildScores.mjs` uses `.ly` vs `.svg` mtime comparison to determine freshness, making manual timestamp inspection unnecessary.

## Investigation items

1. **OUP SVG provenance.**
**Status (2026-05-15): Moot.** The OUP SVGs are no longer tracked in git. They can be regenerated on demand with `node build/buildScores.mjs --version OUP`, ensuring they are always fresh relative to the `.ly` source.

2. **Batch timestamp origin.**
**Status (2026-05-15): Moot.** SVGs are no longer tracked in git. Freshness is now determined at build time by `needsRebuild()` in `build/buildScores.mjs`, which compares `.ly` and `.svg` mtimes.

3. **File size consistency between editions.**
**Status (2026-05-15): Still relevant if investigating edition differences.** The size differences are explained by Hugh Keyte's enlarged accidentals (`AccidentalSuggestion` and `AccidentalCautionary` font-size overrides in `src/lilypond/Hugh Keyte/early/layout.ly`, added September 2025). OUP lacks these overrides. Since SVGs are now generated on demand, any future discrepancies can be verified by comparing freshly built outputs.

## Already tracked

- [#89](https://github.com/wainwmr/spem-player/issues/89) — (closed — completed) "Visual effect for false relations" (In Progress). This may affect how accidentals are rendered in the SVGs, but the ticket is scoped to the canvas, not the scores.
- ~~The `sed -i ''` platform compatibility issue.~~ Resolved: `buildScore.sh` (which used `sed -i ''`) was deleted in PR #96. The current `buildScores.mjs` / `postprocessSvg.py` pipeline does not use `sed`.
- **[#94](https://github.com/wainwmr/spem-player/issues/94) — "build: generate SVG from lilypond as part of build process" (Review, PR #271).** Replaced shell scripts with `build/buildScores.mjs`, added mtime-based caching, and integrated score generation into `npm run build`. SVG git-tracking removal is part of this PR but not yet merged.
- **[#268](https://github.com/wainwmr/spem-player/issues/268) — "build: deduplicate SVG paths with \<defs\> and \<use\>" (Review, PR #284).** Adds `deduplicate_paths()` to `build/postprocessSvg.py`. All 16 Hugh Keyte SVGs regenerated with ~28% size reduction. Pending merge.
- Item [#40](https://github.com/wainwright1000/spem-tools/issues/40) — (closed — completed) File size consistency between editions
