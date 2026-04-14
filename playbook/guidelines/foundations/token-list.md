# Tokens

Full token catalog for the Playbook UI system. Covers two token families:

- **Color tokens** — `--{mode}-token-name` where `{mode}` is `light`, `dark`, or `dynamic`. Never use primitive tokens or hardcoded values.
- **Typography tokens** — CSS style classes (e.g. `.heading-600`). Never set `font-size`, `line-height`, or `letter-spacing` directly.

---

## Foundations Catalog

| Foundation | Token format | Guidelines |
|---|---|---|
| Color & Surfaces | `--{mode}-text-*`, `--{mode}-surface-*`, `--{mode}-utility-*`, `--{mode}-brand-*`, `--{mode}-elevation-*` | `foundations/color.md` |
| Typography | `.heading-*`, `.body-*`, `.action-*`, `.detail-*`, `.display-*`, `.table-*` | `foundations/typography.md` |
| Table | `--{mode}-table-*` | `foundations/table.md` |
| Button | `--{mode}-button-*` | *(token definitions below)* |
| Spatial — Border Radius | `--border-radius-*` | `foundations/spatial.md` |
| Spatial — Border Width | `--border-width-*` | `foundations/spatial.md` |
| Sports Data | Runtime API tokens | `color-logo-api.md` |

---

## Color

### Text
*Text color for all typographic elements. Pair with a typography class — never set color without a type class. → `foundations/color.md`*

- `--{mode}-text-primary`: Default body and heading text
- `--{mode}-text-secondary`: Supporting text — metadata, captions, subtitles
- `--{mode}-text-tertiary`: Low-emphasis text — placeholders, timestamps
- `--{mode}-text-status`: White contrast text on utility status-colored badge backgrounds (positive, negative, warning, alert, info)
- `--{mode}-text-inverse`: Text on surfaces that invert between modes — flips white↔black to maintain contrast (e.g. selected chip text in a segmented control)
- `--{mode}-text-disabled`: Text in disabled states
- `--{mode}-text-selected`: Text in selected state (Tabs, Navigation, Toggles)
- `--{mode}-text-unselected`: Text in unselected state (Tabs, Navigation, Segmented controllers, Toggles)
- `--{mode}-text-positive`: Positive/success status text
- `--{mode}-text-positive-hover`: Positive status text on hover
- `--{mode}-text-negative`: Negative/error status text
- `--{mode}-text-negative-hover`: Negative status text on hover
- `--{mode}-text-warning`: Warning status text
- `--{mode}-text-warning-inverse`: Warning text on inverted (dark) surfaces
- `--{mode}-text-warning-hover`: Warning status text on hover
- `--{mode}-text-alert`: Alert/critical status text (Live, Breaking, Updated Now)
- `--{mode}-text-alert-hover`: Alert status text on hover 
- `--{mode}-text-info`: Informational status text
- `--{mode}-text-info-hover`: Informational status text on hover
- `--{mode}-text-link-primary`: Primary hyperlink text
- `--{mode}-text-link-primary-hover`: Primary hyperlink on hover
- `--{mode}-text-link-primary-pressed`: Primary hyperlink on press
- `--{mode}-text-link-secondary`: Secondary hyperlink text — blue, brand-aligned
- `--{mode}-text-link-secondary-hover`: Secondary hyperlink on hover
- `--{mode}-text-link-secondary-pressed`: Secondary hyperlink on press

---

### Surface
*Background fills for page layers, cards, and overlays. Use stroke tokens for separation — not contrasting surface fills. → `foundations/color.md`*

- `--{mode}-surface-primary`: Main canvas / page background
- `--{mode}-surface-secondary`: Base background layer beneath the canvas
- `--{mode}-surface-tertiary`: Elevated containers — cards, panels, modals
- `--{mode}-surface-brand`: Brand-colored surface 
- `--{mode}-surface-status-positive`: Background for tinted positive/success states
- `--{mode}-surface-status-negative`: Background for tinted negative/error states
- `--{mode}-surface-status-warning`: Background for tinted warning states
- `--{mode}-surface-status-alert`: Background for tinted alert/critical states
- `--{mode}-surface-status-info`: Background for tinted informational states
- `--{mode}-surface-overlay-solid`: Used behind modals to darken or obscure its content (Modal backdrop)
- `--{mode}-surface-overlay-linear-full`: Darken or obscure the majority of an element (Video controls, Thumbnail, Video cards, Video player, Embed media)
- `--{mode}-surface-overlay-linear-half`: 0% to 50% from the bottom to the middle of the fill (Thumbnail, Video cards, Video player, Embed media)

