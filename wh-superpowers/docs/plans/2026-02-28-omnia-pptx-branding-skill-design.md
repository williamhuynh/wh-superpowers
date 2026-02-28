# Design: wh-superpowers Package & Omnia PPTX Branding Skill

**Date:** 2026-02-28

---

## Goal

Create a Claude Code skills package (`wh-superpowers`) that can be incrementally extended with new skills. The first skill (`omnia-pptx-branding`) applies Omnia brand guidelines when creating or validating PowerPoint slides with AI.

## Package Structure

```
wh-superpowers/
├── .claude-plugin/
│   └── plugin.json              # Plugin registration
├── skills/
│   └── omnia-pptx-branding/
│       ├── SKILL.md             # Skill logic, rules, process
│       └── omnia-brand-config.md # Raw brand specs (colours, fonts, layouts)
├── package.json
├── LICENSE
└── README.md
```

- Each skill lives in `skills/<skill-name>/SKILL.md`
- The `omnia-pptx-branding` skill has a companion `omnia-brand-config.md` for raw brand specs
- New skills are added incrementally as new subdirectories under `skills/`

## Plugin Configuration

**plugin.json:**
```json
{
  "name": "wh-superpowers",
  "description": "Custom skills for consulting, branding, and presentation workflows",
  "version": "1.0.0",
  "author": "William Huynh",
  "license": "MIT"
}
```

## Skill Design: omnia-pptx-branding

### SKILL.md Structure

- **Frontmatter:** `name` and `description` fields (triggers on PowerPoint/slide/Omnia work)
- **Overview:** What the skill does
- **When to Use:** Trigger conditions
- **Brand Configuration:** Instruction to read companion `omnia-brand-config.md`
- **Generation Rules:** How to apply branding when creating slides (python-pptx code and content drafting)
- **Validation Checklist:** How to review existing slides against brand guidelines
- **Common Mistakes:** Anti-patterns to avoid

### omnia-brand-config.md Contents

Cleaned-up version of existing Omnia brand guidelines covering:

1. Colour palette (hex, RGB, usage, theme mapping)
2. Typography (font families, sizes per element, styling conventions)
3. Layout specs (slide dimensions, title/body/logo positions in EMUs and inches, safe zones)
4. Design elements (backgrounds, shapes, lines, effects)
5. Slide layout patterns (title slide, standard content, title-and-content)
6. Language rules (Australian English conventions with examples)
7. Design principles (6 slide design rules)

### Trigger Conditions

- User asks to create/build PowerPoint slides
- User asks to write python-pptx code
- User asks to review/validate existing slides or pptx code
- User mentions Omnia presentations or slide decks

### Workflow: Generation Mode

1. Read `omnia-brand-config.md` from the skill directory
2. Apply all brand rules to the output (colours, fonts, layouts, Australian English)
3. When writing python-pptx code: use correct hex values, EMU positions, font names, and sizes
4. When drafting content: follow typography hierarchy, title rules, and language conventions
5. Before finalising, self-check against the validation checklist

### Workflow: Validation Mode

1. Read `omnia-brand-config.md` from the skill directory
2. Read/examine the target slides or code
3. Check against each rule category: colours, typography, layout, language, design principles
4. Report violations grouped by severity:
   - **Critical:** Wrong brand colours, wrong fonts, American English
   - **Important:** Layout inconsistencies, title size variations, missing logo
   - **Minor:** Suboptimal spacing, missing negative space
5. Do NOT auto-fix — report findings and ask the user how to proceed

## Decisions

- **Approach B chosen:** SKILL.md (logic/rules) + separate omnia-brand-config.md (raw specs)
- **Omnia-specific:** Not parameterised for multi-client — hardcoded for Omnia
- **Package name:** `wh-superpowers` — personal curated skills collection
- **Dual context:** Skill works for both python-pptx code generation and PowerPoint plugin usage
