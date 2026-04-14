# Playbook UI Agent Skill

An Agent Skill that teaches AI coding assistants how to build UI with the **Playbook** design system — the design system for CBS Sports.

## What it does

When an AI agent loads this skill, it learns how to:

- Use Playbook's semantic design tokens (color, typography, border, elevation)
- Switch between light, dark, and dynamic color modes
- Apply the correct CSS import order so tokens resolve properly
- Follow the neutral-first color philosophy and surface layering strategy
- Build components using the right token names from the catalog
- Fetch live sports data (team logos, colors, standings) from APIs

## Folder structure

```
skills/
├── SKILL.md              — Instructions for the AI (the skill itself)
├── examples/
│   └── sports-page.html  — Gold-standard reference page
└── README.md             — This file (for humans)
```

## How it works

`SKILL.md` is the entry point. It tells the AI to read the knowledge base files in `../guidelines/` in a specific order, then build UI following the rules and patterns documented there.

```
SKILL.md (procedure)
  ├── reads → ../guidelines/playbook.md    (product character, rules)
  ├── reads → ../guidelines/setup.md         (CSS imports, token architecture)
  ├── reads → ../guidelines/foundations/token-list.md        (full token catalog)
  ├── reads → ../guidelines/foundations/      (decision trees for color, type)
  ├── reads → ../guidelines/components/      (component-specific rules)
  └── reads → ../guidelines/color-logo-api.md (live API endpoints)
```

## For humans — reading order

If you want to understand the design system yourself:

1. Start with `../guidelines/playbook.md` — the product personality and high-level rules
2. Then `../guidelines/foundations/token-list.md` — browse the available tokens
3. Then `../guidelines/foundations/color.md` — the decision trees for picking the right color
4. Open `examples/sports-page.html` in a browser to see it all come together
