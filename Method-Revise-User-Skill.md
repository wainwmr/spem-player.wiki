# Method: Revise User Skill

```text
revise-user-skill
```

Slim down `~/.kimi/skills/user/SKILL.md` section by section. Reduce bloat, increase clarity, preserve critical value.

## Scope

Edit the user skill in place. Do not regenerate from a source file. The skill is the canonical document; heuristics are applied directly to it.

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
- Tool references that prevent known errors (`gh_project_helper.py` encoding).
- The intent behind a rule, even when tightening the wording.

## Steps

### 1. Read and measure

Read `user/SKILL.md`. Run `count_tokens.py` to establish a baseline.

### 2. Section-by-section walkthrough

Process the skill top to bottom: Communication → Working Practices → Commands → Reminder Mechanism → Sessions → System. Complete each section before moving to the next.

### 3. Invoke Bob and Clive

For each section, get verdicts from both personas.

- **Bob** (dev-coach): assesses methodology, redundancy, essential versus cruft, consolidation opportunities, and whether content belongs in this section.
- **Clive** (ai-coach): assesses clarity, agent-followability, whether instructions will actually change behaviour, and naming of failure modes.

**Protocol:**

- Heavy Bob → present Bob first, address his recommendations, then present Clive in the next turn.
- Light Bob → present both in one pass.

### 4. Propose concrete edits

Present before/after for each change. Include:

- What is being cut and why.
- What is being tightened and how.
- What is being moved and where.
- What is being reordered and the logic.

### 5. Wait for explicit confirmation

Do not mutate the file until the user approves, amends, or rejects the proposal. Acceptable approval signals: "yes", "do it", "ok", "approved", "proceed", or any instruction to apply the change.

### 6. Apply and measure

Apply the confirmed edits with `StrReplaceFile`. Run `count_tokens.py` again. Report the delta.

### 7. Resumption

If the session ends before the skill is fully revised, record the next unchecked section in the handover document. On resumption, pick up at that section.

## Edit tactics reference

**Redundant bullets** → Consolidate. Example: three tone bullets → one.

**Overloaded bullet** → Split. Example: "Direct tone; no compliments; disagree" → two bullets.

**Obvious examples** → Delete. Example: "UK English (colour, analyse)" → "UK English."

**Weak prohibition** → Strengthen. Example: "If ambiguous, ask" → "Ambiguity is a hard stop. Do not guess."

**Flat list > 8 items** → Subcategorise. Example: Working Practices → Interaction, State, Style, Methodology.

**Wrong section** → Move. Example: permission-logging from Communication to Working Practices.

**Covered by method** → Delete subsection. Example: Plan Approval → plan mode; Step-by-step → walkthrough.

**Unenforceable rule** → Delete. Example: "No time estimates" (problem never occurs).