---

### Utility
*Borders, form control backgrounds, icons, and status graphics. Use `utility-border` for all dividers and card edges. → `foundations/color.md`*

- `--{mode}-utility-border`: Default border for dividers and card edges (outline, Stroke)
- `--{mode}-utility-border-hover`: Border color on hover
- `--{mode}-utility-disabled`: Color for disabled UI elements other than text
- `--{mode}-utility-ui-background`: Default background fill for interactive form controls (checkbox, radio button, toggle)
- `--{mode}-utility-ui-background-hover`: UI element background on hover
- `--{mode}-utility-ui-background-disabled`: UI element background in disabled state
- `--{mode}-utility-ui-element-active`: Active/checked/selected state — applied when a form control is activated (e.g. checkbox checked, radio selected, toggle on)
- `--{mode}-utility-icon-primary`: Primary icon color, Used with `text/primary`
- `--{mode}-utility-icon-secondary`: Secondary/supporting icon color, Used with `text/secondary`
- `--{mode}-utility-status-positive`: Graphic color for positive status
- `--{mode}-utility-status-positive-hover`: Positive status icon on hover
- `--{mode}-utility-status-negative`: Graphic color for negative status
- `--{mode}-utility-status-negative-hover`: Negative status icon on hover
- `--{mode}-utility-status-warning`: Graphic color for warning status
- `--{mode}-utility-status-warning-hover`: Warning status icon on hover
- `--{mode}-utility-status-alert`: Graphic color for alert status
- `--{mode}-utility-status-alert-hover`: Alert status icon on hover
- `--{mode}-utility-status-info`: Graphic color for informational status
- `--{mode}-utility-status-info-hover`: Informational status icon on hover

---

### Brand
*Brand identity colors that shift per mode to maintain contrast. Use sparingly — only for brand moments, not general UI. → `foundations/color.md`*

- `--{mode}-brand-primary`: Brand identity color — shifts per mode to maintain contrast (light: blue, dark/dynamic: white)
- `--{mode}-brand-secondary`: Secondary brand accent, adapts per mode (Blue 60→40→White 80)
- `--{mode}-brand-tertiary`: Tertiary brand tint, adapts per mode (Blue 80→80→White 65)

---

### Elevation
*Complete `box-shadow` values mapped by elevation level. Apply directly with `box-shadow`. → `foundations/color.md`*

- `--{mode}-elevation-raised`: Cards, list items, raised surfaces — maps to Elevation 10
- `--{mode}-elevation-navigation`: Dropdowns, drawers, side panels — maps to Elevation 40
- `--{mode}-elevation-modal`: Modals, toasts, floating toolbars — maps to Elevation 50

---

### Table
*Color tokens specific to data table components — backgrounds, borders, and text for header and body rows. → `foundations/table.md`*

- `--{mode}-table-base-background`: Table container background
- `--{mode}-table-base-border-primary`: Primary table border to visually separate header and body
- `--{mode}-table-base-border-secondary`: Secondary border in body row
- `--{mode}-table-header-row-background`: Header row background
- `--{mode}-table-header-text`: Header cell text color
- `--{mode}-table-header-text-hover`: Header cell text on hover
- `--{mode}-table-header-column-background-primary`: Primary header column background
- `--{mode}-table-header-column-background-secondary`: Secondary header column background
- `--{mode}-table-body-row-background-primary`: Odd/primary row background
- `--{mode}-table-body-row-background-secondary`: Even/secondary row background (zebra stripe)
- `--{mode}-table-body-row-background-hover`: Row background on hover
- `--{mode}-table-body-text-primary`: Primary body cell text
- `--{mode}-table-body-text-secondary`: Secondary/supporting body cell text
- `--{mode}-table-body-column-background-active`: Active/sorted column background
- `--{mode}-table-body-column-background-primary`: Primary body column background
- `--{mode}-table-body-column-background-secondary`: Secondary body column background

