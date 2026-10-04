```text
consequences [--since YYYY-MM-DD]
```

Walk new commits on `origin/main` since the last `seen` tag, classify each by
importance, surface anything we need to act on or sit up about, and advance
`seen`. Read-mostly; claim the workspace lock briefly for `pnpm install`
and for any bootstrap or advance of the shared `seen` tag.

**When to run:** standalone, whenever you want to review and react to new
upstream commits. `project-startup`'s synthesis recommends it when `origin/main`
has advanced past the `seen` tag.

The `seen` tag is a local-only git tag pointing at the commit of
`origin/main` up to which we have reviewed consequences. It is not pushed
to either remote. In the worktree layout it lives in the shared `~/Spem/.git`,
so it is **one tag across all worktrees** — whoever runs `consequences` first
advances it for everyone.

## Output shape

Lead with one or two **narrative** sentences — what happened in human terms,
not a count of structural categories. Examples:

- "Dependabot bumped 4 packages — `pnpm install` needed. Mark merged 14
  of our PRs with terse approvals plus one direct gitignore tweak. No
  new features."

- "Quiet day: 2 doc fixes merged. Nothing notable; nothing needs running."

Then the body, in order:

1. **Actions taken** — what the agent has already done or is doing right
   now (e.g. "pnpm install running in background"). Includes labels so the
   user can reference them later.

2. **Suggested actions** — things worth doing that need user confirmation
   or attention. Each gets a label and a one-or-two-sentence reason.

3. **Other notable** — items the agent has noted but does not recommend
   action on. Brief. With labels in case the user wants to look closer.

4. **Mark activity** — leads with **when Mark was last on the system**
   (e.g. "last seen 14 min ago — reviewing PR #370"). Then any non-routine
   comments. "All good" approvals filtered.

5. **Routine** — fix/refactor/chore PRs and clean dependabot bumps. One
   line, grouped.

6. **Closing question** — "Which of the suggested actions to do now,
   and which to file as items?"

Section headers stay short (the step-6 example is the template); the
ordering does the talking. Routine runs stay short and skimmable; the eye
is drawn to suggested actions when they appear.

**Critical:** investigate before recommending. If a notable change might
have implications, the agent should look at the diff and either (a)
elevate it to a suggested action with a concrete recommendation, or (b)
demote it to "other notable" with a one-line reason it does not need
action. Listing five notable items and then recommending "ignore four"
is backwards — do the investigation first.

## Steps

This method is **T18-gated** (end-of-step checkpoints). At the **end of every
step**, record the transition so a peer cannot step into a half-finished window:

```console
python ~/.local/bin/lock.py update <AGENT> --method consequences --from-step "<n-1 Title>" --to-step "<n Title>"
```

The first checkpoint uses the re-init form (`--step "1 Pre-flight"`, no
`--from-step`). The method is read-mostly; only step 4 claims the workspace
lock, around `pnpm install`.

### 1. Pre-flight

```console
git fetch origin
git tag -l seen
```

Expected state: clean working tree, detached at `origin/main`. If `seen` is
absent, use the **Bootstrap** path below. Otherwise check the range is
non-empty:

```console
git log --oneline seen..origin/main
```

If empty, report "no new commits since `seen` (at `<sha>`)" and exit.

**Bootstrap (only when `seen` is absent).** Ask the user for an initial
baseline. Suggest the commit of `origin/main` as of 14 days ago by default:

```console
git log -1 --format='%h %ai %s' --before='14.days' origin/main
```

Under a short workspace-lock claim, re-read whether `seen` exists.
If absent, create it with `git update-ref refs/tags/seen <commit> 0000000000000000000000000000000000000000`; if present, recompute from
its current SHA instead of overwriting it. Release the lock immediately.
The tag is local-only; do not push it.

```console
python ~/.local/bin/lock.py update <AGENT> --method consequences --step "1 Pre-flight"
```

### 2. Walk the range

