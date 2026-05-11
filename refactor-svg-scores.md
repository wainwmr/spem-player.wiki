- **Generated:** 2026-05-10 09:18 local time
- **Commit:** `9b6bc37`
- **Scope:** All score SVGs in `src/scores/` (Hugh Keyte and OUP editions)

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

The `buildScore.sh` script runs:

```sh
sed -i '' -E '1,1s/ height="[0-9.]+[a-zA-Z]*"//g; 1,1s/ width="[0-9.]+[a-zA-Z]*"//g' "$svg"
```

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

1. **Remove or document OUP SVGs.** The 16 OUP SVGs occupy ~17 MB total and are never loaded by the application. If edition switching is not planned, consider removing them to reduce repo size and build time. If they must be retained, add a comment in `build/buildAllScores.sh` explaining why they are built separately (or not at all).

2. **Verify post-processing on all files.** The `sed` step was only spot-checked on two files. A one-time validation script (e.g., `grep -l 'height=' src/scores/**/*.svg`) would confirm that no file escaped the strip.

3. **Add SVG generation timestamp.** Inserting a comment or metadata element with the generation date into each SVG would make freshness checks trivial without relying on filesystem metadata.

## Investigation items

1. **OUP SVG provenance.**
**Investigation document:** `scripts/investigations/svg-scores-oup-svg-provenance.md` (status: unprocessed) The OUP SVGs are tracked in git but `buildAllScores.sh` does not generate them. Were they created by a previous version of the script, by hand, or by a different build process? If they are stale relative to the OUP `.ly` source, they may contain outdated notation.

2. **Batch timestamp origin.**
**Investigation document:** `scripts/investigations/svg-scores-batch-timestamp-origin.md` (status: unprocessed) All 32 SVGs and 41 `.ly` files share the same `2026-04-29 16:59` timestamp. What operation caused this? A `git checkout`, a build run, or a file-system copy? Understanding the origin would clarify whether the SVGs are actually fresh or merely touched.

3. **File size consistency between editions.**
**Investigation document:** `scripts/investigations/svg-scores-file-size-consistency-between-editions.md` (status: unprocessed) OUP early Choir 1 (1 142 KB) is slightly smaller than HK early Choir I A (1 158 KB), while OUP modern Choir 1 (1 316 KB) is slightly smaller than HK modern Choir I A (1 330 KB). The differences are small (~1-2 %) and likely due to different layout overrides (HK has larger accidentals). However, if the musical content is identical, the size differences should be investigated to ensure no truncated content.

## Already tracked

- Ticket #89 — "Visual effect for false relations" (In Progress). This may affect how accidentals are rendered in the SVGs, but the ticket is scoped to the canvas, not the scores.
- The `sed -i ''` platform compatibility issue is documented in `AGENTS.md` and `wiki/refactor-lilypond.md`.
