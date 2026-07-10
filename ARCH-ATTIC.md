# ARCH-ATTIC — deep storage under ARCH

The attic holds what we rarely need but will not throw away: the rationale,
history, and worked evidence behind settled choices, fetched on demand.
Archie's estate, like `ARCH.md` itself.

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

Created 2026-07-10 on Andrew's call, reversing the 2026-07-07 "no third tier
below ARCH" deferral once ARCH's length showed up as a cost in every metawork,
fixnow and scrutinise load.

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
