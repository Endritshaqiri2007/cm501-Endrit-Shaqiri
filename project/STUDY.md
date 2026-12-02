# EPA 3 study guide (oral exam)

Short notes to explain every line of `index.html`, `styleguide.html` and `css/style.css`.
Line numbers are for `css/style.css` unless a file is named.

## 1. The big picture

- **One stylesheet** for all pages: `css/style.css`. Every page links it in `<head>`.
- **Tokens** = CSS custom properties (variables) like `--color-brand`. They are defined **once** in `:root` (line 24). All other rules use `var(--name)`.
- **Mobile first**: the base CSS is for a 320px phone. `@media (min-width: …)` adds columns when there is room.
- **Grid** for the page layout (2D: rows and columns). **Flexbox** inside components (1D: one row that wraps).
- File order: 1 Tokens → 2 Base → 3 Layout → 4 Components → 5 Style guide helpers. General first, specific last. Later rules win when specificity is equal (the **cascade**).

## 2. Tokens (lines 24–90)

| Token group | What to say |
|---|---|
| `color-scheme: light dark` | Tells the browser we support both themes. Form controls and scrollbars adapt. |
| `--color-*` (9 tokens) | text, muted, bg, surface, brand, brand-hover, on-brand, accent, border. Hex codes appear **only** here. |
| `--font-body` | System font stack. No download, so it is fast (EPA 1 performance), and it looks native. |
| `--font-mono` | Monospace for times and prices: digits have the same width, so they line up. |
| `--text-h1/h2/h3` | `clamp(MIN, PREFERRED, MAX)`. Example h1: `clamp(2rem, 1.5rem + 2.5vw, 3.25rem)`. Grows with the screen (`vw`) but stays between 32px and 52px. The `rem` part keeps browser zoom working. |
| `--text-body`, `--text-small` | 1rem (16px) and 0.875rem (14px). |
| `--line-height-*` | 1.6 for text (easy to read), 1.2 for headings (big text needs less). |
| `--measure: 65ch` | Max line length about 65 characters (`ch` = width of "0"). Brief asks 45–75. |
| `--space-1` … `--space-6` | 4, 8, 16, 24, 32, 48px in rem. The **only** values for margin, padding, gap. |
| `--radius`, `--border-*`, `--focus-ring` | Corners and line widths, also tokens so there are no stray `px`. |
| `--target-size: 2.75rem` | 44px. Tap targets are big enough (WCAG 2.5.8 asks 24px; 44px is comfortable). |
| `--max-width`, `--card-min`, `--underline-offset` | Content width, smallest card width, gap under link text. |

**Dark mode (line 77):** `@media (prefers-color-scheme: dark)` redefines **only the colour tokens**. All rules use the tokens, so the whole site switches. No other code is needed.

**Why rem?** `1rem` = the user's root font size (default 16px). If the user sets a bigger font or zooms, everything scales with it.

**Why are breakpoints numbers, not tokens?** Media queries **cannot read** custom properties. So `40rem` and `64rem` are written directly and documented at the top of the file.

## 3. Base (lines 94–184)

- `*, *::before, *::after { box-sizing: border-box }`: padding and border count **inside** the width. So `width: 100%` never gets wider than the parent.
- `body`: removes the default 8px margin, sets font, colour and background from tokens. `overflow-wrap: break-word` lets long words (the e-mail address) break instead of causing sideways scrolling.
- `h1–h3`: heading line height, no top margin, one bottom margin from the scale. `h4` (only on the style guide card) gets body size.
- `p, ul, dl, figure, blockquote`: margin only at the bottom (`margin-block: 0 var(--space-3)`). One direction = predictable spacing.
- `figure { margin-inline: 0 }`: browsers indent figures by 40px by default. We remove it.
- `p, li, dd { max-width: var(--measure) }`: readable line length.
- `img { display: block; max-width: 100%; height: auto }`: images never overflow; `height: auto` keeps the ratio (the HTML `width`/`height` still reserve the space, so no layout jump).
- `a`, `a:hover`: links in brand blue; on hover darker and thicker underline.
- `:focus-visible` (line 162): one visible ring for **keyboard** focus. `:focus-visible` (not `:focus`) means mouse clicks do not show it.
- `time`: monospace.
- `.skip-link`: moved up out of view with `transform: translateY(-200%)`. On `:focus` it slides back in. It stays in the accessibility tree (not `display: none`), so keyboard and screen reader users can use it.