---

### Button
*All interactive button states — background, border, and text for each variant and interaction state. Always apply as a set; never mix tokens across variants.*

#### Loading

- `--{mode}-button-loading-background`: Background during loading state
- `--{mode}-button-loading-border`: Border during loading state
- `--{mode}-button-loading-icon-active`: Active dot in the sequential loading indicator
- `--{mode}-button-loading-icon-inactive`: Inactive dots in the sequential loading indicator

#### Disabled

- `--{mode}-button-disabled-background`: Background for all disabled buttons
- `--{mode}-button-disabled-border`: Border for all disabled buttons
- `--{mode}-button-disabled-text`: Text for all disabled buttons

#### Brand

> Reserved for rare brand moments only (e.g. subscribe, upsell). Use Prime for all standard actions.

- `--{mode}-button-brand-background`: Brand button background (default)
- `--{mode}-button-brand-border`: Brand button border (default)
- `--{mode}-button-brand-text`: Brand button text (default)
- `--{mode}-button-brand-background-hover`: Brand button background on hover
- `--{mode}-button-brand-border-hover`: Brand button border on hover
- `--{mode}-button-brand-text-hover`: Brand button text on hover
- `--{mode}-button-brand-background-pressed`: Brand button background on press
- `--{mode}-button-brand-border-pressed`: Brand button border on press
- `--{mode}-button-brand-text-pressed`: Brand button text on press

#### Prime / Primary

> Default button for most actions. Use this unless the context specifically calls for Brand, Destructive, or a lower-emphasis variant.

- `--{mode}-button-prime-primary-background`: Primary action button background (default)
- `--{mode}-button-prime-primary-border`: Primary action button border (default)
- `--{mode}-button-prime-primary-text`: Primary action button text (default)
- `--{mode}-button-prime-primary-background-hover`: Primary action button background on hover
- `--{mode}-button-prime-primary-border-hover`: Primary action button border on hover
- `--{mode}-button-prime-primary-text-hover`: Primary action button text on hover
- `--{mode}-button-prime-primary-background-pressed`: High-emphasis button background on press
- `--{mode}-button-prime-primary-border-pressed`: High-emphasis button border on press
- `--{mode}-button-prime-primary-text-pressed`: High-emphasis button text on press

#### Prime / Secondary

- `--{mode}-button-prime-secondary-background`: Medium-emphasis button background (default)
- `--{mode}-button-prime-secondary-border`: Medium-emphasis button border (default)
- `--{mode}-button-prime-secondary-text`: Medium-emphasis button text (default)
- `--{mode}-button-prime-secondary-background-hover`: Medium-emphasis button background on hover
- `--{mode}-button-prime-secondary-border-hover`: Medium-emphasis button border on hover
- `--{mode}-button-prime-secondary-text-hover`: Medium-emphasis button text on hover
- `--{mode}-button-prime-secondary-background-pressed`: Medium-emphasis button background on press
- `--{mode}-button-prime-secondary-border-pressed`: Medium-emphasis button border on press
- `--{mode}-button-prime-secondary-text-pressed`: Medium-emphasis button text on press

#### Prime / Tertiary

- `--{mode}-button-prime-tertiary-background`: Low-emphasis button background (default)
- `--{mode}-button-prime-tertiary-border`: Low-emphasis button border (default)
- `--{mode}-button-prime-tertiary-text`: Low-emphasis button text (default)
- `--{mode}-button-prime-tertiary-background-hover`: Low-emphasis button background on hover
- `--{mode}-button-prime-tertiary-border-hover`: Low-emphasis button border on hover
- `--{mode}-button-prime-tertiary-text-hover`: Low-emphasis button text on hover
- `--{mode}-button-prime-tertiary-background-pressed`: Low-emphasis button background on press
- `--{mode}-button-prime-tertiary-border-pressed`: Low-emphasis button border on press
- `--{mode}-button-prime-tertiary-text-pressed`: Low-emphasis button text on press

