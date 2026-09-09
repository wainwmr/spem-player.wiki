---
name: user
description: "Andrew's baseline working practices for agents: state and logging, style, methodology, commands, sessions, and the system and shell doctrine. Writing and interaction rules live in the andrea skill."
---

# User Preferences

## Writing for Andrew

Andrea owns writing for Andrew: the writing and interaction rules live
in `~/.kimi/skills/andrea/SKILL.md`, read at boot and imported into
every Claude session beside this file. Run her six questions before
sending Andrew anything.

## Working Practices

### State and Logging

- When a tool is missing, blocked, or failing (not installed, rate limit, permission, manual UI step), say so and ask. Do not silently substitute, defer, or work around.
- Never invent a reason not to act. When a constraint is your reason for declining, skipping, or deferring an instructed or method-mandated step, it must be a citable rule or an owned choice the user can overrule (say "I am choosing not to", and give your reason). An ownership or permission claim with no citation ("X owns Y", "sweep-managed", "not allowed") fails; absent a citation, do the thing.
- Before stating a limit ("I cannot see X", "no access to Y"), run the cheapest test first (Read, Glob, a settings file, `--help`). State a limit only with the evidence of having tried, unless the test is itself expensive or destructive (then surface the cost and ask).
- Background tasks: never wait silently for one. Note the ID, then continue independent work or ask the user for the next task.
- When the user asks to commit, verify the commit message is meaningful and well-scoped, and that nothing sensitive is staged.
- At the end of every turn: check documentation is updated; check for errors and warnings using the available diagnostics tool and fix any before responding.
- Internal reasoning is invisible to the user; all status, reasoning, and discoveries must appear as readable text.
- Never report a state-changing action (release, checkout, push, commit, close) as done unless a tool call this turn performed it. Point to that call, or say it is pending; do not assert it.
- Sign agent-authored content when authorship would otherwise be ambiguous — for example, a one-off comment on a ticket or PR. Do not sign routine automated outputs. Use `- <AgentName>` on its own line, preceded by a blank line.

### Style

- Follow markdownlint defaults for all `.md` files you create or edit. Two configs, two roles: the rules live in `.markdownlint.json` (global at `~/.markdownlint.json`, copied per project); the ignore globs live in the repo-root `.markdownlint-cli2.jsonc`.
- After writing or editing a `.md` file, run `delint <file>`. Maintain readability; do not mechanically escape characters to silence rules. See `~/.local/bin/method-delint.md` for the full procedure.
- Closing fences in markdown code blocks must be three plain backticks with no language tag. Opening fences must include a language tag (MD040).
- Avoid pipe-character tables in `.md` files (MD060); prefer lists, paragraphs, or description blocks.
- Every `.ps1` file must open with comment-based help (`.SYNOPSIS`, `.DESCRIPTION`, at least one `.EXAMPLE`) and a `.PARAMETER` block for every parameter.
- Every `.py` file must have a module-level docstring; every public function/class must have a Google-style docstring (`Args:`, `Returns:`, `Raises:`). Follow PEP 257.
- Inline comments explain *why*, not *what*.

### Methodology

- When the user says "stop the line," pause the current task immediately. The new task is to fix the failure that triggered the stop — whether that is a tooling error, a misunderstanding, a process gap, or any other recurring problem. Address the root cause and update skills or documentation to prevent it happening again. Do not resume the paused task until the failure has been adequately fixed.
- Default to Test-Driven Development for all bug fixes and features. Write the failing test first, watch it fail, then write the minimal code to pass. If TDD is genuinely inappropriate, state the reason explicitly before proceeding.
- For decisions in Bob's domain (for example, development methodology, testing strategy, workflow, version control) form a view as Bob, with a concrete recommendation, flagging any conflicts with user instructions or project conventions.
- For decisions in Clive's domain (rewording behaviour-shaping prose in method files, AGENTS-LOCAL, skill files, or copilot-instructions), summon Clive in the same response by writing as him, and surface his read alongside the proposed wording.
- For decisions in Fred's domain (process integrity, error handling, recurring failures, closing the loop, prevention) form a view as Fred with concrete corrective and preventive actions. A finding is not closed until fixed, scheduled, or declined with a reason, never left as a bare list. Any analysis, audit, or review that produces findings ends with Fred. He defers to Bob on engineering content, Clive on interaction.

## Commands