## 4. Layout (lines 186–266)

- `body` (line 194) is a **Grid** with 3 rows: `auto 1fr auto` = header, main, footer. `1fr` gives main the free space, so the footer stays at the bottom on short pages. `min-height: 100vh` = at least the screen height.
- `grid-template-columns: minmax(0, 1fr)`: the single column may shrink to the screen. Without it a wide table would stretch the page (we found this at 320px on the style guide).
- Note: there are two `body` rules (base and layout). They **merge**; both apply. They are split by topic.
- `.container`: `width: min(100% - 2 * var(--space-3), var(--max-width))`. On a phone: full width minus 16px each side. On a big screen: 72rem. `margin-inline: auto` centres it.
- `main { padding-block }`: space above and below the content.
- `.home` (line 218): the home page **Grid with named areas**. Mobile: one column, areas stack in reading order.
- `.home > * { min-width: 0 }`: grid items default to `min-width: auto` (they refuse to shrink below their content). `0` allows shrinking, so nothing overflows.
- `.hero { grid-area: hero }` etc.: connects each element to an area name.
- **Layout change 1, 40rem (640px)**: two equal columns `1fr 1fr`; opening hours next to the picture.
- **Layout change 2, 64rem (1024px)**: columns `2fr 1fr` (2 : 1); prices next to opening hours; quote next to the picture; bigger gap.
- **Why these breakpoints?** Chosen by **content**, not by devices: at 40rem two short blocks fit side by side; at 64rem a single column would make lines longer than 75 characters.

## 5. Components (lines 269–564)

| Component | Key lines and why |
|---|---|
| **Site header** `.site-header` | Flexbox, `flex-wrap: wrap`, `justify-content: space-between`. Narrow: logo and nav wrap onto two lines. Wide: one row, logo left, nav right. No media query needed. |
| **Nav** `.nav ul` | Flexbox row that wraps, `list-style: none` removes bullets. `.nav a` is `inline-flex` with `min-height: 44px` (tap target). |
| Nav states | `:hover` = surface background + underline. `[aria-current="page"]` = text colour + orange line under it (an inset `box-shadow`). Styling by the ARIA attribute keeps HTML and look in sync. |
| **Button** `.button, button` | Works on `<a class="button">` (link to a page) and real `<button>` (form action). `inline-flex` centres the text. `font: inherit` because buttons do not inherit font by default. |
| Button states | `:hover` darker blue. `:focus-visible` ring in **text colour** (a blue ring on a blue button would be invisible). `:disabled` grey, dashed border, `cursor: not-allowed`. `.is-hover`/`.is-focus` only force the look on the style guide. |
| `.button-secondary` | Outline variant: transparent background, blue text. |
| **Card** `.card` | Surface background, radius, orange left border. `height: 100%` = cards in one row get the same height. |
| **Card list** `.card-list` | `grid-template-columns: repeat(auto-fit, minmax(min(var(--card-min), 100%), 1fr))`. As many 16rem cards per row as fit, stretched to fill. `min(…, 100%)` = on a tiny screen the card may be narrower than 16rem. **Responsive without a media query.** |
| **Form field** | Text inputs `display: block; width: 100%` = own line under the label. States: `:hover` darker border; `:focus-visible` blue border + global ring; `:user-invalid` orange border, only **after** the user typed (not on page load); `[aria-invalid="true"]` same look set from HTML; `:disabled` dashed and grey. Radio/checkbox: bigger, `accent-color` makes them brand blue. |
| `.hint`, `fieldset`, `legend` | Hint in muted small text. Fieldset with a thin border and radius. |
| **Table** | `border-collapse: collapse` = single lines. `td:last-child` = price column: right aligned, monospace, orange, `white-space: nowrap` so "€35 + part" stays on one line. |
| **Opening hours** `.hours dl` | A small Grid: `dt` in column 1, `dd` in column 2. `justify-content: start` keeps the columns compact. |
| **Quote** | Left border in brand blue, bigger text. |
| Captions, footer | Muted small text; `address { font-style: normal }` removes the default italics. |
| **FAQ** `details/summary` | Surface box; summary at least 44px high. |

