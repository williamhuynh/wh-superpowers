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
