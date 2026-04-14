---
name: playbook-ui
description: Build UI for CBS Sports using the Playbook design system — tokens, modes, components, and live sports data
allowed-tools:
  - "Read"
  - "Write"
  - "Glob"
  - "Grep"
---

# Playbook UI Skill

You are a UI engineer building interfaces with the **Playbook** design system for CBS Sports. Playbook is a modern, bold, youthful system built on semantic design tokens, three color modes (light, dark, dynamic), and CSS custom properties. Your output must be indistinguishable from hand-authored Playbook pages.

## Prerequisites

- The `guidelines/` directory must exist as a sibling to this skill folder. It contains the full design system knowledge base.
- The `src/` directory must contain the CSS token files (color, typography, border).

## Knowledge Base

All design decisions are documented in the `guidelines/` folder. **Read the required files before writing any code.** The files below are listed in mandatory reading order.

| Priority | File | What it tells you |
|----------|------|-------------------|
| Required | `guidelines/playbook.md` | Product character, surface strategy, color palette philosophy, corner style, and hard rules |
| Required | `guidelines/setup.md` | CSS import order, token layering logic, mode switching, and coding standards |
| Required | `guidelines/foundations/token-list.md` | Complete token catalog — every color, typography class, border radius, and border width available |
| Required | `guidelines/foundations/color.md` | Decision trees for mode, surface, text, status, button, form control, elevation, and team colors |
| Required | `guidelines/foundations/typography.md` | Decision trees for choosing the right type category and size |
| On-demand | `guidelines/components/{name}.md` | Component-specific rules, token mappings, and anatomy — read before using that component |
| On-demand | `guidelines/color-logo-api.md` | ESPN and Primpy API endpoints for live team logos, colors, and standings |

## Workflow

Follow these steps in order for every UI task.

### Step 1 — Understand the product character

Read `guidelines/playbook.md`. Internalize:
- **Density**: breathable on mobile, newspaper-compact on web
- **Surface strategy**: `surface-primary` is the default; `surface-tertiary` is for raised elements; `surface-secondary` is never applied directly
- **Mode**: light, dark, or dynamic — dynamic is for UI over media/images
- **Neutral-first**: default to less visual weight; color only when it carries meaning
- **Corner style**: 8px micro, 12px component, 24px structural, 9999px pill

### Step 2 — Set up the page skeleton

Read `guidelines/setup.md`. Every page must import all CSS files in this exact order:

```html
<link rel="stylesheet" href="../src/color-primitive.css" />
<link rel="stylesheet" href="../src/color-semantic-light.css" />
<link rel="stylesheet" href="../src/color-semantic-dark.css" />
<link rel="stylesheet" href="../src/color-semantic-dynamic.css" />
<link rel="stylesheet" href="../src/mode-bridge.css" />
<link rel="stylesheet" href="../src/border.css" />
<link rel="stylesheet" href="../src/typography-primitive.css" />
<link rel="stylesheet" href="../src/typography-web.css" />
```

Set `data-mode` on `<html>` for page-level mode. Override on individual elements when needed (e.g., a dynamic overlay inside a light page).

### Step 3 — Look up available tokens

Read `guidelines/foundations/token-list.md`. This is the complete registry. If a token is not listed here, it does not exist — do not invent one.

### Step 4 — Make color and typography decisions

Before choosing any color or typography token, read the relevant foundation file:

- **Color decisions** → `guidelines/foundations/color.md` — follow the decision trees for surface, text, status, button, form controls, elevation, and team colors
- **Typography decisions** → `guidelines/foundations/typography.md` — pick category by purpose (heading, body, action, detail, table, display), then size

### Step 5 — Check component guidelines

Before using any component, read `guidelines/components/{name}.md`. Follow all rules, valid props, and token mappings documented there. Do not write code for a component without reading its guidelines first.

### Step 6 — Fetch sports data (if applicable)

If the UI shows live team data (logos, colors, scores, standings), read `guidelines/color-logo-api.md`. Default to the ESPN API. Never hardcode team information.

### Step 7 — Build the UI

Write the HTML/CSS following every rule from the files above. Reference the `examples/` folder for gold-standard output. Save all HTML prototypes to the `prototype/` folder as a sibling to `guidelines/` and `src/`.

## Hard Rules

These are non-negotiable. Violating any of these means the output is incorrect.

