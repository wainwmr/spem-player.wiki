# ARCH-ATTIC — deep storage under ARCH

The attic holds what we rarely need but will not throw away: the rationale,
history, and worked evidence behind settled choices, fetched on demand.
Archie's estate, like `ARCH.md` itself.

**This file is the index.** Short entries live in it; long ones live as files in
`tests-local/attic/` and are listed below. `ARCH.md` points here, so the pointer
into the attic is one address and does not move as the attic grows.

Rules:

- **Nothing here is an operating instruction.** A rule an agent must follow
  lives in `AGENTS-LOCAL.md`, Eric, or a method; `ARCH.md` holds the system
  map; the attic holds the *why* behind settled choices when that why is too
  long for ARCH.
- **No method loads this file.** Reach an entry by pointer from `ARCH.md` (or
  a method's own reference) and read only the entry you came for.
- **One dated entry per settled thing.** An entry that becomes load-bearing
  moves out, to ARCH or a rule home; an entry proven dead is deleted, not
  kept.

## The entry test (2026-07-13, Andrew)

The attic is **not a graveyard**. It is detailed architecture reference that does
not need to be held in context, which is what lets `ARCH.md` stay short enough to
hold. Dead things are deleted, not stored. So admission does not turn on whether
a thing is finished. It turns on three questions:

- **Still true?** If it is wrong, delete it. The attic refuses dead things.
- **Not an operating instruction?** A rule an agent must *follow* belongs in
  `AGENTS-LOCAL.md`, Eric, or a method.
- **Settled?** An in-flight draft is temp work, not architecture. It stays out
  until its build lands.

**Move it intact; do not distil.** Detail is the point. The knip entry below is
short because that *why* was only worth a few lines, not because the attic
demands brevity. A long design rationale costs nothing when nobody carries it.

**Sweep the pointers when you move a file.** A moved entry whose old path is
still cited reads as a broken reference to the next agent (`AGENTS-LOCAL.md`
§ Workspace coordination, the doc-sweep rule).

## Entries

- `attic/spec-cold-classification.md` (2026-07-13) — the design of the three cold
  classifiers (`defect-verifier`, `defect-weigher`, `smell-weigher`). Built and
  live; the ticketability gate decides, and an agent may not overrule it. Items
  #1289 / #1293.
- `attic/spec-1002-boot-read-index.md` (2026-07-13) — the design of the Telegram
  channel boot-read and search tooling. Built and live as
  `scripts/channel_read.py` and `scripts/channel_search.py`. Item #1002.
- **Why `KNIP_DISABLE_RAW_TRANSFER=1` is set machine-wide** (2026-07-07) — below,
  in this file.
- **Why `check_monorepo_paths.py` is standalone and narrow** (2026-07-16) —
  below, in this file.

Created 2026-07-10 on Andrew's call, reversing the 2026-07-07 "no third tier
below ARCH" deferral once ARCH's length showed up as a cost in every metawork,
fixnow and scrutinise load. Became a directory-with-index on 2026-07-13, before
filling rather than after, so it does not become the monolith it exists to
prevent.

## Why check_monorepo_paths.py is standalone and narrow (2026-07-16)

`scripts/check_monorepo_paths.py` detects pre-monorepo path assumptions
(unfiltered `pnpm exec vitest`/`vite`; bare `src/ts|test|scores/` not preceded
by `packages/`). Decision (Andrew, 2026-07-16, Item
[#1351](https://github.com/wainwright1000/spem-tools/issues/1351)): it stays a
standalone, manually-run tripwire, documented in `AGENTS-LOCAL.md` § Scripts and
wired into nothing. The #604 migration it guards is complete and its default run
is clean, so a change-time gate would charge every `work`/`redo-pr` run for a
finished migration, while retiring it would lose a cheap regression guard.
Coverage stays at the two documented assumptions: probes showed bare
`src/scss/`, `src/lilypond/`, `src/ohmjs/` produce no findings, and root
`package.json` scripts sit outside its scan scope; extending was declined as
guarding paths nothing regresses toward. Analogue: `check_encoding.py`, the
standing manual self-test.

## Why KNIP_DISABLE_RAW_TRANSFER=1 is set machine-wide (2026-07-07)

knip's parser component (oxc-parser) reserves a ~6 GiB buffer per parse on its
raw-transfer path. Windows does not overcommit memory, so under load (several
agents working at once) the reservation is sometimes refused and knip dies
with `RangeError: Array buffer allocation failed` (or `FATAL ERROR: Zone
Allocation failed`): a real out-of-memory crash of the knip process,
intermittent with machine pressure, and not a defect in our repo. Trial
evidence (2026-07-07): the raw-transfer path failed 3 of 5 runs under
multi-agent load; with `KNIP_DISABLE_RAW_TRANSFER=1` it passed 3 of 3 with
identical output. The variable is set user-level (`setx`), so every new shell
inherits it; a crash recurrence means the terminal predates the setx. Never
"fix" it repo-side: a knip.json or package.json workaround would burden the
healthy Linux CI. Item
[#1081](https://github.com/wainwright1000/spem-tools/issues/1081) watches the
upstream.
