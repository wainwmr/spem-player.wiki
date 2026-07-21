- **Generated:** 2026-07-20 05:20 UTC
- **Updated:** 2026-07-20 05:20 UTC
- **Commit:** `fe3de7a`
- **Target file hash:** 4982f69d3f546472945823770662aaf25604edb77ca32efc545152806cb278ee
- **Reviewers:** spawned: spem-domain (2026-07-20, CLAUDE), no findings at threshold, 4 below
- **Scope:** packages/scores/test/postprocessSvgDedup.test.ts

## Summary

- Defects: 0
- Tech Debt: 5
- Investigations: 0
- False Positives: 0
- Known / Yeah-We-Know: 0
- Bugs filed: 0
- Tech debt filed: 1
- Audited: 2026-07-20
- bh1 hunt: 2026-07-20 (CLAUDE), first hunt, never previously audited. 1 finding by
  mutation probe (TD1), 4 below-threshold from spem-domain (TD2-TD5). Cold gate
  (`smell-weigher`, DV3) returned `qualifying-but-ride-along` on TD1; after the
  2026-07-21 rule repair the re-run gate returned `ticketable`, so 1 filed (#876).

## File-level summary

Eight vitest cases over `deduplicatePaths`
(`packages/scores/build/postprocessSvg.mjs:115`), the build-time pass that rewrites
repeated `<path>` shapes into one `<defs>` entry plus `<use href="#spem-path-N">`
references, preserving each occurrence's `transform`. Three fixtures: a
duplicate-paths case, an attribute-collision case, and a no-duplicates case.

The tests are clear, fast, and free of mocking: they parse real SVG through
`@xmldom/xmldom` and assert on the resulting DOM. The gap is not in how they are
written but in what they feed the function.

## Code character

Declarative and readable. Each case parses a fixture, calls the function once, and
asserts one property, so a failure names its own cause. No shared mutable state
between cases (each re-parses), so ordering cannot matter. The `parseSvg` helper is
the only indirection.

## Markers and attack vectors

No markers (`TODO`/`FIXME`/`HACK`/`XXX`): preflight reports 0. Churn is minimal:
0 commits in 30 days, 3 in total, last author Mark Wainwright. No open board
ticket or Workbench item references the file.

Attack vectors exercised this hunt:

1. **Fixture adequacy** (productive, see TD1): does each fixture actually reach
   the branches the assertions claim to guard?
2. **Mutation**: with the behaviour deliberately broken, does the suite go red?
3. **Consumer drift** (cleared): does replacing `<path>` with `<use>` change what
   `MusicScore.getBars()` or `#updatePartHighlight` see?
4. **SVG2 `href` without `xlink:href`** (cleared): a documented, deliberate choice
   on the architecture page, and the SVGs are only ever consumed via a `?raw`
   import into `innerHTML`, never as a standalone image.

## Test coverage

This file IS the coverage for `deduplicatePaths`, so the question is what it
leaves unguarded rather than what percentage it reaches.

Guarded: defs creation, one def per unique shape, `use` substitution, href-to-def
reference, transform preservation, untouched unique paths, attribute-collision
skip, and the no-duplicates no-op.

Unguarded, and demonstrated by mutation (TD1): the per-group id increment. Every
fixture holds at most one duplicated shape, so `i` never leaves 0.

Whole-package check: with the increment removed, all 13 test files and 124 tests
in `@spem/scores` passed. The gap is repository-wide, not merely file-local.

## Call frequency

Build-time only, via `packages/scores/build/buildScores.mjs` (`npm run build:scores`),
once per `.ly` file per notation. The output is consumed at runtime by
`MusicScore.ts`, which imports the SVG `?raw` and injects it as `innerHTML`. So the
function runs rarely but its output is read by every user on every score view.

## Defects

None. `deduplicatePaths` is correct as written. The `spem-domain` reviewer verified
this empirically over all 16 shipped Hugh Keyte SVGs: exactly one `<defs>` per file,
ids contiguous `spem-path-0..N-1`, zero duplicate def ids, zero dangling
`<use href>`, zero unused defs. Second-pass idempotency also holds, because on
re-processing every def path has a unique `d`, so no group reaches size 2.

## Tech Debt

### TD1: the suite cannot fail when the per-group id increment breaks (maint)

**Status:** ticket filed,
[#876](https://github.com/wainwmr/spem-player/issues/876).

Every fixture contains at most one duplicated shape, so the increment at
`postprocessSvg.mjs:179` is never exercised, and `i` is always 0.

Mutation evidence, 2026-07-20 against `fe3de7a`. Control on a two-group SVG gave
ids `['spem-path-0','spem-path-1']` with uses split correctly between them. With
`i++` commented out, ids became `['spem-path-0','spem-path-0']` and all four `<use>`
elements resolved to `#spem-path-0`, so the second group's glyphs render as the
first group's shape. Against that corrupt build the file passed 8/8 and the package
suite passed 124/124. Source restored with `git checkout HEAD --`, tree verified
clean.

Fix shape: one fixture with two distinct duplicated shapes, asserting that the def
ids are distinct AND that each `<use>` href matches the id of the def carrying its
own `d`, so a mis-mapped `<use>` fails too and not only a collision.

Cold gate (`smell-weigher`, DV3, 2026-07-20): `qualifying-but-ride-along`,
resting on the pre-repair "trivial change" gloss and an area-weighting that
missed the Q7 test clause. Andrew ruled both readings wrong (2026-07-21); the
rule texts were repaired, and the re-run cold gate returned `ticketable`
(app-weighted) while a negligible negative control held at `rr-only`. Filed as
[#876](https://github.com/wainwmr/spem-player/issues/876).

### TD2: id namespace is document-global, the counter is file-local (maint)

**Status:** active, rr-only. Source: spem-domain, below threshold, confidence 25.

`let i = 0` resets per document, so `spem-path-6` names 16 different shapes across
the 16 files (verified). `<use href="#...">` resolves document-wide by first-in-
document-order, so two scores in one document would render the second score's
glyphs as the first's.

Not reachable today: `packages/pwa/index.html:374` holds exactly one
`<music-score>` and none is created dynamically. The one existing second copy, the
`#createClefOverlay` clone, clones the *same* SVG, so its duplicate ids resolve to
identical shapes.

**Decay condition:** any feature mounting a second score (side-by-side choirs, a
compare view) turns this into silent wrong-glyph output with no error. Cheap guard:
seed the id prefix from the filename. This is the same invariant TD1 guards,
approached from the other end, so the two should be fixed together if either is.

### TD3: a source `id` on a path would clobber the def id (maint)

**Status:** active, rr-only. Source: spem-domain, below threshold, confidence 20.

`nonTransformAttrs` excludes only `d` and `transform`, and the attribute copy runs
*after* `defPath.setAttribute("id", defId)`, so a source `id` would overwrite the
def id and every `<use>` for that group would dangle, making the glyph vanish
wherever it occurs.

Doubly closed today: the corpus carries no non-`spem-path` ids, and grouping would
require the duplicates to share the same `id`, which is already-invalid markup.
Hardening: exclude `id` in `nonTransformAttrs`, or set the def id last.

### TD4: the clef-overlay clone keeps its `<defs>` (simp)

**Status:** active, rr-only. Source: spem-domain, below threshold, confidence 15.

`MusicScore.ts:543-546` strips several ids from the overlay clone but leaves
`<defs>`, injecting 23-28 duplicate ids per score. Harmless while the contents are
identical, but it is the mechanism that would mask TD2's breakage from a casual
reviewer.

### TD5: `#createClefOverlay` never removes the previous overlay (maint)

**Status:** active, rr-only. **Outside this target's file**, recorded here because
this hunt surfaced it; it belongs to `MusicScore.ts`. Source: spem-domain,
confidence 20.

When `#loadSvg()` returns null the `innerHTML` reset at `MusicScore.ts:280` is
skipped, so `#loadScore` appends a second overlay while the first remains and
`this.clefOverlay` drops its reference. Trigger: a failed score import (offline, a
missing choir file). Not visible, because `.score-clef-overlay` is opaque, but it
leaks a full SVG clone per failed load.

Disposition: carried to the `MusicScore.ts` report at its next hunt rather than
actioned here, since editing `MusicScore.ts` is outside this per-file target.

## Investigations

None.

## Known

None.