#### Destructive / Primary

- `--{mode}-button-destructive-primary-background`: Destructive action button background (default)
- `--{mode}-button-destructive-primary-border`: Destructive action button border (default)
- `--{mode}-button-destructive-primary-text`: Destructive action button text (default)
- `--{mode}-button-destructive-primary-background-hover`: Destructive button background on hover
- `--{mode}-button-destructive-primary-border-hover`: Destructive button border on hover
- `--{mode}-button-destructive-primary-text-hover`: Destructive button text on hover
- `--{mode}-button-destructive-primary-background-pressed`: Destructive button background on press
- `--{mode}-button-destructive-primary-border-pressed`: Destructive button border on press
- `--{mode}-button-destructive-primary-text-pressed`: Destructive button text on press

#### Destructive / Secondary

- `--{mode}-button-destructive-secondary-background`: Low-emphasis destructive button background (default)
- `--{mode}-button-destructive-secondary-border`: Low-emphasis destructive button border (default)
- `--{mode}-button-destructive-secondary-text`: Low-emphasis destructive button text (default)
- `--{mode}-button-destructive-secondary-background-hover`: Low-emphasis destructive button background on hover
- `--{mode}-button-destructive-secondary-border-hover`: Low-emphasis destructive button border on hover
- `--{mode}-button-destructive-secondary-text-hover`: Low-emphasis destructive button text on hover
- `--{mode}-button-destructive-secondary-background-pressed`: Low-emphasis destructive button background on press
- `--{mode}-button-destructive-secondary-border-pressed`: Low-emphasis destructive button border on press
- `--{mode}-button-destructive-secondary-text-pressed`: Low-emphasis destructive button text on press

#### Toggle / Unselected

- `--{mode}-button-toggle-unselected-background`: Toggle button background in unselected state
- `--{mode}-button-toggle-unselected-border`: Toggle button border in unselected state
- `--{mode}-button-toggle-unselected-text`: Toggle button text in unselected state
- `--{mode}-button-toggle-unselected-background-hover`: Unselected toggle background on hover
- `--{mode}-button-toggle-unselected-border-hover`: Unselected toggle border on hover
- `--{mode}-button-toggle-unselected-text-hover`: Unselected toggle text on hover
- `--{mode}-button-toggle-unselected-background-pressed`: Unselected toggle background on press
- `--{mode}-button-toggle-unselected-border-pressed`: Unselected toggle border on press
- `--{mode}-button-toggle-unselected-text-pressed`: Unselected toggle text on press

#### Toggle / Selected

- `--{mode}-button-toggle-selected-background`: Toggle button background in selected state
- `--{mode}-button-toggle-selected-border`: Toggle button border in selected state
- `--{mode}-button-toggle-selected-text`: Toggle button text in selected state
- `--{mode}-button-toggle-selected-background-hover`: Selected toggle background on hover
- `--{mode}-button-toggle-selected-border-hover`: Selected toggle border on hover
- `--{mode}-button-toggle-selected-text-hover`: Selected toggle text on hover
- `--{mode}-button-toggle-selected-background-pressed`: Selected toggle background on press
- `--{mode}-button-toggle-selected-border-pressed`: Selected toggle border on press
- `--{mode}-button-toggle-selected-text-pressed`: Selected toggle text on press

#### Odds

- `--{mode}-button-odds-background`: Betting odds button background (default)
- `--{mode}-button-odds-border`: Betting odds button border (default)
- `--{mode}-button-odds-text`: Betting odds button text (default)
- `--{mode}-button-odds-background-hover`: Odds button background on hover
- `--{mode}-button-odds-border-hover`: Odds button border on hover
- `--{mode}-button-odds-text-hover`: Odds button text on hover
- `--{mode}-button-odds-background-pressed`: Odds button background on press
- `--{mode}-button-odds-border-pressed`: Odds button border on press
- `--{mode}-button-odds-text-pressed`: Odds button text on press

#### Icon

