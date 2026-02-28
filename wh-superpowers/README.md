# wh-superpowers

Custom Claude Code skills package for consulting, branding, and presentation workflows.

## Skills

| Skill | Description |
|-------|-------------|
| `omnia-pptx-branding` | Applies Omnia brand guidelines when creating or reviewing PowerPoint slides |

## Installation

Install as a Claude Code plugin:

```bash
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
