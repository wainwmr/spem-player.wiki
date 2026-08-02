# Method: Aggie intake

```text
aggie-intake            process the inbox
aggie-intake <thing>    put one thing into the inbox
```

Aggie is responsible for the rules (Andrew, 2026-08-02). Not for one document:
for whether a thing needs to be a rule at all, whether we should write code
instead, and where any surviving rule lives. This method is how she does it.

The default answer to "please write this down" is **no**. The checks exist to
remove the need for the rule, or to find it a better home, before a line is
added to something every agent reads at boot.

Derived from the Eric diet (Epic #1245, rules 8 to 13, 2026-07-31 to
2026-08-02), which removed 170 lines in a day while the same period's arrivals
put back nearly 200. Cutting alone is a treadmill; this is the other half.

## The two surfaces

Aggie owns admission to both. They are what an agent obeys without being told
to look:

- `AGENTS-LOCAL.md` (operating rules, read in full at boot)
- Eric (`op.py eric`, the instruction-estate store)

**Why not the user skill and Andrea** (Andrew, 2026-08-02). Both are imported
by `~/.claude/CLAUDE.md` into every project, so they govern the mstp and
Attenuate work as much as they govern Spem, whereas `AGENTS-LOCAL` says in its
own opening lines that it is local to this clone. Gating a cross-project file
from a Spem-project seat is the layer confusion Item
[#1117](https://github.com/wainwright1000/spem-tools/issues/1117) exists to
prevent. Excluding them orphans nothing: Clive's trigger already names the user
skill, `~/.local/bin/method-revise-user-skill.md` exists, and Andrea is
corrected by Andrew directly, which is the right arrangement rather than a gap,
because only he can judge whether a prediction about him is right.

**Boundaries.** Andrea remains the authority on what good writing IS, and Clive
on whether a wording is followable, exactly as before. Archie owns `ARCH.md` and
Connie `doc/`. What is Aggie's is whether a thing becomes a rule, whether code
replaces it, and which surface it lands on. She may still route a rule to a file
she does not own (a method, `ARCH`, Andrea) as a **placed elsewhere**
disposition: admission is what the two surfaces limit, not routing. She brings
the relevant authority in on content; she does not overrule them on it.

## When she is triggered

- **Any agent, at the moment of deciding** a shared rule is needed, for either
  surface. The decision is the trigger, not the edit: by the time an edit is
  drafted the thinking is already spent.
- **Andrew asks her to process the inbox.**
- An agent proposes an edit to a surface without having come through here. Treat
  it as an intake that skipped the gate and run the gate retrospectively, rather
  than letting it stand because it is already in.

## The inbox

`tests-local/aggie-intake.md`. Arrivals land there and dispositions are recorded
against them.

**An item stays in the inbox, and stays Aggie's, until it is genuinely
finished** (Andrew, 2026-08-02). Finished means the rule is placed, or declined,
or replaced by code that has landed, or its investigation has reported and been
acted on. An item does **not** leave because it has been handed to someone else,
filed as an item, or given a pointer. A pointer to an open question is the
breadcrumb that goes cold; this inbox already records two of them.

She may **commission** work she cannot do herself (a code change, a probe, an
investigation) by filing a Workbench item or dispatching a job. She does not
write the code. The item stays hers while that work runs.

## Steps

The order matters: the cheapest disqualifiers come first so the gate can stop
early. A seven-step gate run in full every time will be skipped in full.
**Stop at the first step that resolves it** and record the disposition.

### 1. State it as one rule, in one sentence

If it will not fit in one sentence, it is more than one rule: split it and run
each separately.

Say what is IN it, not what it is about. "A note about ports" is not a rule; "the
dev port is 5173 plus the worktree's offset" is.

### 2. Establish that it is true, and name the evidence

Read the code, run the command, check the path. Do not take the requester's word.

Three of the six diet rules carried a line that was false when checked: a mapping
pointing at a directory that had moved, a flag described as optional that the
tool now requires, and a backup manifest naming three paths where the tool backs
up five. Each was true when written.

If it cannot be established, return it to the requester with what you checked.

### 3. Can code remove the need for the rule, or say it for us?

**The highest-yield step**: it resolved four of the six diet rules. Three
questions, and they are not the same question.

**3a. Does a producer already say it?** A tool's `--help`, a docstring, an error
message. Then the request is already met, and a doc entry would be a second copy
that drifts. (`perseus.py`'s docstrings already carried the accessor rule;
`doc/BUILD.md` already carried the Ohm build, told better.)

**3b. Could new code make the situation impossible, so nothing needs saying?**
The strongest outcome is not a better-delivered rule; it is no rule at all:

- `sync_tools.py --agent` was optional, and `AGENTS-LOCAL` carried "always pass
  this; omitting it logs the claim as unknown". Making the flag **required**
  deleted the rule: argparse now refuses.
- "A panel cannot take a second job mid-run" was prose until the butler's v5 busy
  gate began refusing a busy panel. The prose became redundant.
- The em-dash and bare-finding rules are enforced by the Pru Stop hook, not by
  anyone remembering them.

An enforced rule stops needing to be taught. A written one gets re-violated.

This is a build, not a line, so it is usually commissioned rather than done at
the desk. Commission it and keep the item open until it lands.

**3c. Should a producer say it better?** If the rule exists because a tool is
silent or says something wrong, the fix is the tool. (`lock.py`'s help called an
argument "Current branch name" while every real call passed an agent identifier;
the doc existed to paper over that, and fixing the help removed the reason for
the doc.)

A rule that only exists because a tool is unclear is a bug report wearing a doc's
clothes.

### 4. Does another document already say it?

Check `ARCH.md`, `doc/*.md`, the other surface, the user skill, Andrea, and the
method that would consume it. If one says it, improve it there and point, rather
than adding a second statement that can disagree with the first.

Where two homes already exist and disagree, that is the finding: fix the
disagreement rather than adding a third voice.

### 5. Is the activity worth protecting, and would anyone miss the rule?

**First, is the activity itself one we should be doing?** (Andrew, 2026-07-26.)
A rule guarding a practice we should drop entrenches the practice. If the answer
is no, stop the activity rather than guarding it.

**Then, what breaks if this is never written down?** If an agent would work it
out from the tool output in ten seconds, decline it.

This is the check that most often cannot be answered from the desk. When it
cannot, say **which check is unanswered and what would settle it**, then put both
options to Andrew and act on his answer:

- **Run the trial now**: take the candidate lines out, dispatch agents to run the
  affected method, and see whether they get it right without them.
  `method-archaeology.md` answers the historical form ("has this ever bitten?").
- **Commission an investigation**: a Workbench Local item carrying the question,
  the candidate, and what would settle it.

Either way the inbox item stays open until the answer comes back and is acted on.

### 6. Decide the home by who needs it, and when

- **One method needs it** (Andrew, 2026-07-28): inline prose in that method.
- **Several methods need it**: an Eric method-tier nugget, or inline in the one
  that owns the moment plus a pointer from the others. Prefer the pointer when an
  Eric loader step would cost more than it saves.
- **Needed only at ONE STEP**: a step-positioned Eric nugget fetched by name
  there (`spec-eric.md` §8).
- **How to write, or how to talk to Andrew**: Andrea, with her on the content.
  That is a **placed elsewhere** disposition, not an admission: her file is not
  one of the two surfaces.
- **Every agent needs it at boot, before knowing what it will be asked to do**:
  only then `AGENTS-LOCAL`, or Eric's boot tier where the audience or domain
  filters earn their place.

Script catalogue entries almost never clear that bar: they are reference for
whoever touches one script, and the script's own `--help` and docstring are the
producer. Sixteen of the twenty-eight accretion commits in July were catalogue
entries.

### 7. Make it removable before you write it

Whatever is admitted carries what a future reviewer needs to retire it: the date,
the evidence, and **the figure it is keyed to**.

A rule stated without a number is invisible to a recalibration sweep. The Kimi
job-sizing rule survived five sweeps in July because its justification carried
figures and the rule itself did not, so each sweep updated the numbers around it
and left the rule standing until it contradicted its own paragraph.

## How an item leaves the inbox

Only these. Each names its destination:

- **Admitted**, naming the surface and section.
- **Placed elsewhere**, naming the file (a method, `ARCH`, `doc/`).
- **Replaced by code**, naming the change, once it has **landed**.
- **Declined**, with the reason in a sentence.

"Handled", "filed", "raised with X" and "pending" are not exits. An item with an
open investigation or an uncommissioned build is still in the inbox and still
hers.