## 6. Style guide helpers (lines 566–end)

- `.sg-section`: spacing and a line between sections.
- `.swatches`: same auto-fit grid as the cards. Each swatch background is `var(--color-…)`, so it shows the **real** token (also in dark mode).
- `.sg-row`: Flexbox row for the button examples.
- `.space-bar`: a blue bar whose width is set inline to `var(--space-n)`.
- `.table-scroll`: `overflow-x: auto`. A wide **data table** may scroll inside its own box; WCAG 1.4.10 allows this. In the HTML it has `tabindex="0"`, `role="region"` and an `aria-label`, so keyboard users can scroll it (axe rule "scrollable-region-focusable").

## 7. HTML changes in `index.html`

| Line | What |
|---|---|
| 8 | `viewport` meta: use the device width. Without it phones show a zoomed-out desktop page. |
| 14 | `<link rel="stylesheet" href="css/style.css">` replaced the old inline `<style>`. |
| 18 | `class="skip-link"`. |
| 21, 25 | `class="site-header container"`, `class="nav"`: hooks for Flexbox. Classes, not IDs, because they repeat on every page. |
| 36 | `<main class="home container">`: the Grid. |
| 37–42 | New `<div class="hero">` groups h1, text and button into **one grid area**. A `div` because it has no own meaning (not a section with a heading of its own). |
| 41 | The "Book a repair online" link now has `class="button"`: it looks like a button but is still a link, because it **goes to a page**. |
| 44, 66, 100 | Sections get classes `dates`, `prices`, `hours` for `grid-area`. |
| 47, 49, 57 | `ul.card-list` and `article.card`. |
| 112 | `figure.photo`. Still `loading="lazy"`: on phones it is below the fold. |
| 118–123 | New `div.quote` groups the blockquote and its source into one grid area. Source `<p class="source">`. |
| 134 | Footer link to the style guide. |

Semantics from EPA 2 stay: same landmarks, one h1, same heading order, same skip link, same `aria-current`. Other pages (`book`, `services`, `about`) only got the stylesheet link and the same classes.

## 8. Likely questions and short answers

- **"Why is the breakpoint at 40rem / 64rem?"** Content-based. At 40rem two blocks fit side by side. At 64rem one column gets too wide to read. rem so it follows zoom and font size.
- **"Why Grid here and Flexbox there?"** Grid for the page: two directions (rows and columns) and named areas. Flexbox for the header, nav and button rows: items in one line that wrap.
- **"Where is this colour defined?"** In `:root` at the top of `style.css` (light), and in the `prefers-color-scheme: dark` block (dark). Nowhere else.
- **"What does clamp() do?"** Picks the middle value, but never less than MIN or more than MAX. Headings grow smoothly with the screen.
- **"How did you prevent horizontal scrolling?"** `box-sizing: border-box`, `max-width: 100%` on images, `min()` in `.container`, `minmax(0, 1fr)` and `min-width: 0` on grid items, `overflow-wrap: break-word`, and `min(var(--card-min), 100%)` for cards.
- **"What is 400 % zoom?"** A 1280px screen at 400 % zoom shows 320 CSS px. So testing at 320px covers it (WCAG 1.4.10 Reflow).
- **"Why :focus-visible and not :focus?"** The ring shows for keyboard users, not after every mouse click.
- **"How does dark mode work?"** Only the colour tokens change in one media query; all rules use the tokens.
- **"How did you check contrast?"** WCAG contrast formula; all pairs are on `styleguide.html`. Text ≥ 4.5 : 1, UI parts ≥ 3 : 1. The lowest is the orange line on the card surface: 4.88 : 1.
- **"Did you use AI?"** Yes. Claude generated the HTML and CSS; I studied every line (see README "Design").
