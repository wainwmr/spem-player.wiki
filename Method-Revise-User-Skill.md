# Method: Revise User Skill

```text
revise-user-skill
```

Slim down `~/.kimi/skills/user/SKILL.md` section by section. Reduce bloat, increase clarity, preserve critical value.

## Scope

Edit the user skill in place. Do not regenerate from a source file. The skill is the canonical document; heuristics are applied directly to it.

## End-of-step checkpoints (T18)

Every numbered step ends with a checkpoint — its last action is

```console
python ~/.local/bin/lock.py update <AGENT> --method revise-user-skill --from-step "<n-1 Title>" --to-step "<n Title>"
```

Run entry and loop re-entry use the re-init form (`--step "<n Title>"`, no
`--from-step`/`--to-step`).

**Lock discipline.** This method claims the workspace lock in step 1 and holds
it through step 7 (the shared skill file write). Steps 8 and 9 are lockless
(they operate on per-agent memory files).

Apply the yield-between-rounds pattern during the section walkthrough: release
the lock immediately before pausing for user input, reclaim before presenting
the next round. Update the `--step` label to the current step and section so
peers see live position.

**On failure, do not checkpoint.** If a step fails part-way, do **not** run its
checkpoint. Fix and re-run.

All `python ~/.local/bin/lock.py` calls are conditional on `~/.local/bin/lock.py`
existing. If it does not exist, skip those lines and proceed.

## Principles

### What gets cut

- **Obvious examples.** "UK English." is enough; "(colour, analyse, centre)" is training-wheel cruft.
- **Redundant phrasing.** Three bullets saying the same thing in different words become one.
- **Unnecessary subsections.** If a method file covers the same ground (plan mode, walkthrough), delete the subsection and reference the method from Commands instead.
- **Rules that solve non-problems.** If the behaviour never occurs, the rule is noise.
- **Overlap across sections.** A rule should live in one place only.

### How to shorten

- Replace paragraphs with sentences, sentences with phrases.
- Use imperative voice: "Be concise." not "Answers should be concise."
- Self-demonstrate the rule: the "Be concise" bullet itself should be concise.
- Drop filler: "when referencing academic research", "unless in exceptional circumstances".
- Merge related bullets rather than listing them separately.

### How to sort bullets

Order by fundamentality, not by topic:

1. User context (who this is for)
2. Core attitude and process (disagree, ambiguity, inferred intent)
3. Output quality (tone, concise, no summaries, depth)
4. Language mechanics (UK English, em-dashes, citations)
5. Big-picture approach (devil's advocate, methodology)

The idea is that the agent reads the most important rules first, before context window pressure degrades later instructions.

### How to strengthen instructions

- **Name failure modes explicitly.** "Inferring intent" and "ambiguity is a hard stop" are visible to the agent; "ask if unclear" is not.
- **Close the escape hatch.** "Do not guess" is stronger than "ask before proceeding."
- **Distinguish good proactive from bad.** "When debugging code, trying alternatives is expected" permits useful behaviour while prohibiting the harmful kind.
- **Make prohibitions explicit.** Suggestions are ignored; commands are followed.

### What to keep

- Non-obvious failure modes.
- Format examples that specify exact syntax (Harvard "Author, Year").
- Tool references that prevent known errors (`gh_safe_post.py` for free-text posts).
- The intent behind a rule, even when tightening the wording.

### How to place a new rule

When considering content for addition (whether from memory, from session
feedback, or proposed by Bob or Clive), apply these checks in order before
writing the bullet:

1. **Scope check.** Cross-project → user skill. Spem-specific tooling,
   workflow, or convention → `AGENTS-LOCAL.md`. Method-specific →
   the relevant method file. Place at the narrowest scope that fits.
2. **Overlap check.** Scan the target file for a rule that shares the same
   principle. If found, broaden the existing rule's trigger conditions to
   absorb the new case, rather than adding a parallel bullet. Duplicates
   erode trust in the document.
3. **Generality check.** Strip caveats that anchor the rule to a current
   agent's capabilities ("Claude-specific", "Kimi cannot do X"). Describe
   behaviour, not implementation states. Tools evolve; gaps close. A rule
   scoped to today's capabilities is noise next month.
4. **One-in-one-out check.** Every addition pairs with a removal,
   merger, or broadening of an existing rule. If no offset is available,
   the new content probably belongs in memory or a method, not the
   canonical document. Merging the new content into an existing related
   bullet often satisfies this without losing clarity.

## Steps

### 1. Read and measure

Claim the workspace:

```console
python ~/.local/bin/lock.py claim <AGENT> <AGENT> --method revise-user-skill --step "1 Read and measure" --interval 1 --timeout 290
```

Read `user/SKILL.md`. Run `python ~/.local/bin/count_tokens.py <file>` to establish a baseline.

```console
python ~/.local/bin/lock.py update <AGENT> --method revise-user-skill --step "1 Read and measure"
```

### 2. Section-by-section walkthrough

Process the skill top to bottom: Writing for Andrew (a pointer to the andrea skill) → Working Practices → Commands → Reminder Mechanism → Sessions → System. Complete each section before moving to the next.

```console
python ~/.local/bin/lock.py update <AGENT> --method revise-user-skill --from-step "1 Read and measure" --to-step "2 Section-by-section walkthrough"
```

### 3. Invoke Bob and Clive

For each section, first present the current section text verbatim. Then get verdicts from both personas.

- **Bob** (dev-coach): assesses methodology correctness, development practices (testing, git, commits, workflow), and whether content belongs in this section. Does not comment on phrasing, redundancy, or concision — those are Clive's domain.
- **Clive** (ai-coach): assesses clarity, agent-followability, whether instructions will actually change behaviour, naming of failure modes, redundancy, and concision. Does not comment on methodology choices, git strategy, or development practices — those are Bob's domain.

Both personas should produce concrete recommendations, not just assessments. Present Bob's recommendations under a **Bob** heading with labels (A, B, C...) and Clive's recommendations under a **Clive** heading with their own labels. The user can respond by letter.

```console
python ~/.local/bin/lock.py update <AGENT> --method revise-user-skill --from-step "2 Section-by-section walkthrough" --to-step "3 Invoke Bob and Clive"
```

On subsequent sections, use the re-init form:

```console
python ~/.local/bin/lock.py update <AGENT> --method revise-user-skill --step "3 Invoke Bob and Clive"
```

### 4. Recommendations

After presenting Bob and Clive's input, synthesise a **Recommendations** section: a consolidated labelled list of concrete proposed changes. This is the most useful output for the user and the basis for step 5.

```console
python ~/.local/bin/lock.py update <AGENT> --method revise-user-skill --from-step "3 Invoke Bob and Clive" --to-step "4 Recommendations"
```

### 5. Propose concrete edits

Present before/after for each change. Include:

- What is being cut and why.
- What is being tightened and how.
- What is being moved and where.
- What is being reordered and the logic.

```console
python ~/.local/bin/lock.py update <AGENT> --method revise-user-skill --from-step "4 Recommendations" --to-step "5 Propose concrete edits"
```

### 6. Wait for explicit confirmation

Do not mutate the file until the user approves, amends, or rejects the proposal. Acceptable approval signals: "yes", "do it", "ok", "approved", "proceed", or any instruction to apply the change.

After confirming individual changes for a section, present the full proposed section text. Ask Clive for sign-off, specifically: (a) are these clear, consistent and non-conflicting, (b) are there conflicts or overlaps with rules in other sections, (c) do any of these deserve to be moved? Get explicit user sign-off before moving to the next section.

Accumulate all confirmed changes across sections. Apply in a single edit at step 7.

```console
python ~/.local/bin/lock.py update <AGENT> --method revise-user-skill --from-step "5 Propose concrete edits" --to-step "6 Wait for explicit confirmation"
```

### 7. Apply and measure

Apply the confirmed edits with `StrReplaceFile`. Run `python ~/.local/bin/count_tokens.py <file>` again. Report the delta.

Release the workspace:

```console
python ~/.local/bin/lock.py release
```

```console
python ~/.local/bin/lock.py update <AGENT> --method revise-user-skill --from-step "6 Wait for explicit confirmation" --to-step "7 Apply and measure"
```

### 8. Reconcile with memories (Claude only)

Go through the finalised skill section by section. For each section, compare
against the relevant memory files in the project memory directory (derive
the path from your working directory — see step 8 of `method-handover.md`
for the derivation rule).

The skill is the master source — do not silently overwrite it with memory content. But memories may contain golden content discovered through experience that has not yet made it into the skill. The reconciliation is interactive: present each conflict or gap to the user and decide together. Every conflict must be resolved — do not skip.

After each conflict is resolved, update the relevant memory file to match the decision: remove stale entries, correct outdated facts, or note that golden content was incorporated into the skill.

#### Memory triage heuristics

Classify each memory file by where its content actually belongs:

- **Already in the canonical document** (skill, `AGENTS-LOCAL.md`, or a
  method file): the memory is now noise. Delete after confirming the
  canonical version is current.
- **Should be in the canonical document but is not:** propose the addition
  using the "How to place a new rule" checks above. On approval, add and
  delete the memory.
- **Spem-specific (workflow, tooling, conventions):** move to
  `AGENTS-LOCAL.md` or the relevant method file, then delete the memory.
- **Method-specific (step procedure, tool quirk inside one method):** move
  to that method file, then delete the memory.
- **Genuinely supplementary** (deep examples, situational technique,
  multi-paragraph rationale that would bloat the skill): keep as memory.
- **Stale, contradicted, or referencing removed features:** delete.

Memories with `name: ""` or missing frontmatter fields are bugs in the
memory itself — fix on the way past. Present a single labelled summary
table of the triage to the user before mutating; let the user redirect.

```console
python ~/.local/bin/lock.py update <AGENT> --method revise-user-skill --from-step "7 Apply and measure" --to-step "8 Reconcile with memories"
```

### 9. Resumption

If the session ends before the skill is fully revised, record the next unchecked section in the handover document. On resumption, pick up at that section.

```console
python ~/.local/bin/lock.py update <AGENT> --method revise-user-skill --from-step "8 Reconcile with memories" --to-step "9 Resumption"
```

## Edit tactics reference

**Redundant bullets** → Consolidate. Example: three tone bullets → one.

**Overloaded bullet** → Split. Example: "Direct tone; no compliments; disagree" → two bullets.

**Obvious examples** → Delete. Example: "UK English (colour, analyse)" → "UK English."

**Weak prohibition** → Strengthen. Example: "If ambiguous, ask" → "Ambiguity is a hard stop. Do not guess."

**Flat list > 8 items** → Subcategorise. Example: Working Practices → Interaction, State, Style, Methodology.

**Wrong section** → Move. Example: permission-logging from Communication to Working Practices.

**Covered by method** → Delete subsection. Example: Plan Approval → plan mode; Step-by-step → walkthrough.

**Unenforceable rule** → Delete. Example: "No time estimates" (problem never occurs).
