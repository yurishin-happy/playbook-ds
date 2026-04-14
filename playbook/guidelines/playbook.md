# Playbook UI Design System Guidelines

## Product Context

**Playbook** is the design system for CBS Sports, a sports media entertainment product with a **modern, bold, youthful** UI style. It supports designers and engineers in building with a consistent, branded system using React and Tailwind CSS. This file is the definitive standard for implementing Playbook UI.

## File Mapping
Design tokens are defined in `foundations/token-list.md`, while their corresponding values are implemented in the .css files within the `src/` directory (e.g., `src/color-primitives.css`)

- **Density**: Breathable for mobile app — generous whitespace, compact but not cramped, Compact for website - display as much information as possible like a physical newspaper 

- **Surface strategy**: **Layered structure**

    `surface-primary` is the default — start here. Most of what users see lives on this surface.

    | Role | Token | Applied to |
    |------|-------------|------|
    | Base | `surface-primary` | `<body>` background and all main content areas — nav, cards, panels, sidebars |
    | Raised | `surface-tertiary` | Small elements elevated on the canvas — chips, score boxes, inline containers |
    | Gutter | `surface-secondary` | Never applied directly — only visible as the gap between elements when no background is set on a layout container |

- **Mode**:
    | Mode | When to Use |
    |------|-------------|
    | **Light** | Standard light UI |
    | **Dark** | Standard dark UI |
    | **Dynamic** | UI is placed over video players, hero images, or live broadcast backgrounds |
    In Dynamic mode, UI elements must ensure legibility against unpredictable backgrounds using semi-transparent overlays or automatic contrast adjustments.

- **Color palette**: 
    1. **Neutral-First Design** — When two tokens serve the same purpose, always choose the one with less visual weight. Ask: does this element *need* color to communicate its meaning? If not, use the neutral option. Color should only appear when it carries information.
    2. **Brand Color**: Reserve `surface-brand` strictly to avoid 'Sea of Blue' - use it for subscribe button, or celebration highlights etc
    3. **Semantic Mapping**: Status colors (Positive, Negative, Warning, Alert, Info) must be used semantically
    4. **Translucent tokens** — for overlays only, not primary content

- **Corner style**:
    1. Micro Softness (8px / `border-radius-8`): Use for small, interactive elements (e.g., Badges, Toggles, Chips, Form Fields, Inputs)
    2. Component Softness (12px / `border-radius-12`): Use for medium-sized internal containers (e.g., Panels, Blocks, Inner Sections)
    3. Structural Softness (24px / `border-radius-24`): Use for large layout containers (e.g., Main Cards, Page Sections, Layout Containers)
    4. Full Roundness (9999px / `border-radius-full`): Use for pill-shaped interaction points (e.g., Buttons, Avatars)

## Reading order

**MUST READ before writing any code:**
1. This file (`playbook.md`) — product character, rules, and workflows
2. [[setup]] — token architecture, CSS import order, and coding standards
3. `foundations/token-list.md` - token registry; the complete list of available token names
3. `foundations/` — when and why to use them; decision logic and design intent
4. `components/guidelines.md` — full component catalog before touching any component

**Read on-demand:**
- `components/{name}.md` — read BEFORE using that component
- `composition/` — read when building page layouts or combining components

## Workflows

### Before using a component
1. Check `components/guidelines.md` for the component catalog
2. Read `components/{name}.md` for the specific component
3. Follow all rules, valid props, and usage notes in the guidelines file
4. Do NOT write code using a component until you have read its guidelines file

### Before using an icon
1. Check `icon-discovery.md` for available icons
2. Do NOT guess icon names — verify the icon exists first
3. If an icon doesn't exist, pick a different one and verify

### When building a layout
1. Read `composition/layouts.md` for page structure patterns
2. Read `composition/surfaces.md` for layering and background rules
3. Start with `SidebarNavigation` — every desktop page includes it
4. Apply spacing tokens — never hardcode pixel values

## Rules

- Always use design system components over raw HTML elements (Do not hard code)
- All spacing must use design system tokens - never hardcode pixel values
- Complexity is revealed progressively — hide occasional controls behind expand, hover, or click
- Meet WCAG AA requirements - Exceptions: disabled elements, decorative elements, logos