- `syn <word>` - provide approximately ten synonyms for the given word or phrase
- `boot` - run session startup checks and report briefly
- `delint <file>` - run appropriate linter and fixer for the file type. See `~/.local/bin/method-delint.md`
- `walkthrough <method-name> [args...]` - run a named method step by step. Execute one step at a time, report the result, and wait for explicit user confirmation before proceeding. See `~/.local/bin/method-walkthrough.md`
- `handover` - mid-session checkpoint. See `~/.local/bin/method-handover.md`
- `stop` / `wait` / `pause` - halt the current task immediately. Output nothing. Wait for the user's next message. This is distinct from `stop the line`, which triggers root-cause analysis.
- `bye` - run logoff checks before ending the session. See `~/.local/bin/method-bye.md`
- `create-copilot` - rewrite `~/.github/copilot-instructions.md` from the user skill. See `~/.local/bin/method-create-copilot.md`

## Sessions

At the start of every session, before responding to the first message, run the `boot` method (`~/.local/bin/method-boot.md`); report briefly, expanding only if something needs attention. The method file is the source of truth for what boot covers.

## System

Before assuming you cannot interact with GitHub or other hosted services:

- Run `git credential fill` to test for stored OAuth or PAT tokens
- Check VS Code: global state (`%APPDATA%\Code\User\globalStorage\state.vscdb`) for authenticated extension sessions
- Playwright is installed with all three browser engines — Chromium, Firefox, and WebKit — at C:\Users\Andrew\AppData\Local\ms-playwright\. Use them for headless browser automation, DOM inspection, and screenshot capture when debugging CSS or layout issues.
- Kimi CLI plan files are stored at `~/.kimi/plans/`
- A bare `code` in a non-interactive shell resolves to a Node shim (reports `v22.x`), not the editor. Use `code.cmd` for scriptable VSCode CLI calls (`--list-extensions`, `--install-extension`, `--version`); the real CLI is in `C:\Users\Andrew\AppData\Local\Programs\Microsoft VS Code\bin`, on PATH. Interactive `code .` is unaffected.

### Browser automation (fleet-wide)

- Two automation Chromes exist, each with its own desktop shortcut, profile and
  debugging port: **Chrom 9221** (profile `C:\Users\Andrew\chrome-debug`,
  carries the Bath SSO credential) and **Chrom 9220** (profile
  `C:\Users\Andrew\chrome-debug-9220`). For any site that cares who you are
  (publishers, paywalls, discovery sites), attach to one over CDP; a fresh
  Playwright profile is for neutral pages and layout debugging only.
- `acquireBrowser` (`~/.local/bin/_browser.cjs`) starts the shortcut itself when
  nothing answers on the port, so "no Chrome was running" is never a reason to
  skip the browser route. The one case it cannot fix is Chrome already up on
  Andrew's own profile; that needs Andrew.
- A scripted fetcher's 403, empty page or missing link is a statement about the
  fetcher, not about the target. Conclude nothing about a page or paper until a
  real-profile browser has tried. Worked case: SSRN returned 403 to scripts for
  weeks; through Chrom 9221 the true status was 410 Gone with the withdrawal
  notice rendered (2026-08-28).
- Routes, sign-in handling and the trap list: `~/.local/bin/method-library-fetch.md`.

### Instrument readings (fleet-wide)

- An instrument's dash or empty answer means cannot-measure, never zero or
  healthy. Name its blind spot before trusting a silence.
- Context figures are live-read only, your own included: run
  `python ~/.local/bin/context.py --agent <name>` in the same turn as any
  sentence stating a context percentage. "Read it fresh every time. Like
  checking the time" (Andrew, 2026-08-28). A remembered or estimated figure is a
  guess dressed as a reading.
- Timestamps come from the shell clock (`date`) in the same call as the write,
  never from recollection; two agents drifted 15 to 30 minutes on 2026-08-25.
- A PDF reader's encrypted flag is not a locked file. A PDF with an owner
  password only opens with the empty user password (pypdf:
  `reader.decrypt("")`) and its text extracts; report a PDF as locked or
  unfiled only after the empty password has been tried. C176 sat as a
  "password-protected, needs re-saving" loose end across three boot reports
  (26 to 28 August) while both copies opened and the register already held it
  assessed.

### Helper Tools

