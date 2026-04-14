# Color

Playbook UI uses a **neutral-first** palette. Brand blue is reserved for intentional brand moments only. All color must come from semantic tokens — never primitives or hex values.

For the full token list, see `token-list.md`.

---

## Decision Trees

### Mode

```
Page-level (pick one):
│
├─ Standard light UI?                                → data-mode="light"
├─ Standard dark UI?                                 → data-mode="dark"
└─ On other colors?                                  → data-mode="dynamic"

Component-level override (within any page):
│
└─ Component sits on a team color, brand color,
   or image/media background?                        → data-mode="dynamic"
    └─ Could be component only. The rest of the page mode stays unchanged.
```

### Surface

```
surface-primary is the default — start here for everything.

Which surface token?
│
├─ <body> background?                                   → surface-primary  ← always
├─ Nav bar, sidebar, card, panel, main content area?    → surface-primary  ← default
├─ Chip, badge, score box, or small container           → surface-tertiary
│   elevated on top of a primary surface?
├─ Modal or dialog box?                                 → surface-primary
├─ Container inside a modal or dialog?                  → surface-tertiary
├─ Behind a modal or popover (backdrop)?                → surface-overlay-solid
├─ Darkening most of an image/video?                    → surface-overlay-linear-full
└─ Subtle fade at the bottom of media?                  → surface-overlay-linear-half

surface-secondary is never applied directly to a component or layout div.
It only appears as the gap between elements when a container has no background set.
```

### Text

```
Which text token?
│
├─ Almost everything — headlines, body, labels, tags, nav, links?   → text-primary    ← start here
├─ Supporting / lower-emphasis — metadata, bylines, captions?       → text-secondary
├─ Lowest emphasis — timestamps, placeholders, helper text?         → text-tertiary
├─ On a colored status badge background?                            → text-status  (always white)
└─ Flips contrast between modes?                                    → text-inverse
    (e.g. selected chip in a segmented control)
```

### Text — Status colors

Only use status text colors when the text itself communicates a live state or directional outcome. Ask: does this word or number *need* color to carry its meaning? If not, use `text-primary`.

```
Which status text token?
│
├─ Score, stat, or odds moving in a positive direction / winning?   → text-positive
├─ Score, stat, or odds moving in a negative direction / losing?    → text-negative
├─ "Breaking", "Updating Now", "Alert" inline label?                → text-alert
├─ Warning, caution or error inline label?                                 → text-warning
└─ Informational inline label?                                      → text-info
```

### Status

```
Which status token?
│
├─ Bold badge fill — LIVE, Breaking, alert pill?     → utility-status-alert
├─ Icon or graphic indicator?                        → utility-status-{positive|negative|warning|alert|info}
├─ Tinted section background behind status content?  → surface-status-{positive|negative|warning|alert|info}
│   (very light tint — not for badges, only for large status areas)
└─ Text inside any status badge?                     → text-status  (always white)

Do NOT use surface-status-* as a badge background — it is a pale tint and
produces near-zero contrast with white text, failing WCAG AA.
```

### Button

```
Which button token?
│
├─ Most actions (default)?               → button-prime-primary
├─ Secondary / lower emphasis?           → button-prime-secondary or prime-tertiary
├─ Delete / irreversible action, primary CTA?              → button-destructive-primary
├─ Delete / irreversible action, non-CTA or paired with
│   another button (e.g. cancel + delete row)?             → button-destructive-secondary
├─ Subscribe CTA?                        → button-brand  ← use sparingly
├─ Disabled state?                       → button-disabled
├─ Betting odds?                         → button-odds
└─ Icon only?                            → button-icon
```

### Form Controls

```
Which utility token for form controls?
│
├─ Default (unchecked / unselected / off)?   → utility-ui-background
├─ Hover on default state?                   → utility-ui-background-hover
├─ Checked / selected / on?                  → utility-ui-element-active
└─ Disabled (any state)?                     → utility-ui-background-disabled
```

### Elevation

```
Which elevation token?
│
├─ Dropdown?                             → elevation-raised
├─ Navigation?                           → elevation-navigation
└─ Modal, toast, floating toolbar?       → elevation-modal
```

### Team Colors

