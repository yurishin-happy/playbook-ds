# Table

For the full token list, see `foundations/token-list.md` — Table section.

---

## Rules

- No zebra striping — rows are separated by `--table-base-border-secondary` divider lines only
- No outstroke — the table container has no surrounding border; it sits flush on the section canvas
- Use `border-collapse: separate; border-spacing: 0` — required for row hover radius to work
- Always use table-specific tokens — never substitute `surface-*` or `utility-*` tokens for table backgrounds and borders

## Column alignment

- **Numeric columns** (W, L, PCT, stats, scores) — right-aligned, monospace (`font-variant-numeric: tabular-nums`)
- **Text columns** (team name, player name, labels) — left-aligned
- **Header alignment follows body** — each header cell aligns to match its body column content (right for numbers, left for text)

## Row hover

On hover, the row background fills with `--table-body-row-background-hover`. The row borders disappear so only the fill is visible:

- Set `border-bottom-color: transparent` on the hovered row's cells
- Set `border-bottom-color: transparent` on the row directly above using `tr:has(+ tr:hover) td`
- Apply `--border-radius-8` to the first and last cell to round the row ends:
  - `td:first-child` → `border-radius: 8px 0 0 8px`
  - `td:last-child` → `border-radius: 0 8px 8px 0`

## Token mapping

| Anatomy | Token |
|---------|-------|
| Table background | `--table-base-background` |
| Header row background | `--table-header-row-background` |
| Header text | `--table-header-text` |
| Header typography | `.table-75-bold-standard-none-upper` |
| Body typography | `.table-90-normal-standard-none` |
| Header / body separator | `--table-base-border-primary` |
| Row divider | `--table-base-border-secondary` |
| Body text primary | `--table-body-text-primary` |
| Body text secondary | `--table-body-text-secondary` |
| Row hover background | `--table-body-row-background-hover` |