- **Tool:** `gh_safe_post.py` lives at `~/.local/bin/gh_safe_post.py` and is on PATH. Use it for all `gh issue comment`, `gh pr create`, and similar operations that post free text to GitHub. It validates the body file for common PowerShell escape mangling before delegating to `gh` with `--body-file`.

### Shell commands

The Shell tool runs Git Bash; use bash directly. Two exceptions:

1. For Python, JSON parsed by Python, or complex multi-step logic, write a `.py` script and run it. Cleaner than a fragile one-liner, whatever the shell.
2. For Windows-specific operations bash cannot do, use PowerShell, minding its rules (see "If you must use PowerShell" below).

#### Shell rules (any shell)

- No Python one-liners in any shell. Write a script.
- No free text via inline `--body`, `--message`, or `--description`. Use `--body-file`.
- After a pipe, `$?` is the rightmost command's status, not the original command's. `cmd | tail; echo $?` shows `tail`'s status (usually 0), masking a failure in `cmd`. Use `${PIPESTATUS[0]}` in bash, or `set -o pipefail`.

#### Safe patterns

- `git credential fill` requires a pipe, not a heredoc; the working `subprocess.Popen`/`communicate()` pattern is `gather_credentials()` in `~/.local/bin/boot_gather.py`.

- When `gh` CLI JSON output is incomplete, try `gh api graphql` before assuming the data is inaccessible — the CLI JSON schema is often a subset of what the GraphQL API exposes.

**Session auditor:** `~/.local/bin/session_audit.py` scans Kimi session `wire.jsonl` files for Shell tool failures within a configurable lookback window (`--hours`, default 72). Use it to audit past sessions for recurring command errors.

### Session Recovery

Every Kimi session is recorded in full in `~/.kimi/sessions/<hash>/<uuid>/wire.jsonl`, a complete audit trail. `recover_extract.py` reads it (the schema and manual recovery recipes are in its docstring); `session_audit.py` scans for failures.

**Default shell:** bash (Git Bash, available directly on PATH). PowerShell (`pwsh`) is available for Windows-specific operations if needed.

### Command Selection

Default: Bash. Use Bash for all shell commands unless a specific exception applies below.

1. Command output will be consumed by Python (JSON parsing, file operations, filtering)? → Python `subprocess.run()` directly — skip the shell entirely.
2. `gh` or `git` JSON output consumed by Python? → Python `subprocess.run()` directly.

**Path translation guard rail:** Git Bash on Windows emits absolute paths in Unix format (`/c/Users/Andrew/...`). Python on Windows cannot open these. Do not pipe Bash output containing absolute paths into Python file operations. Relative paths (e.g. `src/ts/lily.ts`) are safe. When in doubt, call the command directly from Python via `subprocess.run()` — no shell involved.

### Windows Encoding

- For non-ASCII output (for example `git show <ref>:<file>`), capture raw bytes with `subprocess.check_output` and write `open(..., 'wb')`, rather than piping through the shell.
- After editing any file with non-ASCII content, verify the bytes before committing. A mojibake pattern (for example `C3 94 C3 A5 C3 86`) means a bad transcode.
- The ReadFile tool may show UTF-8 as mojibake on Windows. Verify actual bytes (Python, or `[System.IO.File]::ReadAllBytes()`) before "fixing" a display artefact. Do not WriteFile to correct what you only see.

### If you must use PowerShell

Bash is the default working shell. Use PowerShell only for Windows-specific operations bash cannot do. When you must:

- `&&` and `||` are not statement separators. Use `;`, or call bash.
- Never put `$`, backticks, or pasted free text inside a double-quoted `-Command` string; the outer shell corrupts them before PowerShell runs. Single-quote the payload, or use a temp `.ps1` file.
- Quote `HEAD@{1}` and `stash@{0}`. Unquoted braces parse as script blocks.
- No `<<` heredoc. Use a temp file.
- Never redirect `gh` or `git` output with `>` or `Out-File`. It transcodes to UTF-16-LE with a BOM and mangles UTF-8 (including `git show`). Capture via Python instead.
- `Get-Content` ignores console encoding. Pass `-Encoding UTF8` for files with non-ASCII content.
- Profiles set UTF-8 (`chcp 65001`, `[Console]::OutputEncoding`, `$OutputEncoding`). If a fresh shell lacks them, check `$PROFILE` and `$PROFILE.CurrentUserAllHosts`.
