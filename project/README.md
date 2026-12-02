# Campus PC Repair

**What it is:** A website for a student-run PC repair shop on campus, so that students can see prices and opening hours and book a repair online. The shop is **fictional**.
**Audience:** Students with a broken or slow laptop, mostly on their phone. They want to know what a repair costs, when the shop is open, and how to book.
**Pages:**
- `index.html` · Home: what the shop does, next dates, prices, opening hours
- `services.html` · Services: all repairs with prices (stub)
- `book.html` · Book a repair: booking form and short FAQ
- `about.html` · About us: who runs the shop (stub)

**What changes:** dates (check-up days, workshops) and prices (data for EPA 4).
**Live:** <https://endritshaqiri2007.github.io/cm501-Endrit-Shaqiri/project/> (after merge to `main`)

## HTML baseline (Session 4 · prerequisite for EPA 3)

Where each feature is used (file · element / line). Line numbers are from this version.

| # | Feature | Where (file · element / line) |
|:--:|------------------------------------------------------------|------------------------------|
| M1 | `lang`, `charset`, `viewport`, unique `title` ("Page · Site"), `meta description`, favicon | all pages · `<head>`; e.g. `index.html` lines 4–11, favicon `img/favicon.svg` |
| M2 | landmarks `header` `nav` `main` `footer`; skip link as first element | all pages; `index.html` skip link line 17, `main` line 33, `footer` line 119 |
| M3 | navigation as a list, identical on all pages, `aria-current="page"` | all pages · `<nav aria-label="Main">`; `index.html` line 23 |
| M4 | one `h1` per page, no skipped heading levels | `index.html` h1 line 35, then h2 / h3; `book.html` h1 line 28 |
| M5 | images: `alt` (or `alt=""`), `width`/`height`, `loading="lazy"` below the fold; one `figure` + `figcaption` | `index.html` · `<figure>` lines 107–110 (`img/pc-tower.svg`) |
| M6 | lists for lists; `article`/`section` with headings where they fit | `index.html` · dates `<ul>` with `<article>` from line 39; sections lines 39, 61, 95 |
| M7 | meaningful link texts; `<address>` with `tel:` / `mailto:` links | `index.html` · `<address>` line 121; link "Book a repair online" |
| M8 | `<time datetime="…">` for at least one date or time | `index.html` line 47 and the opening hours in the `<dl>` |
| M9 | one form: visible labels, right `type`, `autocomplete`, "(required)" + `required`, real `<button>`; `fieldset`/`legend` for groups | `book.html` · `<form>` lines 32–97; fieldsets lines 52 and 65; button line 96 |
| M10 | W3C validator 0 errors · axe 0 violations · keyboard: everything reachable, focus visible | see **Tests** below |
| O1 | responsive image: `srcset` + `sizes` or `<picture>` | not used (no photos yet) |
| O2 | data table with `<caption>` and `<th scope>` | `index.html` · price `<table>` line 66 |
| O3 | `<details>` / `<summary>` (e.g. FAQ) | `book.html` · FAQ lines 102 and 106 |
| O4 | `<dl>` for name–value pairs (e.g. opening hours, facts) | `index.html` · opening hours line 98 |
| O5 | `<blockquote>` with source, `<abbr>` with the expansion written out once | `index.html` · `<abbr>SSD</abbr>` line 64, `<blockquote>` line 113 |
| O6 | icon-only link or button with `aria-label` and `aria-hidden="true"` on the icon | not used |
| O7 | `<iframe>` with `title` (map, video), privacy considered | not used |
| O8 | `lang` on a passage in another language (e.g. `<span lang="de">`) | `index.html` · `<span lang="sq">` (Albanian) line 114 |

**Tests:** validator: 2 December 2026, Nu Html Checker (vnu.jar), 0 errors on all 4 pages · axe: 2 December 2026, axe-core 4.10, 0 violations on all 4 pages · keyboard: skip link is the first Tab stop on every page, all links and form fields reachable, browser focus ring visible · screen reader: not tested with a real screen reader yet (TODO: NVDA or VoiceOver). Instead, on 2 December 2026, I checked the Chrome accessibility tree: 1 h1 per page and no skipped levels; landmarks banner, navigation "Main", main, contentinfo; every form field has its label as its name; the e-mail hint is read as the description; both groups are read with their legend; the table has its caption and row/column headers

**AI use:** I used Claude to draft the HTML of the baseline. I read and checked every line myself.
