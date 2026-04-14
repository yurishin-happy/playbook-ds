# Technical Setup

This document defines the technical environment and implementation standards for the Playbook UI system. AI must strictly follow these configurations when generating code.

## 1. CSS Architecture & Import Order

Every page must import all of the following files in this exact order. Missing any file causes tokens to be undefined.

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

## Token Layering Logic

| Layer | File | Purpose |
|---|---|---|
| Primitive | `src/color-primitive.css` | Raw palette — never use directly in components |
| Semantic (light) | `src/color-semantic-light.css` | Mode-prefixed tokens (`--light-*`) |
| Semantic (dark) | `src/color-semantic-dark.css` | Mode-prefixed tokens (`--dark-*`) |
| Semantic (dynamic) | `src/color-semantic-dynamic.css` | Mode-prefixed tokens (`--dynamic-*`) |
| Mode bridge | `src/mode-bridge.css` | Maps prefixed tokens to unprefixed aliases (`--surface-primary`, `--text-primary`, etc.) scoped by `data-mode` |
| Border | `src/border.css` | Border radius and border width tokens (`--border-radius-*`, `--border-width-*`) |
| Typography primitive | `src/typography-primitive.css` | Raw type scale — never use directly in components |
| Typography web | `src/typography-web.css` | Semantic typography classes (`.heading-*`, `.body-*`, `.action-*`, etc.) |

## Mode switching

The UI adapts to different modes using the `data-mode` attribute.

- Apply `data-mode` to the `<html>` tag for page-level mode
- Apply `data-mode` to a specific element to override mode for that element and its children only (e.g. a hero overlay on a dynamic background within a light page)
- Supported values: `light`, `dark`, `dynamic`
- `mode-bridge.css` resolves the correct prefixed token for the active mode — components always reference unprefixed tokens like `--surface-primary`, never `--light-surface-primary`

## How to use tokens in components

Reference semantic tokens via CSS custom properties. Never use raw hex values or primitive tokens.

## Token Naming Convention
All tokens must follow this semantic structure to ensure clarity:
--{mode}-{category}-{subcategory?}-{property}-{state?}


## Component Coding Standards

1. Do's
- Use CSS Custom Properties (var(--token-name)) for all styling.
- Use Tailwind CSS utility classes where applicable, mapping them to design tokens.
- Ensure all components are responsive and follow WCAG AA accessibility standards.
- If a required semantic token is missing in `foundations/token-list.md`, pause and ask first. Do not hardcode. 

2. Don'ts
- No Hardcoding: Never use Hex, RGB, or HSL values directly.
- No Primitive Directives: Do not use --white-100 or --blue-60 in component code.
- No Inline Styles: Avoid the style attribute; use CSS classes or Tailwind.