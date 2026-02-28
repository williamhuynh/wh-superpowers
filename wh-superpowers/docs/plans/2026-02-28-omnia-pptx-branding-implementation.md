# wh-superpowers Package & Omnia PPTX Branding Skill — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Create the `wh-superpowers` Claude Code skills package with its first skill (`omnia-pptx-branding`) that applies Omnia brand guidelines when creating or validating PowerPoint slides.

**Architecture:** A Claude Code plugin following the superpowers pattern — `.claude-plugin/plugin.json` for registration, skills in `skills/<name>/SKILL.md`. The branding skill uses a companion `omnia-brand-config.md` file for raw brand specs, keeping logic and data separate.

**Tech Stack:** Claude Code plugin system, Markdown with YAML frontmatter, no code dependencies.

---

## Task 1: Create plugin registration

**Files:**
- Create: `wh-superpowers/.claude-plugin/plugin.json`

**Step 1: Create the plugin.json file**

```json
{
  "name": "wh-superpowers",
  "description": "Custom skills for consulting, branding, and presentation workflows",
  "version": "1.0.0",
  "author": "William Huynh",
  "license": "MIT"
}
```

**Step 2: Verify the file exists and is valid JSON**

Run: `cat wh-superpowers/.claude-plugin/plugin.json | python -m json.tool`
Expected: Pretty-printed JSON output with no errors.

**Step 3: Commit**

```bash
git add wh-superpowers/.claude-plugin/plugin.json
git commit -m "feat: add plugin.json for wh-superpowers package registration"
```

---

## Task 2: Create omnia-brand-config.md

**Files:**
- Create: `wh-superpowers/skills/omnia-pptx-branding/omnia-brand-config.md`
- Reference: `C:\Omnia\ai-strategy\workingfiles\omnia-brand-guidelines.md`

**Step 1: Create the brand config file**

This file is a cleaned-up version of the existing Omnia brand guidelines, restructured for quick AI consumption. Read the source file at `C:\Omnia\ai-strategy\workingfiles\omnia-brand-guidelines.md` and create `omnia-brand-config.md` with the following sections in order:

1. **Colour Palette** — Primary colours table (Dark Green `#1C4844`, Cream `#F6F2EA`, Black `#000000`, White `#FFFFFF`) and accent colours table (Bright Green `#56AE1F`, Sage `#A2C3A8`, Light Lime `#DEF49F`, Golden Yellow `#FFD470`, Coral Orange `#FF7456`). Include theme colour mapping (dk1, lt1, dk2, lt2) and the CSS variables quick reference block.

2. **Typography** — Font families table (Trebuchet MS for headings, Segoe UI for body), font sizes table (32pt large title, 21pt standard title, 16pt subtitle, 12pt callout, 10.5pt body level 1, 9pt body text, 6.75pt small labels, 5.25pt slide number), and text styling conventions.

3. **Layout Specifications** — Slide dimensions (16:9, 10" x 5.625"), logo placement table (position and size in EMUs and inches), content margins for title placeholder, body placeholder, and slide number placeholder, and safe zones.

4. **Design Elements** — Background specs (Cream `#F6F2EA` solid fill), shape/line defaults (widths in EMUs), and shadow effect specs.

5. **Paragraph & List Formatting** — Spacing rules (6pt after paragraph), bullet styles per level.

6. **Slide Layout Patterns** — Title slide layout (positions, sizes), standard content slide layout, and title-and-content layout. Include common shape usage (rounded rectangles, teardrops, ovals, lines) and typical element sizes.

7. **Australian English** — Spelling conventions: -ise/-isation, -our, -re, -gramme, licence/license, practice/practise. Include examples.

8. **Slide Design Rules** — All 6 rules from the source:
   - Title size dominance (no body text larger than title)
   - Title font size consistency across slides
   - Title length (max 2 lines, no full stop)
   - Body font size consistency
   - Title placement consistency (0.68" from left, 0.38" from top)
   - Negative space (breathing room, split if needed)

Changes from source file:
- Remove the "Extracted from" metadata header
- Remove the "Template Family Info" section (not useful for AI)
- Remove the "Media Assets" section (paths are template-specific)
- Remove the "Notes for Template Usage" section (merge relevant points into their respective sections)
- Keep all measurement data, colour codes, and positioning specs exactly as-is

**Step 2: Verify the file is complete**

Check that the file contains all 8 sections by scanning for the headers.

Run: `grep "^## " wh-superpowers/skills/omnia-pptx-branding/omnia-brand-config.md`
Expected: 8 section headers covering colour, typography, layout, design elements, paragraph formatting, slide layouts, Australian English, and slide design rules.

**Step 3: Commit**

```bash
git add wh-superpowers/skills/omnia-pptx-branding/omnia-brand-config.md
git commit -m "feat: add Omnia brand configuration reference for PPTX skill"
```

---

## Task 3: Create SKILL.md

**Files:**
- Create: `wh-superpowers/skills/omnia-pptx-branding/SKILL.md`

**Step 1: Create the skill file**

