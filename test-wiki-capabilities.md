# Test Wiki Capabilities

This page is a scratchpad demonstrating what we can do with the GitHub wiki to solve our structural, navigational, and editorial problems.

---

## Problem 1: We have too many pages in a flat list

### Solution A: Use directories (sort of)

GitHub wikis do support subdirectories if you clone the wiki repo locally.
You create folders like `methods/`, `architecture/`, `refactor/`, etc.
Pages then have URLs like `wiki/methods/ticket` instead of `wiki/Method-Ticket`.

However, the web UI "Pages" list still shows them flat.
So directories help with:
- organisation in git
- URL readability
- local mental model

But they do NOT fix the web UI list.

### Solution B: Custom sidebar navigation

Create a file called `_Sidebar.md` in the wiki root.
It appears on EVERY page and can have its own structure.

Example sidebar structure we could use:

```markdown
### Spem Player Wiki

**Quick Start**
- [Home](Home)
- [Session Startup](Session-Startup)
- [Commands](Commands)

**Methods**
- [Boot](Method-Boot)
- [Ticket](Method-Ticket)
- [Specify](Method-Specify)
- [Work](Method-Work)
- [Publish](Method-Publish)
- [Bug Hunt](Method-Bug-Hunt)

**Architecture**
- [Overview](Architecture)
- [Canvas](Architecture-Canvas)
- [Controls](Architecture-Controls)
- [Scores](Architecture-Scores)

**Refactor Reports**
- [All Reports](File-Mappings)
- [TypeScript Core](refactor-common.ts)
- [Tests](refactor-canvas.test.ts)

**Reference**
- [User Preferences](user)
- [Bob (dev-coach)](dev-coach)
- [Clive (ai-coach)](ai-coach)
```

### Solution C: Per-page footers

Create `_Footer.md` for cross-cutting links:

```markdown
[Home](Home) | [Commands](Commands) | [Architecture](Architecture) | [All Methods](Method-Boot)
```

### Solution D: Hub-and-spoke pages

Instead of linking 40 refactor reports from Home, have Home link to 5 hub pages, each linking to 8 reports.

---

## Problem 2: Navigation is hard

### Solution A: In-page tables of contents

Use the `[[_TOC_]]` magic token (GitHub supports this in wikis) or manual anchors.

### Solution B: Breadcrumb-style headers

At the top of every sub-page, put:

```markdown
[Wiki Home](Home) > [Methods](Method-Boot) > **Ticket**
```

### Solution C: Tag-based grouping with badges

Since we cannot do real tags, use consistent keyword headers:

```markdown
Tags: `#method` `#boot` `#required`
```

Then use the wiki search (which is just Ctrl+F across pages, sadly).

### Solution D: Navigation boxes with HTML tables

<table style="width:100%; border: 1px solid #444; background-color: #1a1a2e;">
<tr>
<td style="width:33%; padding: 10px; vertical-align: top;">
<strong>Prev</strong><br>
<a href="Method-Bug-Hunt-5-Ticket">5: Ticket</a>
</td>
<td style="width:33%; padding: 10px; text-align: center; vertical-align: top;">
<strong>Up</strong><br>
<a href="Method-Bug-Hunt">Bug Hunt</a>
</td>
<td style="width:33%; padding: 10px; text-align: right; vertical-align: top;">
<strong>Next</strong><br>
<a href="Method-Bug-Hunt-7-Tidy">7: Tidy</a>
</td>
</tr>
</table>

### Solution E: Expanding sections to hide bulk

Use `<details>` tags to collapse long lists:

<details>
<summary>Click to show all 42 refactor reports</summary>

- [refactor-common.ts](refactor-common.ts)
- [refactor-config.ts](refactor-config.ts)
- [refactor-index.ts](refactor-index.ts)
- ... (40 more)

</details>

---

## Problem 3: Pages have different editorial statuses

We have three kinds of pages. We need users to know WHICH kind they are looking at.

### Visual indicator system using HTML blocks

GitHub wikis allow basic inline styles. We can put a banner at the top of every page.

---

<div style="padding: 12px; background-color: #fff3cd; border-left: 6px solid #ffc107; color: #856404;">
<strong>Status: Mirrored Source of Truth</strong><br>
This document is copied from <code>AGENTS.md</code> in the main repo.
Edits made here will be overwritten on the next sync.
Edit the source file instead.
</div>

---

<div style="padding: 12px; background-color: #d1ecf1; border-left: 6px solid #17a2b8; color: #0c5460;">
<strong>Status: Wiki Native Authority</strong><br>
This document is authored and maintained in the wiki.
It is the canonical version. Edit freely.
</div>

---

<div style="padding: 12px; background-color: #d4edda; border-left: 6px solid #28a745; color: #155724;">
<strong>Status: Community / Scratchpad</strong><br>
This page is informal. Anyone can edit. No process required.
</div>

---

<div style="padding: 12px; background-color: #f8d7da; border-left: 6px solid #dc3545; color: #721c24;">
<strong>Status: Downstream Consumer</strong><br>
This document is generated from another source (e.g. a script).
If you edit it, your changes will be lost when the generator runs again.
</div>

---

### Compact badge approach (for tight spaces)

For inline use in lists or tables:

| Page | Status |
|------|--------|
| [Architecture](Architecture) | <span style="background-color: #d1ecf1; color: #0c5460; padding: 2px 6px; border-radius: 3px; font-size: 12px;">WIKI AUTHORITY</span> |
| [AGENTS.md mirror](Agents-Local) | <span style="background-color: #fff3cd; color: #856404; padding: 2px 6px; border-radius: 3px; font-size: 12px;">MIRRORED</span> |
| [Scratch Notes](I-like-it!) | <span style="background-color: #d4edda; color: #155724; padding: 2px 6px; border-radius: 3px; font-size: 12px;">FREE EDIT</span> |

---

## Problem 4: Formatting is extremely basic

### We can use more Markdown features

#### 1. Definition lists (HTML)

<dl>
<dt><strong>TDD</strong></dt>
<dd>Test-Driven Development. Write the test first.</dd>
<dt><strong>YAGNI</strong></dt>
<dd>You Aren't Gonna Need It. Don't build speculative abstractions.</dd>
</dl>

#### 2. Blockquotes with attribution

> "Default to Test-Driven Development for all bug fixes and features."
>
> — Bob, dev-coach skill

#### 3. Task lists with state

- [x] Write failing test
- [x] Make it pass
- [ ] Refactor
- [ ] Update wiki

#### 4. Code blocks with language tags

```typescript
// TypeScript example
function clamp(n: number, min: number, max: number): number {
  return Math.max(min, Math.min(max, n));
}
```

```python
# Python example
def hello():
    print("world")
