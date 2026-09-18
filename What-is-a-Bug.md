# What is a Bug

Despite the name, this page classifies **every** candidate finding, not only
bugs. The name is just the question it answers most often. A **candidate** is
anything surfaced by a bug hunt, Vera gate, `work`, `redo-pr`, or `scrutinise`,
and the page answers: **what is this finding, and where does it live?**

**Features are out of scope. They are approved, not classified.** This page
classifies **defects and tech debt**: findings about code that already exists. A new
capability is not such a finding and has no bucket here. Running one through these
questions is a category error: a feature is not broken (Q2), so it is pushed down the
tech-debt branch, where it cannot clear the #484 bar by construction, and terminates as
a refactor-report note. A feature is gated instead by the `approved` label, which only
Andrew sets, after he and Mark agree the capability is wanted. See the note on Workbench item #1295 (the spec is deleted). A **ratified instruction** (a change Andrew or Mark has already ruled should happen) is the sibling case: approved, not classified, and not a finding to verify. It is filed as its own ticket, never mixed into a defect ticket (`method-ticket.md` step 1; Item #1427).

It is **classification only**. *What a finding is* is decided by written rules
with no process. *Where it is in its lifecycle* (open, closed, investigation) is
**disposition**, a separate orthogonal layer, deferred (see below).

Classification is **staged**, not settled at creation: the same candidate is re-run through these rules as evidence grows (creation, then specify with the deep read and refactor report, then work against the real diff), and the verdict can change in either direction. The rules are fixed; the evidence they run on is not.

This supersedes the Part A / Part B framing of the earlier bug-tightening spec
(since removed); that split was scaffolding. The rules
themselves are unchanged in substance and remain ratified in
`doc/CONTRIBUTING.md § Principles`.

## The diagram

A candidate flows through the questions to exactly one of six terminal buckets:

```mermaid
flowchart TD
    C([candidate]) --> Q1{Q1: real?}
    Q1 -->|No| FP[RR: False Positive]
    Q1 -->|Yes| Q2{Q2: broken?}
    Q2 -->|No| ITD([informally: refactor / smell]) --> Q5{Q5: performance?}
    Q2 -->|Yes| ID([informally: defects]) --> Q3{Q3: is it worth it?}
    Q3 -->|No| Q8{Q8: data loss?}
    Q3 -->|Yes| IB([informally: bugs]) --> Q4{Q4: user-facing?}
    Q4 -->|Yes| BUG[Ticket: Bug]
    Q4 -->|No| TB[Ticket: Tooling Bug]
    Q5 -->|Yes| TD[Ticket: Tech Debt]
    Q5 -->|No| Q6{Q6: simplification?}
    Q6 -->|Yes| TD
    Q6 -->|No| Q7{Q7: maintenance?}
    Q7 -->|Yes| TD
    Q7 -->|No| IRR[RR: Tech Debt]
    Q8 -->|Yes| IB
    Q8 -->|No| Q9{Q9: security?}
    Q9 -->|Yes| IB
    Q9 -->|No| Q10{Q10: crash on a common path?}
    Q10 -->|Yes| IB
    Q10 -->|No| YWK[RR: YeahWeKnow]
```

A [PNG export](What-is-a-Bug.png) is committed alongside, for use outside the wiki.

## The six buckets