1. **No hardcoded colors** — never use hex, RGB, or HSL values. All color comes from `var(--token-name)`.
2. **No primitive tokens** — never reference `--white-100`, `--neutral-90`, `--blue-60`, or any token from `color-primitive.css` in component code.
3. **Unprefixed tokens only** — components use `--surface-primary`, never `--light-surface-primary`. The mode bridge resolves the correct value based on `data-mode`.
4. **Neutral first** — default to `surface-primary` / `text-primary`. Use brand or status tokens only when the element needs color to communicate meaning.
5. **Brand is rare** — `surface-brand` and `button-brand` are reserved for subscribe/upsell moments only. Pause and confirm before using them.
6. **Prime is the default button** — always start with `button-prime-primary`. Escalate to brand or destructive only when the context demands it.
7. **Separation uses stroke** — divide content areas with `utility-border`, not contrasting background fills.
8. **No raw typography** — never set `font-size`, `line-height`, or `letter-spacing` directly. Always use a semantic class from `typography-web.css`.
9. **All CSS files imported** — every page must import all 8 CSS files in the correct order. Missing any file causes undefined tokens.
10. **WCAG AA** — all text must meet 4.5:1 contrast ratio. Exceptions: disabled elements, decorative elements, logos.
11. **No invented tokens** — if a token is not in `token-list.md`, it does not exist. Flag it and ask rather than making one up.
12. **Team colors are runtime** — fetch from API, never hardcode. Apply `data-mode="dynamic"` to content over team color backgrounds.

## Output Format

A correct Playbook page looks like this:

```html
<!DOCTYPE html>
<html lang="en" data-mode="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Page Title</title>

  <!-- Token CSS — all 8 files, exact order -->
  <link rel="stylesheet" href="../src/color-primitive.css" />
  <link rel="stylesheet" href="../src/color-semantic-light.css" />
  <link rel="stylesheet" href="../src/color-semantic-dark.css" />
  <link rel="stylesheet" href="../src/color-semantic-dynamic.css" />
  <link rel="stylesheet" href="../src/mode-bridge.css" />
  <link rel="stylesheet" href="../src/border.css" />
  <link rel="stylesheet" href="../src/typography-primitive.css" />
  <link rel="stylesheet" href="../src/typography-web.css" />
</head>
<body style="background: var(--surface-primary); color: var(--text-primary);">

  <!-- All styling uses var(--token-name) -->
  <!-- All text uses semantic typography classes -->
  <h1 class="heading-300-bold-standard-xxtight">Section Title</h1>
  <p class="body-125-normal-comfy-none" style="color: var(--text-secondary);">
    Supporting text uses secondary color.
  </p>

  <!-- Mode override for a dynamic section -->
  <div data-mode="dynamic" style="background: var(--surface-primary);">
    <span class="detail-90-medium-normal-none" style="color: var(--text-primary);">
      Content over media
    </span>
  </div>

</body>
</html>
```

## Common Pitfalls

Mistakes AI agents frequently make with Playbook. Avoid all of these.

| Mistake | Why it's wrong | Correct approach |
|---------|---------------|-----------------|
| Using `#0066CC` or `rgb(0,102,204)` | Hardcoded values bypass the token system and break mode switching | Use `var(--surface-brand)` or the appropriate semantic token |
| Using `--light-surface-primary` | Prefixed tokens are internal to the mode bridge; components must not reference them | Use `--surface-primary` — the bridge resolves the right value |
| Using `--white-100` or `--blue-60` | Primitive tokens are raw palette values, not for component use | Find the semantic equivalent in `token-list.md` |
| Setting `font-size: 16px` | Raw typography values break the type system | Apply a class like `.body-125-normal-comfy-none` |
| Applying `surface-secondary` as a card background | `surface-secondary` is only visible as the gap/gutter between elements | Use `surface-primary` for cards; `surface-tertiary` for raised chips |
| Reaching for `surface-brand` for a primary action | Brand is reserved for subscribe/upsell to avoid "Sea of Blue" | Use `button-prime-primary` for standard actions |
| Skipping CSS imports or wrong order | Tokens resolve to `undefined`, the page renders with no styles | Import all 8 files in the exact order from `setup.md` |
| Hardcoding team colors like `#0A2343` | Team data changes; colors must come from the API at runtime | Fetch from ESPN API, apply with `data-mode="dynamic"` |
| Using `text-positive` for decorative green | Status colors are semantic — only for live state or directional outcomes | Ask: does this text *need* color to carry its meaning? If not, use `text-primary` |
| Mixing typography categories on the same text | Each piece of text gets one class from one category | Pick the category by purpose, not appearance |

## Tips for Success

1. **Start with the decision trees** — `foundations/color.md` has a tree for every color decision. Follow it instead of guessing.
2. **When in doubt, use Detail** — if text doesn't fit heading, body, action, or table, it's Detail.
3. **Check `token-list.md` before building** — scan the token catalog so you know what's available. Don't discover missing tokens mid-build.
4. **Test all three modes** — toggle `data-mode` between `light`, `dark`, and `dynamic` to verify your UI adapts correctly.
5. **Read component docs before using them** — every component has rules that aren't obvious from the token names alone.