Two passes are needed for complete coverage.

#### PR merges (all PRs that landed)

```console
git log --merges --format='%h%x09%s' seen..origin/main
```

For each merge:

- Subject `Merge pull request #N from ...` → PR merge. Extract PR number;
  fetch title, author, files-changed.

- Subject `Merge branch 'main' into ...` → rebase noise (a PR pulled main
  into its feature branch before merging). Skip silently.

- Subject `Merge branch 'main' of github.com...` → Mark's local-to-remote
  integration merge. Skip the merge itself, but note that any PRs landed
  via GitHub auto-merge (typically Dependabot) come in here — they will
  be captured by the `--merges` walk above.

- Anything else multi-parent → unusual merge. Surface as notable; do not
  classify automatically.

To get the file list for a PR merge:

```console
git diff --name-only <merge>^1 <merge>
```

`git show --name-only` returns the **combined diff** for merge commits,
which is empty for clean merges — do not use it here.

#### Direct commits on the main line

```console
git log --first-parent --no-merges --format='%h%x09%an%x09%s' seen..origin/main
```

This pass returns three kinds of commit; only one is a true direct push:

- Subject ending `(#NNN)` → a **squash- or rebase-merged PR**: it went
  through review despite being first-parent. Classify it as a PR merge
  (fetch the PR as in the merge pass), not as a direct commit.
- A bot author (`github-actions[bot]`, `dependabot[bot]`) → automation;
  classify by the normal rules.
- Anything else → a **true direct commit**, pushed to `main` bypassing the
  PR workflow. Each gets its own item in the report; these always warrant
  attention because they did not go through review.

To get the file list:

```console
git show --name-only --format= <sha>
```

```console
python ~/.local/bin/lock.py update <AGENT> --method consequences --from-step "1 Pre-flight" --to-step "2 Walk the range"
```

### 3. Classify each item

Two signal sources combine to assign a class.

**Title or subject prefix** (conventional commits):

- `feat:` → notable (new user-facing feature)
- `[deps]` or `Bump` → action (deps changed; analyse with step 3a below)
- `docs:` → notable (read the change)
- `build:`, `ci:` → notable (infra changed)
- `fix:`, `refactor:`, `chore:`, `test:` → routine
- No prefix → fall back to file rules alone

**Files changed** (auto-flag rules):

- any `package.json` (root or `packages/*`) or `pnpm-lock.yaml` → action: `pnpm install`
- `doc/BUILD.md`, `doc/TESTING.md`, `doc/CONTRIBUTING.md`, `doc/CI.md` →
  notable

- `.gitignore`, `.gitattributes` → notable
- `.github/workflows/*.yml` → notable
- New top-level directory → notable

Final class is the strongest signal triggered: any **action** wins; else any
**notable** wins; else **routine**. AGENTS.md is local-only and never
appears in the Spem repo, so it is not a rule.

Direct commits (from step 2b) are always treated as notable at minimum,
regardless of file changes — they bypassed our PR review.

#### Dependency-bump depth and level

For each `[deps]` / `Bump` PR, look at WHAT bumped and HOW:

1. **Depth**: in the monorepo, direct dependencies live in three
   manifests: the workspace root `package.json`, `packages/pwa/package.json`,
   and `packages/scores/package.json`. Parse each once per run. The bumped
   package is **direct** if it appears in any of them; report which
   package owns it (e.g. "direct in pwa"). If it appears only in
   `pnpm-lock.yaml`, it is **transitive**.

2. **Level**: parse the title (e.g. `Bump knip from 6.14.1 to 6.14.2`)
   for `from X.Y.Z to A.B.C`. Compare semver fields.

Treatment:

- **Transitive (any level)** OR **direct patch** (Z change only) →
  list the package name only, no version numbers. Boring.

- **Direct minor or major** (Y or X change) → investigate:
  a) find the package documentation,
  b) read the release notes for the range bumped,
  c) make a brief judgement about whether anything in those notes
     pertains to us and is useful,
  d) report only if it does. Otherwise list the package name like
     a routine patch.