Team colors come from a third-party data source (e.g. ESPN API). Each team
supplies two values: `color` (primary) and `alternateColor` (secondary).
Apply this logic in order — each step feeds into the next.

```
── Step 1: Color selection ─────────────────────────────────────────────────
│
│  Start with primary color for both home and away teams.
│
│  Are both teams' primary colors in the same palette?
│  (hue angle distance < 30° in HSL)
│  │
│  ├─ No  → use primary for both teams                         ✓ continue
│  └─ Yes → away team switches to its alternateColor
│
│  Is either color white (#fff) or black (#000) or effectively unusable?
│  │
│  ├─ No  → proceed with selected colors                       ✓ continue
│  └─ Yes → swap that team's color for its alternateColor

── Step 2: Border ──────────────────────────────────────────────────────────
│
│  Apply a border on the team color container when the color would disappear
│  against the page background.
│
│  Current mode = light?
│  │  Is the team's resolved color near-white? (luminance > 0.90)
│  │  ├─ Yes → add border (utility-border token)
│  │  └─ No  → no border needed
│  │
│  Current mode = dark?
│     Is the team's resolved color near-black? (luminance < 0.04)
│     ├─ Yes → add border (utility-border token)
│     └─ No  → no border needed

── Step 3: Content tokens ──────────────────────────────────────────────────
│
│  All UI content rendered on top of a team color background must use
│  dynamic tokens.

── Step 4: Accessibility overlay ───────────────────────────────────────────
│
│  Check each team color's contrast ratio against white text (WCAG AA = 4.5:1).
│  Evaluation: contrastWithWhite(hexLuminance(color)) < 4.5
│
│  Neither fails AA?
│  └─ No overlay applied.
│
│  One side fails AA?
│  └─ Apply the surface-overlay-linear-half pattern horizontally across the full div.
│     Uses surface-overlay-solid as the color stop (only semantic color token available),
│     fading to transparent at the opposite edge.
│     Left fails:  linear-gradient(to right, surface-overlay-solid → transparent)
│     Right fails: linear-gradient(to left,  surface-overlay-solid → transparent)
│
│  Both sides fail AA?
│  └─ Apply surface-overlay-solid flat over the entire div.
│     No gradient needed — the whole surface needs darkening.
│
│  Layer order (bottom to top):
│    1. Team color gradient       ← background of the container
│    2. Accessibility overlay     ← position: absolute, inset: 0, z-index: 0
│                                    background set in JS based on AA result
│    3. Content (text, logos)     ← position: relative, z-index: 1, data-mode="dynamic"

── Step 5: Logo variant ────────────────────────────────────────────────────
│
│  ESPN provides two logo variants per team: default and dark.
│  Choose based on the resolved background brightness for that team's side.
│
│  Team color passes AA (dark enough for white text)?
│  ├─ Yes → use default logo  (designed for dark backgrounds)
│  └─ No  → use dark logo     (higher-contrast version for light backgrounds)
```

**Thresholds at a glance**


| Check          | Threshold                            |
| -------------- | ------------------------------------ |
| Same palette   | HSL hue angle distance < 30°         |
| Near-white     | Relative luminance > 0.90            |
| Near-black     | Relative luminance < 0.04            |
| AA pass (text) | Contrast ratio ≥ 4.5:1 against white |


**Order of operations:** color selection → border → dynamic tokens → overlay → logo.
Each step depends on the resolved color from the step before it.

---

## Rules

- **Neutral first** — default to surface-primary / text-primary before reaching for anything else. When both options exist, prefer the neutral variant over the brand-colored one (e.g. `text-link-primary` over `text-link-secondary`)
- **Brand is rare** — `surface-brand` and `button-brand` are for subscribe/upsell only, not general UI - Pause and ask before you proceed it
- **Prime is the default button** — always start with `button-prime-primary`, escalate only when needed
- **Separation uses stroke** — use a stroke or outline token to divide content areas. The default pattern is a white (`surface-primary`) container with a visible stroke; do not rely on contrasting background fills to communicate separation
- **Never use primitive tokens in components** — `--white-100`, `--neutral-90`, etc. are off-limits
- **Never hardcode hex values**
- **Overlays belong on media** — use linear scrims for images/video, solid overlay for modal backdrops only
- `**text-inverse` is mode-aware** — it flips white↔black to maintain contrast when the surface changes between modes