```

#### 5. Mermaid diagrams (GitHub supports these!)

```mermaid
graph TD
    A[Boot] --> B{Handover exists?}
    B -->|Yes| C[Read handover]
    B -->|No| D[Run checks]
    C --> D
    D --> E[Report]
```

#### 6. Emoji as visual shortcuts

| Emoji | Meaning |
|-------|---------|
| :warning: | Warning / Mirrored doc |
| :pencil: | Editable wiki page |
| :robot: | Auto-generated |
| :lock: | Source of truth elsewhere |
| :white_check_mark: | Completed |
| :construction: | Work in progress |

> Note: On GitHub these render as actual emoji images.

---

## Bonus: Advanced navigation patterns

### Pattern: The "See Also" floating box

<div style="float: right; width: 250px; margin: 0 0 10px 10px; padding: 10px; background-color: #f6f8fa; border: 1px solid #e1e4e8; border-radius: 6px;">
<strong>See Also</strong>
<ul style="margin: 5px 0; padding-left: 20px;">
<li><a href="Method-Boot">Boot Method</a></li>
<li><a href="Session-Startup">Session Startup</a></li>
<li><a href="Method-Handover">Handover</a></li>
</ul>
</div>

This box floats right on wide screens. (On narrow/mobile it stacks normally.)

### Pattern: Multi-column layout using tables

<table style="width: 100%;">
<tr>
<td style="width: 50%; vertical-align: top; padding-right: 10px;">

### For Humans
- [Commands](Commands)
- [User Preferences](user)
- [Session Startup](Session-Startup)

</td>
<td style="width: 50%; vertical-align: top; padding-left: 10px; border-left: 1px solid #ccc;">

### For Agents
- [Bob (dev-coach)](dev-coach)
- [Clive (ai-coach)](ai-coach)
- [Kimi Limitations](Kimi-Limitations)

</td>
</tr>
</table>

### Pattern: Directory-tree style listing

```text
Wiki/
├── Home.md
├── Commands.md
├── Session-Startup.md
├── methods/
│   ├── boot.md
│   ├── ticket.md
│   ├── specify.md
│   └── work.md
├── architecture/
│   ├── overview.md
│   ├── canvas.md
│   └── controls.md
└── refactor/
    ├── common-ts.md
    └── MusicCanvas-ts.md
```

### Pattern: Auto-generated index with descriptions

| Page | What it is | Status |
|------|-----------|--------|
| [Architecture](Architecture) | High-level system overview | :pencil: Wiki native |
| [Architecture-Canvas](Architecture-Canvas) | Canvas component deep-dive | :pencil: Wiki native |
| [AGENTS-LOCAL mirror](Agents-Local) | Local agent instructions | :warning: Mirrored from repo |
| [File Mappings](File-Mappings) | Which refactor report owns which file | :pencil: Wiki native |

---

## What does NOT work in GitHub wikis

Keep expectations realistic:

- :x: External CSS files (no `<link rel="stylesheet">`)
- :x: JavaScript (`<script>` tags are stripped)
- :x: Custom fonts (unless via images)
- :x: Iframes
- :x: Form inputs (buttons, text fields are rendered but not functional)
- :x: Wiki does not have a built-in search that works well across pages

---

## Proposed next steps

1. **Create `_Sidebar.md`** with a curated tree (not alphabetical vomit)
2. **Create `_Footer.md`** with minimal cross-links
3. **Pick 3 banner colours** and apply them consistently:
   - Yellow = mirrored / do not edit
   - Blue = wiki native / edit freely
   - Green = scratchpad / no rules
4. **Reorganise Home.md** to be a hub with collapsed sections, not a flat scroll
5. **Move refactor reports into a `refactor/` folder** (requires local git clone of wiki)
6. **Add Mermaid diagrams** to Architecture pages
7. **Add "See Also" boxes** to related method pages

---

*This page intentionally breaks style guidelines to show raw capability.*