A user signal `--no-deps-investigate` skips step (a)–(d) on long runs
when the user just wants the routine pass.

#### Archidoc drift

Run the archidoc freshness drift check once — it reads each page's freshness
contract and diffs its cited paths since that page's `Verified against` SHA:

```console
python scripts/archidoc_freshness.py drift --json
```

Any page returned is a **suggested action**: an upstream change touched a path an
archidoc cites, so the page may be stale. Surface it in step 6 as "Archidoc
drift: <page> cites <path>, changed since its Verified-against SHA — reconcile the
page, or re-stamp if still accurate." This catches the #474-class re-architecture
that the wiki-only restructure gate is blind to.

If you verify the page is still accurate, run
`python scripts/op.py --agent <AGENT> archidoc restamp <page>... [--to <sha>]`
to rewrite the Verified-against line via apply-shared. The command requires an
explicit page list and will not blanket-stamp drifted pages, so the judgement
(whether the prose still matches the code) remains yours.

```console
python ~/.local/bin/lock.py update <AGENT> --method consequences --from-step "2 Walk the range" --to-step "3 Classify"
```

### 4. Run actions

Currently one auto-action: `pnpm install`.

#### Pre-flight: detect orphan processes

On Windows, `pnpm install` fails with `EBUSY` when another process holds
files inside `node_modules/` open. The usual culprits are stuck
`dart.exe` (from sass-embedded), `esbuild`, or background `vite`/`node`
processes from previous sessions that never cleaned up.

Before claiming the lock, scan for processes whose path points into
`node_modules`:

```powershell
Get-Process | Where-Object { $_.Path -like "*node_modules*" } |
  Select-Object Name, Id, StartTime, Path
```

If any are found, surface the list and **ask the user before killing
them** — they could belong to a colleague-agent's running build or an
intentional dev server. The standing rules apply: a mutating operation
takes the workspace lock, and never kill a process you did not start
without asking.

Once cleared (or if none found):

**Run `pnpm install`.**

```console
python ~/.local/bin/lock.py claim <AGENT> <AGENT> --method consequences --step "4 pnpm install"
pnpm install   # run in background with timeout 600s; monitor stdout
python ~/.local/bin/lock.py release    # when pnpm install completes
```

Claim the lock so a parallel agent's work is not disturbed by mid-build
dependency churn. Kick `pnpm install` off as a backgrounded task and
**state in the report that it is running now in background** — the
user must not be left wondering. When the harness notifies on
completion, surface the outcome (success, warnings, failures);
release the lock; on failure, surface the error including the failing
file path (often diagnostic) and pause for the user.

Other notable items are surfaced in the report but not auto-actioned.

```console
python ~/.local/bin/lock.py update <AGENT> --method consequences --from-step "3 Classify" --to-step "4 Run actions"
```

### 5. Mark activity scan

Lead with **when Mark was last active and what he was doing.** Get the
most recent `updatedAt` across PRs/issues he has touched, and the title
of that PR/issue. Frame as "last seen N min/hours/days ago — <activity>".

Then find non-self comments on tickets and PRs since the previous `seen`
(date from `git log -1 --format=%aI seen`, overridable with
`--since YYYY-MM-DD`).

```console
python scripts/op.py --agent <AGENT> perseus prs --repo wainwmr/spem-player
python scripts/op.py --agent <AGENT> perseus issues --repo wainwmr/spem-player
```

Filter the cached results locally by `updatedAt` on or after the since-date.
Do not use raw `gh pr list` / `gh issue list` here: they cap at 30 results by
default (a silent pagination miss) and bypass the perseus cache
(`AGENTS-LOCAL.md` § Scripts, perseus).

Then `gh pr view <n> --comments` and `gh issue view <n> --comments` for
each surfaced item. Filter out:

