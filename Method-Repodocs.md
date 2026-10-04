```text
repodocs
```

Read (or re-read) the repository's core instruction documents **in full**. A
context refresh: run it after compaction, after a long detour, when an agent
has drifted from the conventions, or any time you want the full picture
reloaded.

This is a project-specific method (it reads Spem docs), distinct from the
universal `boot`. It gathers no state and runs no scripts; it only reads.

## Steps

### 1. Read each document in full

Read every file below to its **last line**. Several exceed a single read
window: page through to the end, **do not stop at a truncation**.
`AGENTS-LOCAL.md` in particular runs to about 1,500 lines (check the current line count before reading) and has been read
only partially before, which is the failure this method exists to prevent.

Cross-project personas and preferences:

- `~/.kimi/skills/user/SKILL.md` — Andrew's preferences and working practices.
- `~/.kimi/skills/dev-coach/SKILL.md` — Bob (development methodology).
- `~/.kimi/skills/ai-coach/SKILL.md` — Clive (interaction and tooling).
- `~/.kimi/skills/process-coach/SKILL.md` — Fred (process integrity).

Document stewards:

- `~/.kimi/skills/arch-coach/SKILL.md` — Archie (steward of `ARCH.md`).
- `~/.kimi/skills/agents-coach/SKILL.md` — Aggie (responsible for the rules:
  `AGENTS-LOCAL.md` and Eric).

Repository documents. Paths below resolve from your worktree cwd. The
exception is `AGENTS-LOCAL.md`: it is canonical-only at `~/Spem` (no
per-worktree copy), so read it by that absolute path.

- `~/Spem/AGENTS-LOCAL.md` — local agent instructions. **Read in full** (about
  1,500 lines, several read windows); this is the one most often read only
  partially.

- `doc/BUILD.md` — development setup, build commands, and prerequisites.
- `doc/CI.md` — CI pipeline, workflows, and branch protection rules.
- `doc/CONTRIBUTING.md` — board workflow, ticket lifecycle, PR process.
- `doc/TESTING.md` — test framework configuration and commands.

- `tests-local/method-isitabug.md` — the in-line triage method that routes
  findings by classification to their canonical home.
- `tests-local/what-is-a-bug.md` — the canonical classifier that
  `method-isitabug.md` and `doc/CONTRIBUTING.md` reference.

### 2. Confirm

Report one line naming which documents were read, and flag any that were
missing or that you could only read partially — so the gap is visible, not
silent.