- `--{mode}-button-icon-background`: Icon button background (default)
- `--{mode}-button-icon-border`: Icon button border (default)
- `--{mode}-button-icon-background-hover`: Icon button background on hover
- `--{mode}-button-icon-border-hover`: Icon button border on hover
- `--{mode}-button-icon-background-pressed`: Icon button background on press
- `--{mode}-button-icon-border-pressed`: Icon button border on press
- `--{mode}-button-icon-icon`: Icon color inside icon button

---

## Typography

Typography tokens are **CSS style classes**, not CSS custom properties. Class names encode all five properties: `{category}-{size}-{weight}-{lineheight}-{letterspacing}`. Every category has a default line-height variant and a `none` variant (100% — no extra spacing). Always apply a class — never set `font-size`, `line-height`, or `letter-spacing` individually. → `foundations/typography.md`

**Primitive tokens** are defined in `src/typography-primitive.css`. Do not use them directly in components — use the semantic classes below.

### Heading
*TT Norms Pro, Bold. Section titles and article headlines.*

- `.heading-600-bold-standard-xxtight`: Hero headlines, largest editorial moments
- `.heading-500-bold-standard-xxtight`: Major feature headings
- `.heading-400-bold-standard-xxtight`: Large section titles
- `.heading-300-bold-standard-xxtight`: Section headings
- `.heading-250-bold-standard-xxtight`: Sub-section headings
- `.heading-200-bold-standard-xxtight`: Card titles, module headings
- `.heading-150-bold-standard-xtight`: Component headings
- `.heading-125-bold-standard-tight`: Small headings, panel titles
- `.heading-100-bold-standard-tight`: Inline headings
- `.heading-600-bold-none-xxtight`: Hero headlines, tight vertical layout
- `.heading-500-bold-none-xxtight`: Major headings, tight vertical layout
- `.heading-400-bold-none-xxtight`: Large section titles, tight vertical layout
- `.heading-300-bold-none-xxtight`: Section headings, tight vertical layout
- `.heading-250-bold-none-xxtight`: Sub-section headings, tight vertical layout
- `.heading-200-bold-none-xxtight`: Card titles, tight vertical layout
- `.heading-150-bold-none-xtight`: Component headings, tight vertical layout
- `.heading-125-bold-none-tight`: Small headings, tight vertical layout
- `.heading-100-bold-none-tight`: Inline headings, tight vertical layout

### Body
*TT Norms Pro, Normal. Use `reading` for articles, `comfy` for UI.*

- `.body-150-normal-reading-none`: Large article body text
- `.body-150-normal-comfy-none`: Large UI body text
- `.body-125-normal-reading-none`: Standard article body text
- `.body-125-normal-comfy-none`: Standard UI body text
- `.body-110-normal-reading-none`: Compact article body text
- `.body-110-normal-comfy-none`: Compact UI body text
- `.body-100-normal-reading-none`: Small article body text
- `.body-100-normal-comfy-none`: Small UI body text
- `.body-150-normal-none-none`: Large body, tight vertical layout
- `.body-125-normal-none-none`: Standard body, tight vertical layout
- `.body-110-normal-none-none`: Compact body, tight vertical layout
- `.body-100-normal-none-none`: Small body, tight vertical layout

### Action
*TT Norms Pro, Medium. Buttons, tabs, links, navigation.*

- `.action-110-medium-standard-tight`: Large buttons, prominent CTAs
- `.action-100-medium-standard-tight`: Default buttons, primary nav
- `.action-90-medium-standard-none`: Small buttons, tabs, secondary nav
- `.action-75-medium-standard-none`: Compact interactive labels
- `.action-110-medium-none-tight`: Large buttons, tight vertical layout
- `.action-100-medium-none-tight`: Default buttons, tight vertical layout
- `.action-90-medium-none-tight`: Small buttons, tight vertical layout
- `.action-75-medium-none-tight`: Compact labels, tight vertical layout

### Detail
*TT Norms Pro. Metadata, bylines, labels. If text doesn't fit elsewhere, use Detail.*