```markdown
---
name: omnia-pptx-branding
description: Use when creating, modifying, or reviewing PowerPoint slides for Omnia - applies brand guidelines for colours, typography, layout, and Australian English conventions
---

# Omnia PowerPoint Branding

## Overview

Applies Omnia AI Decisions brand guidelines to all PowerPoint work. Ensures consistent colours, typography, layout positioning, and Australian English across slide creation and review.

## When to Use

Activate this skill when ANY of these apply:
- Creating or building PowerPoint slides for Omnia
- Writing python-pptx code for Omnia presentations
- Reviewing or validating existing Omnia slides or pptx code
- Modifying content in an Omnia slide deck
- User mentions Omnia presentations, decks, or slides

Do NOT use for:
- Non-Omnia presentations
- General document formatting (Word, PDF)
- Web/UI design work

## Brand Configuration

**REQUIRED FIRST STEP:** Before any generation or validation work, read the companion brand configuration file:

```
Read file: omnia-brand-config.md (in this skill's directory)
```

This file contains all colour codes, font specifications, layout positions (in EMUs and inches), slide patterns, Australian English rules, and design principles. You MUST reference this file — do not rely on memory for specific values.

## Generation Rules

When CREATING slides or writing python-pptx code, follow these rules in order:

### 1. Colours
- Use theme colours from the config (accent1, lt2, etc.) when possible
- If hard-coding: use exact hex values from the config — never approximate
- Background: Cream `#F6F2EA` (solid fill, no gradients on standard slides)
- Headers/emphasis: Dark Green `#1C4844`
- Body text: Black `#000000`
- Use accent colours sparingly and per their designated usage

### 2. Typography
- Titles: Trebuchet MS (bold or regular)
- Body text: Segoe UI (regular or light)
- Never mix these — no other fonts
- Use the exact point sizes from the config for each element type
- In python-pptx: remember font sizes use Pt() and EMU conversions

### 3. Layout
- Use the exact EMU positions from the config for title, body, logo, and slide number placeholders
- Title position on standard slides: 0.68" from left, 0.38" from top
- Logo: bottom right corner, never obscured
- Respect safe zones from the config

### 4. Slide Design Rules
- Title must be the largest text on the slide
- Same title font size across all standard content slides
- Titles: max 2 lines, no full stop at end
- Consistent body font sizes across slides
- Consistent title placement across standard slides
- Prioritise negative space — split content across slides rather than cramming

### 5. Language
- All content in Australian English
- -ise/-isation (not -ize/-ization)
- -our (not -or): colour, behaviour, favour
- -re (not -er): centre, metre
- licence (noun), license (verb)
- practice (noun), practise (verb)

### 6. Self-Check
Before presenting output, verify against the Validation Checklist below.

## Validation Checklist

When REVIEWING existing slides or pptx code, check each category and report findings grouped by severity.

### Critical (must fix)
- [ ] Wrong font families used (not Trebuchet MS / Segoe UI)
- [ ] Wrong brand colours (hex values not in the palette)
- [ ] American English spellings (-ize, -or, -er)
- [ ] Missing or incorrectly positioned logo

### Important (should fix)
- [ ] Body text larger than slide title
- [ ] Title font sizes varying between standard slides
- [ ] Title placement inconsistent across slides
- [ ] Titles longer than 2 lines or ending in full stop
- [ ] Body font sizes varying unnecessarily between slides
- [ ] Gradient backgrounds on standard slides

### Minor (consider fixing)
- [ ] Insufficient negative space (content feels cramped)
- [ ] Suboptimal use of accent colours
- [ ] Inconsistent paragraph spacing
- [ ] Shape styles deviating from defaults (line widths, effects)

### Reporting Format

Present validation results as:

```
## Brand Compliance Review

### Critical Issues
- [issue description + location + fix]

### Important Issues
- [issue description + location + fix]

### Minor Issues
- [issue description + location + fix]

### Compliant
- [list what passes]
```

Do NOT auto-fix. Present findings and ask the user how to proceed.

## Common Mistakes

| Mistake | Correct Approach |
|---------|-----------------|
| Using Arial or Calibri | Trebuchet MS for titles, Segoe UI for body |
| Hard-coding `#1C4844` everywhere | Use it for headers/emphasis only, not body text |
| American English "organization" | Australian English "organisation" |
| Title says "Overview." with full stop | Remove the full stop: "Overview" |
| Cramming 8 bullets on one slide | Split across 2 slides with breathing room |
| Different title sizes per slide | Pick one size (e.g., 21pt) and use it consistently |
| Placing logo top-left | Logo goes bottom-right per brand guidelines |
| Using RGBColor without checking | Always cross-reference hex values against the config |

## python-pptx Quick Reference

When writing python-pptx code, use these constants:

```python
from pptx.util import Inches, Pt, Emu
from pptx.dml.color import RGBColor

# Brand colours
OMNIA_DARK_GREEN = RGBColor(0x1C, 0x48, 0x44)
OMNIA_CREAM = RGBColor(0xF6, 0xF2, 0xEA)
OMNIA_BRIGHT_GREEN = RGBColor(0x56, 0xAE, 0x1F)
OMNIA_SAGE = RGBColor(0xA2, 0xC3, 0xA8)
OMNIA_LIME = RGBColor(0xDE, 0xF4, 0x9F)
OMNIA_GOLD = RGBColor(0xFF, 0xD4, 0x70)
OMNIA_CORAL = RGBColor(0xFF, 0x74, 0x56)

# Slide dimensions (16:9)
SLIDE_WIDTH = Inches(10)
SLIDE_HEIGHT = Inches(5.625)

# Standard title position
TITLE_LEFT = Inches(0.68)
TITLE_TOP = Inches(0.38)

# Fonts
FONT_TITLE = "Trebuchet MS"
FONT_BODY = "Segoe UI"
```

Refer to `omnia-brand-config.md` for complete EMU values and all layout positions.
```

**Step 2: Verify frontmatter is valid**

Check that the SKILL.md starts with valid YAML frontmatter containing `name` and `description` fields, and that the total frontmatter is under 1024 characters.

Run: `head -4 wh-superpowers/skills/omnia-pptx-branding/SKILL.md`
Expected: Lines showing `---`, `name: omnia-pptx-branding`, `description: Use when...`, `---`

**Step 3: Commit**

```bash
git add wh-superpowers/skills/omnia-pptx-branding/SKILL.md
git commit -m "feat: add omnia-pptx-branding skill with generation rules and validation checklist"
```

---

## Task 4: Clean up package root

**Files:**
- Remove: `wh-superpowers/package.json` (existing MUI/React package.json — not relevant to a skills package)
- Remove: `wh-superpowers/package-lock.json` (not needed)
- Remove: `wh-superpowers/node_modules/` (not needed)
- Remove: `wh-superpowers/src/` (empty directory, not needed)
- Remove: `wh-superpowers/frontend/` (empty directory, not needed)
- Remove: `wh-superpowers/summaries` and `wh-superpowers/summaries.csv` (not relevant)

**Step 1: Remove unnecessary files and directories**

```bash
rm -rf wh-superpowers/package.json wh-superpowers/package-lock.json wh-superpowers/node_modules wh-superpowers/src wh-superpowers/frontend wh-superpowers/summaries wh-superpowers/summaries.csv
```

**Step 2: Verify clean state**

Run: `ls -la wh-superpowers/`
Expected: Only `.claude/`, `.claude-plugin/`, `docs/`, `skills/`, and `.git/` remain.

**Step 3: Commit**

```bash
git add -A
git commit -m "chore: remove unused files from previous project scaffold"
```

---

## Task 5: Add README and LICENSE

**Files:**
- Create: `wh-superpowers/README.md`
- Create: `wh-superpowers/LICENSE`

**Step 1: Create README.md**

```markdown
# wh-superpowers

Custom Claude Code skills package for consulting, branding, and presentation workflows.

## Skills

| Skill | Description |
|-------|-------------|
| `omnia-pptx-branding` | Applies Omnia brand guidelines when creating or reviewing PowerPoint slides |

## Installation

```bash
# Clone and install as a Claude Code plugin
claude plugin add /path/to/wh-superpowers
```

## Adding New Skills

Create a new directory under `skills/` with a `SKILL.md` file:

```
skills/
└── your-new-skill/
    └── SKILL.md
```

The `SKILL.md` must have YAML frontmatter with `name` and `description` fields.
```

**Step 2: Create LICENSE**

Use MIT license with "William Huynh" as the copyright holder and 2026 as the year.

**Step 3: Commit**

```bash
git add wh-superpowers/README.md wh-superpowers/LICENSE
git commit -m "docs: add README and MIT license"
```

---

## Task 6: Final verification

**Step 1: Verify complete directory structure**

Run: `find wh-superpowers -not -path '*/.git/*' -not -path '*/node_modules/*' | sort`

Expected output:
```
wh-superpowers
wh-superpowers/.claude
wh-superpowers/.claude/settings.local.json
wh-superpowers/.claude-plugin
wh-superpowers/.claude-plugin/plugin.json
wh-superpowers/LICENSE
wh-superpowers/README.md
wh-superpowers/docs
wh-superpowers/docs/plans
wh-superpowers/docs/plans/2026-02-28-omnia-pptx-branding-skill-design.md
wh-superpowers/docs/plans/2026-02-28-omnia-pptx-branding-implementation.md
wh-superpowers/skills
wh-superpowers/skills/omnia-pptx-branding
wh-superpowers/skills/omnia-pptx-branding/SKILL.md
wh-superpowers/skills/omnia-pptx-branding/omnia-brand-config.md
```

**Step 2: Verify SKILL.md frontmatter**

Run: `head -4 wh-superpowers/skills/omnia-pptx-branding/SKILL.md`
Expected: Valid YAML frontmatter with `name` and `description`.

**Step 3: Verify plugin.json is valid**

Run: `python -m json.tool wh-superpowers/.claude-plugin/plugin.json`
Expected: Valid JSON output.

**Step 4: Verify brand config has all sections**

Run: `grep "^## " wh-superpowers/skills/omnia-pptx-branding/omnia-brand-config.md`
Expected: 8 section headers.
