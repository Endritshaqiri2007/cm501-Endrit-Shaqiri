# Campus Chess Club

**What it is:** A website for a student chess club, so that students can find club evenings and events and sign up for free. The club is **fictional**.
**Audience:** Students of all levels, mostly on their phone between lectures. They want to know when and where the club meets, what events are coming, and how to join.
**Pages:**
- `index.html` · Home: what the club is, next events, meeting times, club ladder
- `events.html` · Events: all club evenings, lessons and tournaments (stub)
- `join.html` · Join: sign-up form and short FAQ
- `about.html` · About us: who runs the club (stub)

**What changes:** event dates and the club ladder (data for EPA 4).
**Live:** <https://endritshaqiri2007.github.io/cm501-Endrit-Shaqiri/project/> (after merge to `main`)

## HTML baseline (Session 4 · prerequisite for EPA 3)

Where each feature is used (file · element / line). Line numbers are from this version.

| # | Feature | Where (file · element / line) |
|:--:|------------------------------------------------------------|------------------------------|
| M1 | `lang`, `charset`, `viewport`, unique `title` ("Page · Site"), `meta description`, favicon | all pages · `<head>`; e.g. `index.html` lines 4–12, favicon `img/favicon.svg` |
| M2 | landmarks `header` `nav` `main` `footer`; skip link as first element | all pages; `index.html` skip link line 17, `main` line 33, `footer` line 121 |
| M3 | navigation as a list, identical on all pages, `aria-current="page"` | all pages · `<nav aria-label="Main">`; `index.html` line 23 |
| M4 | one `h1` per page, no skipped heading levels | `index.html` h1 line 35, then h2 / h3; `join.html` h1 line 28 |
| M5 | images: `alt` (or `alt=""`), `width`/`height`, `loading="lazy"` below the fold; one `figure` + `figcaption` | `index.html` · `<figure>` lines 109–112 (`img/board.svg`) |
| M6 | lists for lists; `article`/`section` with headings where they fit | `index.html` · events `<ul>` with `<article>` lines 39–59; sections lines 39, 61, 74 |
| M7 | meaningful link texts; `<address>` with `tel:` / `mailto:` links | `index.html` · `<address>` line 123; link "Join the club in two minutes" |
| M8 | `<time datetime="…">` for at least one date or time | `index.html` line 47 and the meeting times in the `<dl>` |
| M9 | one form: visible labels, right `type`, `autocomplete`, "(required)" + `required`, real `<button>`; `fieldset`/`legend` for groups | `join.html` · `<form>` lines 32–92; fieldsets lines 52 and 69; button line 91 |
| M10 | W3C validator 0 errors · axe 0 violations · keyboard: everything reachable, focus visible | see **Tests** below |
| O1 | responsive image: `srcset` + `sizes` or `<picture>` | not used (no photos yet) |
| O2 | data table with `<caption>` and `<th scope>` | `index.html` · club ladder `<table>` line 79 |
| O3 | `<details>` / `<summary>` (e.g. FAQ) | `join.html` · FAQ lines 97 and 101 |
| O4 | `<dl>` for name–value pairs (e.g. opening hours, facts) | `index.html` · meeting times line 64 |
| O5 | `<blockquote>` with source, `<abbr>` with the expansion written out once | `index.html` · `<abbr>FIDE</abbr>` line 77, `<blockquote>` line 115 |
| O6 | icon-only link or button with `aria-label` and `aria-hidden="true"` on the icon | not used |
| O7 | `<iframe>` with `title` (map, video), privacy considered | not used |
| O8 | `lang` on a passage in another language (e.g. `<span lang="de">`) | `index.html` · `<span lang="fr">` line 77 |

**Tests:** validator: 2 December 2026, Nu Html Checker (vnu.jar), 0 errors on all 4 pages · axe: 2 December 2026, axe-core 4.10, 0 violations on all 4 pages · keyboard: skip link is the first Tab stop on every page, all links and form fields reachable, browser focus ring visible · screen reader: TODO (which one, what you checked)

**AI use:** I used Claude to draft the HTML of the baseline. I read and checked every line myself.