Three are **Tickets** (GitHub issues on Mark's board); three are **RR
categories** (sections of a `wiki/refactor-*.md` report). **Tech Debt** is the
hinge: one category with two homes.

- **Ticket: Bug** — real, broken, worth fixing (or floored), and user-facing.
- **Ticket: Tooling Bug** — real, broken, worth fixing (or floored), not
  user-facing (build / CI / dev tooling).
- **Ticket: Tech Debt** (shorthand **Ticketable-TD**) — real, not broken, and it
  matches at least one of Performance / Simplify / Maintainable (Q5–Q7)
  → board ticket.
- **RR: Tech Debt** (shorthand **RR-TD**) — real, not broken, but it matches
  none of Q5–Q7. Refactor-report-only; it rides along with adjacent real work.
- **RR: YeahWeKnow** — real, broken, not worth fixing, and not a floor defect. A
  **known defect we ship**. Listed in the RR; that listing is its visibility.
- **RR: False Positive** — not real. Recorded so it is not re-flagged.

## The ten questions

Each is a written rule, not a process. The ratified criteria live in
`doc/CONTRIBUTING.md § Principles`; the glosses below are operational.

A severity label from a reviewer or bug hunt is an **input** to these questions, not a verdict: run the finding through Q1-Q3 yourself before escalating it, and escalate only the residue that turns on product appetite (a worth-it call genuinely above the agent's remit), never the classification itself.

- **Q1 real?** Is the finding a true statement about the system as it stands? If
  not, it is a **False Positive**. Stop.
- **Q2 broken?** Does it produce a **detectably wrong result on a path reachable
  in normal use**? "Detectably" = perceptible at all, by anyone (a developer
  reading a log counts). **"Reachable" means normal use** — the way the
  application itself drives the code, including its uncommon-but-real states; not
  a developer poking at internals, and not a user hand-crafting malformed input.
  It excludes developer-only error, corrupted builds, theoretical states, and
  **malformed input the application never generates** (e.g. a hand-edited URL
  param with an out-of-range value — reachable only by a user fiddling, so not
  normal use). The one widening: for a **security** finding, "reachable" includes
  reach by an attacker, beyond normal use. **Build and tooling code follows the same app-centric rule (Andrew, 2026-07-12, #786):** reachability is judged on how the tool is driven (the build runs, a step fails), not on incidental OS or environment states a developer happens to create alongside it, a held file lock, a read-only mount, a permissions quirk. A failure that manifests only under such a state is not broken, even though the developer is the tool's "user". Do not widen Q2 to judge on build-environment states. No means real but not broken:
  **refactor / smell** (the tech-debt branch). Yes means it is a **defect**.
  - **Evidence caveat (computed CSS):** for a finding that turns on a *computed* CSS property or the cascade (cursor, `display`/`opacity` visibility, specificity, `!important`, inheritance), this "detectably wrong" is established only by a **real-browser computed-style check** (Playwright `getComputedStyle`/`elementFromPoint`/`toHaveCSS`). A jsdom `style.*`-string assertion reads the inline write, not the rendered result, so a clean jsdom test is **not** evidence the behaviour is not broken (it was falsely green in #709). jsdom stays fine for logic and wiring.
- **Q3 is it worth it?** Weigh the **fix's cost** (new abstraction,
  infrastructure, complexity, ongoing maintenance, `gh`/Netlify fees, expensive
  rebuilds) against the **harm** (likelihood times severity), applying the
  ratified principles with no human round-trip. Yes means fix it (it is a
  **bug**). No heads for YeahWeKnow, **subject to the harm-floor** (Q8–Q10).
- **Q4 user-facing?** Does a **user of the application** perceive the wrong
  result? Includes user-facing docs, sound, and the like, not only visible UI;
  contributor / CI / build-facing does not. Yes means **Bug**. No means **Tooling
  Bug**.

### The tech-debt test (Q5–Q7, the #484 test)

A finding that is real and not broken is **Ticket: Tech Debt** if it matches at
least one of Q5, Q6 or Q7, and **RR: Tech Debt** if it matches none. That is the
whole test. Nothing after it moves a finding out of the bucket it lands in.

**There is no separate "too small to ticket" step, because each of the three
carries its own size bar**: Q5 needs a **discernible** benefit, Q6 a
**countable** reduction, Q7 a **specific** future change made safer. A negligible
improvement fails those words, so "matched one of the three but is too small"
cannot occur. If a finding feels too small, it failed the question; answer the
question again rather than declining after it (Andrew, 2026-07-21).

**Answering Q5–Q7, measure the improvement, never the diff** (the symmetric face
of CONTRIBUTING's "cheapness alone is never the reason"). A one-line `const`
self→arrow refactor and a `switch`→lookup that only reformats fail Q6 because
neither is a countable reduction, not because they are short. A three-line test
fixture turning silent user-visible corruption into a caught regression matches
Q7, and its brevity is irrelevant (Andrew, 2026-07-21).

- **Q5 performance?** A **discernible** benefit to responsiveness, build/CI time
  or cost, or bundle size, where you can name the specific waste removed (a
  redundant build, an O(n squared) where O(n) suffices, repeated recomputation).
  Not a win you would need a benchmark to believe.
- **Q6 simplification?** A **countable** net reduction in production-code
  complexity: fewer lines, branches, abstractions, or indirection; dead code or a
  redundant layer removed; or fewer distinct or special cases. Not "feels
  cleaner". **Dead code matches regardless of size: one inert line counts as much
  as twenty** (Andrew, 2026-07-21). What fails Q6 is a change that only reformats,
  such as a `switch`→lookup that reshuffles equivalent code, or shortening
  `padding: 0 0.2rem 0 0.2rem` to `padding: 0 0.2rem`, because neither removes a
  line, a branch or a case.
- **Q7 maintenance?** A **specific** future change made safer, or a specific way
  to use the code wrongly removed (a compiler-enforced invariant; a fragile
  structure made robust). Two named cases count: replacing misleading or verbose
  comments with clear ones, and pinning a currently-unverified behaviour with a
  to use the code wrongly removed (a compiler-enforced invariant; a fragile
  structure made robust). Two named cases count: replacing misleading or verbose
  comments with clear ones, and pinning a currently-unverified behaviour with a
  fast test shown to fail if that behaviour breaks.

  **Q7 is asked at a higher bar in build, tooling and test code.** Such a
  finding takes the #630 down-weighting by default: maintainability is a weaker
  argument for ticketability there than in app/production code (Mark's steer,
  [#630](https://github.com/wainwmr/spem-player/issues/630)). The weighting is
  part of answering Q7, not a further test applied once Q7 has matched, so a
  finding that matches Q7 has already cleared it. Q5 and Q6 are not
  area-weighted (Andrew, 2026-07-22).

  A **test** escapes that down-weighting only when **both** hold:

  1. the behaviour it pins determines the content or correctness of something
     **a user of the application receives**, in Q4's sense of user (the score
     SVGs, the audio, the shipped PWA, `lilyData.json`); and
  2. the finding states **what that user would see or hear** if it broke.

  **One step, not a chain.** If the argument needs an intermediate ("which
  affects X, which affects Y"), it does not qualify. Contributor-facing
  artefacts (CI output, the burndown chart, logs, dashboards) are not
  user-facing under Q4, however visible they are to us. A **non-test** finding
  in build or tooling code keeps the #630 weighting regardless.
  (Andrew, 2026-07-21, after a re-judgement sample returned app weight on 8 of 8
  build-and-tooling findings, which showed the down-weighting had become
  unreachable.)

  Within that, **a test is weighted by what it guards, not by being a test
  file**: tightening a test that passes even when the behaviour it guards is
  broken (so it cannot fail when it should) earns a ticket, while ordinary
  tidying of that same test (renames, removing duplication, dead code) guards
  nothing and stays a refactor-report note. (Andrew's ruling, 2026-07-12, from
  the [#795](https://github.com/wainwmr/spem-player/issues/795) feedback-modal
  case.)

### The harm-floor (Q8–Q10)

A safety override on Q3. A defect that is any of these is **never** a YeahWeKnow,
regardless of fix cost; it rejoins the must-fix path and is classified by Q4.
There is no escalation step: if it hits the floor, it is a bug and we fix it.

- **Q8 data loss?** Would the user lose work or state that cannot be recovered?
- **Q9 security?** An exposure, injection, auth/credential, or privacy defect?
- **Q10 crash on a common path?** An unhandled failure on an action a typical
  user performs in normal use: reachable **and** on a mainstream flow, not an edge
  or developer-only path.

## Terms

- **Candidate** — a finding entering classification (from a bug hunt, Vera gate,
  `work`, `redo-pr`, or `scrutinise`).
- **RR** — refactor report (`wiki/refactor-*.md`): the per-file or per-group
  record. Home of False Positives, YeahWeKnows, and non-ticketed Tech Debt.
- **Ticket** — a GitHub issue on Mark's board. Home of Bug, Tooling Bug, and
  qualifying Tech Debt.
- **Informal labels** (`defects`, `bugs`, `refactor / smell`) — colloquial names
  for *intermediate* states on the path, not buckets. `defects` = real + broken;
  `bugs` = defects we will fix; `refactor / smell` = real + not broken.
- **Kind** — a bug-hunt finding record carries `Kind: defect | improvement |
  design` (`method-bug-hunt-3-analyse.md` § Finding record format). A **design**
  finding (should-this-exist? / better-shape? / build-vs-reuse, from the analyse
  design lens) is real but **not broken**, so it travels the same tech-debt branch
  as the improvement lenses: Q2 No -> the Q5-Q7 test -> Ticketable-TD
  if it clears #484, else RR-TD; an unsettled design question is an Investigation.
  There is **no separate design bucket** — `Kind` records what surfaced a finding,
  not a new terminal home.

## Classification vs disposition (and where Investigation went)

This page is **classification**: what a finding is, fixed by rule. A finding's
**disposition** is its lifecycle state (open, closed, and so on) and is a
separate layer. It is **read from where the finding lives**, not stored as a
tag: board status for ticketed findings (surfaced by `apply_board_status`),
active-vs-Resolved section placement for rr-only findings, the Workbench Spem
item for investigations. See `method-bug-hunt-6-report.md`
§ Disposition (read, not stored).

**Investigation is not a bucket.** It is the "classification pending" state, used
when you cannot yet answer Q1 or Q2 without more evidence. It belongs to the
disposition layer and resolves into one of the six terminal buckets once the
evidence is in.