- User `wainwright1000` — Andrew's PAT, which posts every agent's signed
  comment as well as Andrew's own (that's us).
- Bot accounts: `netlify`, `app/dependabot`, `github-actions`.
- Reviews from Mark (`wainwmr`) whose body matches exactly `All good` or
  `all good` — Mark's routine no-changes approval. He writes carefully
  (uses Bob) and never typos; exact-match is safe.

What survives the filter goes into the **Mark activity** section of the
report.

```console
python ~/.local/bin/lock.py update <AGENT> --method consequences --from-step "4 Run actions" --to-step "5 Mark activity"
```

### 6. Report

Lead with the narrative summary (per Output shape). Then the body in
this order. **Label items the user might reply about** (`[A]`, `[B]`,
`[C]`, …) — terse references beat retyping. As Fred: anything under
*Suggested actions* or *Other notable* that needs doing leaves this report with
an action attached — taken, filed as an item, or posed as an explicit question.
Nothing flagged closes as narration only.

```text
Dependabot bumped 4 packages — pnpm install running in background.
Mark merged 14 of our PRs with terse approvals plus one direct
gitignore tweak. No new features.

Actions taken:
  [A] pnpm install — running now in background (3 patch/transitive
      bumps: dependency-cruiser, knip, vitest; sass-embedded
      1.99→1.100 (direct, minor — investigating release notes)).

Suggested actions:
  [B] fe74ca9 [direct, Mark] Gitignore stuff in /scripts — Mark
      added scripts/ to shared .gitignore. Our local exclude entry
      is now redundant. Recommend: remove the duplicate from
      .git/info/exclude.

Other notable:
  [C] #372 [us] docs: BUILD.md Timing section — we wrote it; landed
      as-is.
  [D] #374 [us] build: .gitattributes LF for husky/pre-commit — we
      wrote it; landed as-is.
  [E] #350 [us] docs: CONTRIBUTING.md skip-worktree removed — we
      wrote it; landed as-is.
  [F] #359 [us] docs: BUILD.md + TESTING.md accuracy — we wrote
      it; landed as-is.

Mark activity:
  Last seen 14 min ago — approved PR #370. 3 "All good" approvals
  filtered.

Routine:
  14 of our fix/refactor PRs landed: #346, #347, #348, #351, …

Which of [B] to do now, and which to file as items?
```

Notes on building the report:

- The narrative summary is the headline. Synthesise it from the data:
  who merged what (us, Mark, Dependabot), whether there are any new
  features, what needs action.

- **Investigate before recommending**: for each candidate-notable
  item, look at the diff and decide whether it implies an action.
  If yes → Suggested actions, with a concrete recommendation.
  If no → Other notable, with a one-line reason.

- Routine: dependabot bumps not in Suggested follow step 3a's
  name-only compression; our PRs group by number.

- The closing question is only printed if there are entries in
  Suggested actions.

- Mark's direct commits always get their own line with file count and
  what to check.

```console
python ~/.local/bin/lock.py update <AGENT> --method consequences --from-step "5 Mark activity" --to-step "6 Report"
```

### 7. Advance `seen`

The `seen` tag advances only when Andrew **engages** with the consequences — he references specific commits, PRs, or suggested actions in his reply. Engagement is the signal; silence is not.

- Andrew references specific consequences — under a short workspace
  lock, re-read `seen` and advance it to `origin/main` (or the last commit he
  engaged with) only if it still equals the SHA this report used. Use
  `git update-ref refs/tags/seen <new> <expected-old>`; if it moved,
  recompute the unreviewed range before advancing. Release the lock.
- Andrew does not engage — replies with a new topic, a greeting, or ignores the report entirely — leave `seen` where it is.
- **Never** prompt Andrew with "mark as seen?", "shall I advance seen?", or any equivalent. The advance is inferred from his engagement, not asked for.

```console
python ~/.local/bin/lock.py update <AGENT> --method consequences --from-step "6 Report" --to-step "7 Advance seen"
```