- `.detail-125-bold-standard-tight`: Large emphasized metadata
- `.detail-110-bold-standard-tight`: Emphasized supporting text
- `.detail-110-medium-standard-tight`: Supporting text
- `.detail-100-bold-standard-tight`: Emphasized labels
- `.detail-100-medium-standard-tight`: Default labels, captions
- `.detail-90-bold-normal-none`: Small emphasized labels
- `.detail-90-medium-normal-none`: Small labels, metadata
- `.detail-90-normal-normal-none`: Small supporting text
- `.detail-75-bold-normal-none`: Compact emphasized detail
- `.detail-75-medium-normal-none`: Compact detail, timestamps
- `.detail-60-bold-normal-none`: Smallest emphasized text
- `.detail-60-medium-normal-none`: Smallest supporting text
- `.detail-125-bold-none-tight`: Large emphasized metadata, tight vertical layout
- `.detail-110-bold-none-tight`: Emphasized supporting text, tight vertical layout
- `.detail-110-medium-none-tight`: Supporting text, tight vertical layout
- `.detail-100-bold-none-tight`: Emphasized labels, tight vertical layout
- `.detail-100-medium-none-tight`: Default labels, tight vertical layout
- `.detail-90-bold-none-none`: Small emphasized labels, tight vertical layout
- `.detail-90-medium-none-none`: Small labels, tight vertical layout
- `.detail-90-normal-none-none`: Small supporting text, tight vertical layout
- `.detail-75-medium-none-none`: Compact detail, tight vertical layout
- `.detail-60-bold-none-none`: Smallest emphasized text, tight vertical layout
- `.detail-60-medium-none-none`: Smallest supporting text, tight vertical layout

### Display
*Flama Cond, Bold. Decorative and expressive — use sparingly.*

- `.display-500-bold-standard-none`: Score numbers, hero moments
- `.display-500-bold-none-none`: Score numbers, tight vertical layout

### Table
*TT Norms Pro. All text in data tables and stats grids.*

- `.table-90-bold-standard-none`: Header labels, key stats
- `.table-90-normal-standard-none`: Body cell values
- `.table-90-normal-standard-none-upper`: Column header labels (uppercase)
- `.table-75-bold-standard-none-upper`: Compact column headers (uppercase)
- `.table-90-bold-none-none`: Header labels, tight vertical layout
- `.table-90-normal-none-none`: Body cell values, tight vertical layout
- `.table-90-normal-none-none-upper`: Column headers, tight vertical layout (uppercase)
- `.table-75-bold-none-none-upper`: Compact column headers, tight vertical layout (uppercase)

---

## Spatial

### Border Radius
*Corner radius tokens for all UI shapes. Never set `border-radius` with a raw value — always use a token. → `foundations/spatial.md`*

- `--border-radius-0`: No rounding — sharp corners
- `--border-radius-2`: 2px — checkbox
- `--border-radius-4`: 4px — default for small UI elements (tags, chips, badges)
- `--border-radius-6`: 6px — medium rounding
- `--border-radius-8`: 8px — breaking news badges, toggles, chips, form field
- `--border-radius-12`: 12px — smaller containers, blocks, utility
- `--border-radius-16`: 16px — small thumbnails (sidebar, headline)
- `--border-radius-24`: 24px — all cards, hero thumbnails, panels — default for most container UI
- `--border-radius-full`: 9999px — buttons, pills, avatar/headshot masks

### Border Width
*Stroke weight tokens for all bordered UI elements. Never set `border-width` with a raw value — always use a token. → `foundations/spatial.md`* 

- `--border-width-hairline`: 0.5px — subtle dividers, ghost borders
- `--border-width-thin`: 1px — default border for most UI elements; start here and update only based on specific needs
- `--border-width-slim`: 2px — checkbox, radio button
- `--border-width-thick`: 4px — strong emphasis, selected states
- `--border-width-heavy`: 6px — maximum weight, decorative accents

---

## Rules

- Use only tokens listed above. If a token is missing, flag it — do not invent values.
- Replace `{mode}` with `light`, `dark`, or `dynamic` based on the active `data-mode` context.
- Never reference primitive tokens (e.g. `--white-100`, `--neutral-90`, `--font-size-100`) directly in components.
- Never hardcode hex, rgb, hsl, or raw pixel values for color or typography.
- Always pair a typography class with a text color token — type class sets the shape, color token sets the ink.
- Choose typography category by purpose, not appearance. When in doubt, use Detail. → `foundations/typography.md`