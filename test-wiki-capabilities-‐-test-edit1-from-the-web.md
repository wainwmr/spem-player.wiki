# 🧪 Test Wiki Capabilities

<div style="padding: 15px; background: linear-gradient(90deg, #1a1a2e 0%, #16213e 100%); color: #e94560; border-left: 8px solid #e94560; border-radius: 0 8px 8px 0;">
<strong style="font-size: 1.2em;">DEMONSTRATION PAGE</strong><br>
Everything below is a working example, not a description.
Scroll down to see banners, layers, layouts, and navigation patterns in action.
</div>

---

## Breadcrumb

[Wiki Home](Home) > **Test Wiki Capabilities**

---

## Table of Contents

- [Status Banners](#status-banners)
- [Layered Information](#layered-information)
- [Two-Column Layout](#two-column-layout)
- [Floating See-Also Box](#floating-see-also-box)
- [Sequential Navigator](#sequential-navigator)
- [Collapsible Sections](#collapsible-sections)
- [Mermaid Diagram](#mermaid-diagram)
- [Code & Data](#code--data)
- [Badge Table](#badge-table)
- [What Does Not Work](#what-does-not-work)

---

## Status Banners

These would appear at the top of pages to tell users what they are looking at.

<div style="padding: 12px; margin-bottom: 12px; background-color: #fff3cd; border-left: 6px solid #ffc107; color: #856404;">
<strong>🔒 MIRRORED — DO NOT EDIT HERE</strong><br>
This document is copied from <code>AGENTS.md</code> in the main repo.
Edits made here will be overwritten on the next sync.
<a href="#" style="color: #856404; text-decoration: underline;">Edit the source file instead →</a>
</div>

<div style="padding: 12px; margin-bottom: 12px; background-color: #d1ecf1; border-left: 6px solid #17a2b8; color: #0c5460;">
<strong>✏️ WIKI NATIVE — EDIT FREELY</strong><br>
This document is authored and maintained in the wiki.
It is the canonical version. No upstream source exists.
</div>

<div style="padding: 12px; margin-bottom: 12px; background-color: #d4edda; border-left: 6px solid #28a745; color: #155724;">
<strong>📝 SCRATCHPAD — NO RULES</strong><br>
This page is informal. Anyone can edit. No review process. No consequences.
</div>

<div style="padding: 12px; margin-bottom: 12px; background-color: #f8d7da; border-left: 6px solid #dc3545; color: #721c24;">
<strong>🤖 AUTO-GENERATED — EDITS WILL BE LOST</strong><br>
This document is produced by a script. If you edit it, your changes disappear on the next run.
</div>

---

## Layered Information

Nested visual depth using blockquotes and coloured borders.

> <div style="padding: 10px; background-color: #f0f4f8; border-left: 4px solid #4a90e2;">
> <strong>Layer 1: Project Overview</strong><br>
> Spem Player is a browser-based practice tool for Tallis's 40-part motet.
>
> > <div style="padding: 10px; background-color: #e8f5e9; border-left: 4px solid #43a047;">
> > <strong>Layer 2: Component</strong><br>
> > The <code>music-canvas</code> custom element renders all 40 voices.
> >
> > > <div style="padding: 10px; background-color: #fff3e0; border-left: 4px solid #fb8c00;">
> > > <strong>Layer 3: Implementation Detail</strong><br>
> > > Uses Canvas 2D with HSL choir colours and pulse animations during playback.
> > > </div>
> > </div>
> </div>

---

## Two-Column Layout

<table style="width: 100%; border: none;">
<tr>
<td style="width: 48%; vertical-align: top; padding: 15px; background-color: #f6f8fa; border-radius: 8px;">

### 👤 Human Commands
- [boot](Method-Boot)
- [ticket](Method-Ticket)
- [specify](Method-Specify)
- [work](Method-Work)
- [publish](Method-Publish)
- [sync](Method-Sync)

</td>
<td style="width: 4%;"></td>
<td style="width: 48%; vertical-align: top; padding: 15px; background-color: #f6f8fa; border-radius: 8px;">

### 🤖 Agent Internals
- [Handover](Method-Handover)
- [Recover](Method-Recover)
- [Review Session Errors](Method-Review-Session-Errors)
- [Ensure Board Fields](Method-Ensure-Board-Fields)
- [Restructure Architecture](Method-Restructure-Architecture)

</td>
</tr>
</table>

---

## Floating See-Also Box

<div style="float: right; width: 220px; margin: 0 0 15px 15px; padding: 12px; background-color: #f6f8fa; border: 1px solid #d0d7de; border-radius: 6px; font-size: 0.9em;">
<strong style="color: #24292f;">See Also</strong>
<ul style="margin: 8px 0; padding-left: 18px; color: #0969da;">
<li><a href="Method-Boot">Boot Method</a></li>
<li><a href="Session-Startup">Session Startup</a></li>
<li><a href="Method-Handover">Handover</a></li>
<li><a href="Method-Bye">Bye</a></li>
</ul>
<hr style="border: none; border-top: 1px solid #d0d7de; margin: 8px 0;">
<em style="color: #656d76; font-size: 0.85em;">These four methods form the lifecycle of a session.</em>
</div>

This paragraph wraps around the floating box on wide screens. On mobile the box stacks above it. The box stays in view as you scroll because it is part of the document flow (not fixed positioning — that does not work in wikis). Still, it gives a sidebar feel without requiring an actual sidebar.

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus lacinia odio vitae vestibulum vestibulum. Cras venenatis euismod malesuada. Nullam ac odio ante. Sed vel quam at nunc tempor placerat. Proin tincidunt, nisl eget elementum euismod, libero nulla scelerisque sapien, ut hendrerit eros felis sit amet dolor.

<div style="clear: both;"></div>

---

## Sequential Navigator

<table style="width:100%; border-collapse: collapse; margin: 20px 0;">
<tr>
<td style="width:33%; padding: 12px; background-color: #f6f8fa; border: 1px solid #d0d7de; border-radius: 6px 0 0 6px; vertical-align: top;">
<strong style="color: #656d76;">← Previous</strong><br>
<a href="Method-Bug-Hunt-5-Ticket" style="font-size: 1.1em;">5: Ticket</a>
</td>
<td style="width:33%; padding: 12px; background-color: #ffffff; border-top: 1px solid #d0d7de; border-bottom: 1px solid #d0d7de; text-align: center; vertical-align: top;">
<strong style="color: #656d76;">↑ Up</strong><br>
<a href="Method-Bug-Hunt" style="font-size: 1.1em;">Bug Hunt</a>
</td>
<td style="width:33%; padding: 12px; background-color: #f6f8fa; border: 1px solid #d0d7de; border-radius: 0 6px 6px 0; text-align: right; vertical-align: top;">
<strong style="color: #656d76;">Next →</strong><br>
<a href="Method-Bug-Hunt-7-Tidy" style="font-size: 1.1em;">7: Tidy</a>
</td>
</tr>
</table>

---

## Collapsible Sections

Hide bulk until the user asks for it.

<details>
<summary><strong>📁 Show all 42 refactor reports</strong></summary>

- [refactor-common.ts](refactor-common.ts)
- [refactor-config.ts](refactor-config.ts)
- [refactor-index.ts](refactor-index.ts)
- [refactor-lily.ts](refactor-lily.ts)
- [refactor-MusicCanvas.ts](refactor-MusicCanvas.ts)
- [refactor-MusicControls.ts](refactor-MusicControls.ts)
- [refactor-MusicScore.ts](refactor-MusicScore.ts)
- ... (35 more)

</details>

<details>
<summary><strong>🔍 Show method checklist</strong></summary>

- [x] Write failing test
- [x] Make it pass
- [ ] Refactor
- [ ] Update wiki
- [ ] Run `delint`

</details>

---

## Mermaid Diagram

```mermaid
graph TD
    A[Boot] --> B{Handover exists?}
    B -->|Yes| C[Read handover]
    B -->|No| D[Run checks]
    C --> D
    D --> E[Report status]
    E --> F{Errors found?}
    F -->|Yes| G[Stop the line]
    F -->|No| H[Proceed with task]
```

---

## Code & Data

Syntax-highlighted blocks:

```typescript
// TypeScript: clamp bar values
function setBar(intbar: number): void {
  const clamped = Math.max(0, Math.min(intbar, barCount - 1));
  audio.currentTime = getTimeFromBar(clamped);
}
```

```python
# Python: board stats
import json
from pathlib import Path

def load_board() -> dict:
    return json.loads(Path("board.json").read_text())
```

Inline badges: <span style="background-color: #e3f2fd; color: #1565c0; padding: 2px 8px; border-radius: 12px; font-size: 0.85em; font-family: monospace;">v2.4.0</span> <span style="background-color: #fce4ec; color: #c2185b; padding: 2px 8px; border-radius: 12px; font-size: 0.85em; font-family: monospace;">P1</span> <span style="background-color: #e8f5e9; color: #2e7d32; padding: 2px 8px; border-radius: 12px; font-size: 0.85em; font-family: monospace;">merged</span>

---

## Badge Table

| Page | Type | Status | Priority |
|------|------|--------|----------|
| [Architecture](Architecture) | <span style="background-color: #d1ecf1; color: #0c5460; padding: 2px 6px; border-radius: 3px; font-size: 11px;">WIKI</span> | <span style="background-color: #e8f5e9; color: #2e7d32; padding: 2px 6px; border-radius: 3px; font-size: 11px;">CURRENT</span> | P2 |
| [AGENTS-LOCAL mirror](Agents-Local) | <span style="background-color: #fff3cd; color: #856404; padding: 2px 6px; border-radius: 3px; font-size: 11px;">MIRROR</span> | <span style="background-color: #fff3cd; color: #856404; padding: 2px 6px; border-radius: 3px; font-size: 11px;">STALE</span> | — |
| [Commands](Commands) | <span style="background-color: #d1ecf1; color: #0c5460; padding: 2px 6px; border-radius: 3px; font-size: 11px;">WIKI</span> | <span style="background-color: #e8f5e9; color: #2e7d32; padding: 2px 6px; border-radius: 3px; font-size: 11px;">CURRENT</span> | P1 |
| [I like it!](I-like-it!) | <span style="background-color: #d4edda; color: #155724; padding: 2px 6px; border-radius: 3px; font-size: 11px;">FREE</span> | <span style="background-color: #f8d7da; color: #721c24; padding: 2px 6px; border-radius: 3px; font-size: 11px;">DRAFT</span> | — |

---

## What Does Not Work

| Feature | Status | Note |
|---------|--------|------|
| External CSS | ❌ Stripped | Use inline styles only |
| JavaScript | ❌ Stripped | No `<script>` tags |
| Iframes | ❌ Stripped | No embeds |
| Custom fonts | ❌ Blocked | System fonts only |
| Forms / inputs | ⚠️ Rendered but dead | Buttons look real but do nothing |
| Wiki search | ⚠️ Weak | Use browser find or curated indexes |

---

<div style="padding: 15px; margin-top: 30px; background: linear-gradient(90deg, #16213e 0%, #1a1a2e 100%); color: #a0a0a0; border-radius: 8px; text-align: center; font-size: 0.9em;">
<strong style="color: #e94560;">Footer</strong><br>
<a href="Home" style="color: #a0a0a0;">Home</a> • <a href="Commands" style="color: #a0a0a0;">Commands</a> • <a href="Architecture" style="color: #a0a0a0;">Architecture</a> • <a href="Method-Boot" style="color: #a0a0a0;">Methods</a><br>
<em>This page intentionally violates every style guideline to show what is possible.</em>
</div>
