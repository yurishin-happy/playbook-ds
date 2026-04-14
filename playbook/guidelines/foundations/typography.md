# Typography

Every text style is a single semantic class from `src/typography-web.css`. Classes are named `{category}-{size}` with optional suffixes for weight or line-height variants (e.g. `.heading-500`, `.body-150-reading`, `.detail-90-bold`).

Never set `font-size`, `line-height`, or `letter-spacing` directly — always use a class.

- CSS primitives → `src/typography-primitive.css`
- CSS semantic classes → `src/typography-web.css`

---

## Categories

Choose by what the text *does*, not what it looks like.

```
Which category?                                           Font
│
├─ Section title, article headline?                       → Heading  (TT Norms Pro)
├─ Paragraph, article body, long-form content?            → Body     (TT Norms Pro)
├─ Button, tab, link, nav item?                           → Action   (TT Norms Pro)
├─ Score or stat rendered as a graphic element
│  (scorecard, highlights card, hero number)?             → Display  (Flama Condensed)
├─ Data table or stats grid?                              → Table    (TT Norms Pro)
└─ Everything else — labels, metadata, captions,
   team names, dates, abbreviations?                      → Detail   (TT Norms Pro)
```

Line-heights always snap up to the nearest 4px grid boundary — never down. Don't override them.

---

## Heading

All headings: Bold (700), Compact line-height, xxTight letter-spacing.
Sizes 150 and below: Standard line-height; 150 uses xTight, 125–100 use Tight letter-spacing.

Note: heading tokens define visual size and weight — they are independent of HTML tag choice (h1, h2, h3). Pick the token based on what the content is, not the tag.

```
When do we use heading tokens?
│
├─ Full-page article title on an article page?            → .heading-250  (40px)
├─ Primary featured article title on homepage?            → .heading-175  (28px)
├─ Section header (Highlights, More Headlines,
│  Expert Picks, Betting Spotlight)?                      → .heading-150  (24px)
├─ Related content header (You Might Also Like)?          → .heading-125  (20px)
├─ Article card title in a section grid?                  → .heading-125  (20px)
└─ Small or text-only article title (dense list)?         → .heading-100  (16px)
```

---

## Body

All body: Normal (450), Tight letter-spacing.
Default (no suffix) uses Comfy line-height for UI body text.
`-reading` suffix uses Reading line-height for long-form articles.

```
When do we use body tokens?
│
├─ Article deck or subtitle below the headline?           → .body-150
├─ Primary article body (larger font, long-form)?         → .body-150-reading
├─ Preview or summary text in a card?                     → .body-125
├─ Secondary article body or feature text?                → .body-125-reading
├─ Dense preview text (compact card layout)?              → .body-110
└─ Standard article body paragraphs (long-form)?          → .body-110-reading
```

---

## Action

All actions: Medium (500), Standard line-height.
Sizes 110–100 use Tight letter-spacing. Sizes 90–75 use None.

```
When do we use action tokens?
│
├─ Primary button or large tab?                           → .action-110
├─ Standard button, tab, or nav link?                     → .action-100
├─ Small button, secondary nav item, or top navigation
│  tabs (Sports, Watch, Fantasy, Betting)?                → .action-90
└─ Compact action or micro CTA?                           → .action-75
```

---

## Detail

Default weight is Medium (500). Use `-bold` suffix for Bold (700). `detail-90-normal` is the only Normal (450) variant.
All detail: Standard line-height.
Sizes 110–100 use Tight letter-spacing. Sizes 90–60 use None.

```
When do we use detail tokens?
│
├─ Prominent label or metadata?                           → .detail-125-bold
├─ Inline bold label (e.g. "Round 1, pick 3")?            → .detail-110-bold
├─ Standard inline label or player/team name?             → .detail-110
├─ Small label or caption?                                → .detail-100
├─ Emphasized small label?                                → .detail-100-bold
├─ Author name, date, read time, sport tag,
│  image caption, photo credit?                           → .detail-90
├─ De-emphasized metadata (secondary byline)?             → .detail-90-normal
├─ Emphasized compact metadata?                           → .detail-90-bold
├─ Category tag (NFL Mock Draft, College Football)?       → .detail-75
├─ Badge label (Live, New, Breaking)?                     → .detail-75-bold
├─ Byline under image or pull quote?                      → .detail-60
└─ Smallest emphasized label?                             → .detail-60-bold
```

---

## Display

All display: Flama Condensed, Bold (700), Compact line-height, None letter-spacing.

```
When do we use display tokens?
│
├─ Hero scorecard or large featured match number?         → .display-500  (80px)
├─ Standard scorecard number?                             → .display-250  (40px)
└─ Compact score in a tight layout?                       → .display-150  (24px)
```

---

## Table

**Alignment rule:** Numbers are right-aligned and use monospace figures. Text is left-aligned. Header alignment follows the body column it labels.

**Case rule:** Standard case is the default (no suffix). Uppercase adds `-upper` and applies `text-transform: uppercase`.

- Use `-upper` for column headers with stat abbreviations (GP, G, A, PTS) and short categorical stub labels
- Use standard (no suffix) for data cell values and full names (team, player, competition)

The first column — the **stub column** (`<th scope="row">`) — identifies each row. Use uppercase if it's a short label or abbreviation; standard if it's a full name.

```
When do we use table tokens?
│
├─ Data cell value or full name?                          → .table-90
├─ Emphasized data cell or stub column with a full name?  → .table-90-bold
├─ Column header with stat abbreviations (GP, G, A)?      → .table-90-upper
└─ Compact column header (tighter layout)?                → .table-75-bold-upper
```

---

## Rules

- Use a class from `src/typography-web.css` — never set `font-size`, `line-height`, or `letter-spacing` directly
- Choose category by **purpose**, not appearance — when in doubt, use Detail
- Always pair a typography class with a text color token — the class sets the shape, the color token sets the ink
- Reduce importance through a smaller size class — not through opacity or color
- Do not mix categories on the same piece of text

