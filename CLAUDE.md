# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal blog at [gfrm.in](https://gfrm.in), built with **Hugo**. Prose-first (essays on data, AI, Bayesian decision theory, investigations); only one legacy post uses executable code. Bilingual — English default, Hebrew translations with RTL.

Migrated from Quarto to Hugo in March 2026. The July 2026 cleanup missed the repo
root, which kept `contact/index.qmd`, `projects/index.qmd`, `.python-version`, a
`CNAME` contradicting the published one, and byte-identical copies of `static/`'s
`images/`, `fonts/`, `favicon.ico`, `og-default.png` and `profile.jpg`; all of it
was deleted in Aug 2026 and none of it was ever served. The last Quarto remnant was in the stylesheet and outlived both cleanups:
`div.sourceCode`, `pre.sourceCode`, `code:not(.sourceCode)` and a hand-written
`.sourceCode .kw/.dt/.st/.fu/.co` palette — Pandoc's token classes, which no
Hugo-built page has ever carried. Removed Aug 2026. If you find a reference to
`_quarto.yml`, `*.qmd`, `_freeze/`, `.sourceCode`, R, or `uv`/`pyproject.toml`
anywhere, it is stale — the live site is Hugo (`hugo.toml` plus the
`layouts/` tree), with one exception: `/book/` is built by mdBook from another
repository at deploy time (see **The book** below).

The published domain is the **apex**, `gfrm.in`, and everything now agrees on it:
`baseURL`, every canonical, `static/CNAME`, and the custom-domain setting GitHub
Pages actually holds (`gh api repos/gfrmin/gfrminsite/pages` → `cname: gfrm.in`,
`protected_domain_state: verified`).

`static/CNAME` used to say `www.gfrm.in`, and an earlier note here claimed that
file was what published the domain. It is not: this repo deploys with
`build_type: workflow`, where the custom domain lives in the repo setting and the
CNAME file in the artifact is inert — proved by the setting reading `gfrm.in`
through every deploy the www file was present for. So the file was a stale
artifact served at `/CNAME`, and a live hazard rather than a harmless one: had
anything ever applied it, the custom domain would have flipped to www and every
canonical on the site would have pointed somewhere GitHub was no longer serving.
Corrected to `gfrm.in` in Aug 2026.

Cloudflare DNS (all proxied): `gfrm.in` CNAME → `gfrmin.github.io`, `www.gfrm.in`
CNAME → `gfrm.in`. At the edge `www` 301s to the apex and `http` 301s to `https`,
so every route lands on `https://gfrm.in/`.

## Common Commands

```bash
# Dev server with live reload, including drafts
hugo server -D

# Production build (what CI runs)
hugo --minify

# Hugo version is pinned in `.hugo-version` (currently 0.165.0, extended).
# CI reads that file, installs exactly it, and fails if the two disagree.
# `hugo.toml` repeats it as a [module.hugoVersion] min, which only WARNs.
# Bumping the version means editing .hugo-version AND hugo.toml together.
```

### Mathematics

Math is rendered to **MathML at build time** via goldmark's passthrough extension and `transform.ToMath` (`layouts/_default/_markup/render-passthrough.html`) — no KaTeX, no JS, no CDN. Delimiters: display is `$$…$$` or `\[…\]`; **inline is `\(…\)` only**. A bare `$` is deliberately *not* an inline delimiter, because the prose is full of dollar amounts (`$200,000`); enabling `$…$` inline would silently turn money into math. When writing math in a post, always use `\(…\)` for inline.

## Architecture

### Content layout

- `content/posts/<slug>/index.md` — one directory per post, with `index.md` holding frontmatter and body. Per-post assets (images, `og-image.png`, demo gifs) live alongside in the same directory — Hugo page bundles, so `image: og-image.png` in frontmatter resolves relative to the post.
- `content/posts/<slug>/index.he.md` — Hebrew translation of a post (Hugo translation-by-filename). The English `index.md` and the Hebrew `index.he.md` are siblings; Hugo links them as translations automatically.
- **There is no `content/he/` tree.** Every Hebrew page is an `.he.md` sibling of its English
  counterpart — `content/_index.he.md` (homepage), `content/posts/<slug>/index.he.md` (posts),
  `content/series/<slug>/_index.he.md` and `content/categories/<slug>/_index.he.md` (taxonomy
  display titles) and `content/posts/_index.he.md` (the posts index — without it `/he/posts/`,
  the Hebrew menu's second item, rendered `<h1>Posts</h1>` and the English site bio for its
  meta description, because Hugo falls back to the section name). Hugo pairs them by filename.
  Hebrew currently covers the homepage, the posts index, the five Velotix posts, the
  election-night post (`election-night-station-by-station`), and the taxonomy titles those
  posts use; `/research/`, `/book/`, `/projects/` and `/contact/` are English-only
  and deliberately absent from the Hebrew menu.
- `content/work/`, `content/projects/`, `content/contact/`, `content/research/`, `content/cv/` — non-post sections.
- `content/archive.md` — the year archive, a **regular page** with `layout: archive`, not a
  section. As a section Hugo would also emit an empty `/archive/index.xml` (`[outputs]` gives
  every section an RSS feed) and advertise it in the head. As a regular page it has no date,
  which is why `baseof.html` now computes `og:type` from `and .IsPage (not .Date.IsZero)` —
  before that it announced itself as an article published on 0001-01-01.
- `content/categories/_index.md` (and `_index.he.md`) — the title and lede for the term index.
  Without the Hebrew sibling `/he/categories/` was headed "Categories" in English.
- `drafts/` at the **repo root** (not inside `content/`) is gitignored and used as a staging area for work-in-progress drafts before they're moved into `content/posts/`. This is separate from Hugo's own `draft: true` frontmatter mechanism, which is also used for in-tree posts that aren't yet public.

### Series (post sequences)

Most posts belong to a sequence. Series are a **Hugo taxonomy** (`series` in `hugo.toml`), one value per post, ordered by a separate `series_order` integer:

```yaml
series: [coding-agents]
series_order: 3
```

The frontmatter value is the **slug**; the display title comes from `content/series/<slug>/_index.md` (which also holds the series' intro prose, shown on `/series/<slug>/` and as the description on the `/series/` hub). Hebrew titles go in a sibling `_index.he.md`.

Templates: `layouts/series/taxonomy.html` (the `/series/` hub), `layouts/series/term.html` (one series), and two partials rendered by `single.html` — `series-banner.html` above the body ("Part 3 of 4 in ...") and `series-nav.html` below it (full ordered list plus prev/next).

**Do not hand-maintain cross-links between parts of a series.** Every Velotix post used to carry a "This is Part 3, see Parts 1/2/4/5" callout *and* a trailing italic copy of the same list, in both languages — twenty hand-maintained link sets that had to be edited whenever a part was added. Those were removed in favour of the generated nav. Contextual references inside the prose ("as covered in [Part 1](...)") are fine and were kept.

A post with no `series` simply renders no nav. Twelve posts are deliberately standalone.

### Discovery: how a reader finds anything

Sixty essays, most of them long. Five surfaces exist to answer *where do I start*
and *is there a post about X* without asking anyone to scroll ten screens of cards.

**Start here** (homepage, after the book block) is the one hand-curated list on
the site — the picks and the reason to read each one live in `data/starthere.yaml`, so the
whole thing is one file to reorder or rewrite. Since December 2026 it is a door for each
kind of first-time reader (a plain account of jack, the scoring idea, the lock, the audit of
the court's own tests); the specialist paths live in the homepage buyer cards and `/work/`.
It opens with `why-decision-theory-lost`, which is the site's actual front door: ~4,835 of the
7,666 people who have visited since Feb 2026 arrived on it from Hacker News, an
order of magnitude ahead of anything else. **Do not reorder the rest by pageviews.**
The research posts below it have under 20 readers each because they are new and
nothing links to them — unmeasured, not unpopular — and read-completion tells a
different story again (HN traffic completes at ~0.2–5%, the Velotix series at
15–37%). Analytics live in PostHog project **320861**, not the `POSTHOG_PROJECT_ID`
in the keyring. `layouts/partials/start-here.html` resolves
each `path` with `site.GetPage` and calls `errorf` when one does not resolve: a curated list
that silently drops a row is worse than no list. Five is the ceiling — a "start here" of ten
is the posts index again. English only; the Hebrew site is five Velotix posts, which the
series block already presents as a sequence.

**The tab row** (`layouts/partials/views-nav.html`) sits on `/posts/`, `/series/`, `/archive/`
and `/categories/` and names them as four views of one corpus: the full list with
descriptions, the same posts grouped into reading sequences, every title by year, the
corpus cut by subject. Series joined the row in the November 2026 rewrite, when it left the
main nav (the nav entry **Writing** points at `/posts/`). It is **English-only and
deliberately so** — the archive does not exist in Hebrew, and a tab row with tabs crossing
back into English is worse than no row.

**`/archive/`** is the only listing that fits on a screen or two. Dates use a literal Go
layout (`Jan 2`) rather than `:date_medium`, which is the one place on the site that is
allowed to: the year is already the heading, so repeating it in every row is noise, and this
page is English-only so the usual reason for the rule — English month names leaking onto a
Hebrew page — cannot apply. If the archive ever gains a Hebrew sibling, that line has to
change with it.

**Search** is client-side over a per-language corpus:

- `[outputFormats.SearchIndex]` in `hugo.toml` + `layouts/index.searchindex.json` emit
  `/search-index.json` and `/he/search-index.json`. `notAlternative = true` keeps it out of
  `baseof.html`'s `range .AlternativeOutputFormats`, which would otherwise advertise the
  corpus to feed readers next to the RSS link.
- The whole index is built into one map and handed to `jsonify`. Printing JSON field by
  field would be one apostrophe in a title away from a corpus that silently fails to parse.
- Body text is `.Plain | htmlUnescape`, capped at 4000 characters. **`.Plain` strips tags
  but leaves entities encoded**, so without the unescape every snippet read
  `the classics &mdash; using the`. The cap keeps the English corpus at ~170 KB.
- `assets/js/search.js` fetches it on the first *focus* of the box, not on page load and not
  on the first keystroke — so a reader who never searches pays nothing, and the download
  overlaps with the typing. No index structure, no stemmer, no library: 37 posts scored by
  substring over title/description/taxonomy/body is instant, and at this size beats a
  stemmer, because the queries that matter here are proper nouns.
- The result count is of **everything** that matched, not of the 50 that get drawn. A cap
  that silently rounds "31 results" down to the cap is a lie about the corpus.
- The control ships with the `hidden` attribute and is revealed by the script. Without
  JavaScript there is no working search, and a dead input is worse than none — the archive
  and the category index are the no-JS discovery path. `search.js` is loaded from
  `search-box.html` itself rather than `baseof.html`, because it is inert without that markup
  and only two pages carry it.

**Category proportions.** `/categories/` gives each term a bar scaled against the largest.
The mockup also carried a font-size-weighted tag cloud above the list; it was dropped as a
second drawing of the same data.

### Related posts

`layouts/partials/related-posts.html` uses Hugo's built-in `.Site.RegularPages.Related`, configured under `[related]` in `hugo.toml` (categories + date; **series is deliberately not an index**). It then filters out any post in the *same* series, because the series nav already lists those — related exists to reach *across* series. It also ignores `essays` and `data` as evidence of relatedness: both cover so much of the site that the election results listed a personal-knowledge-base post as related reading. A post needs one other category in common. Posts whose only related pages are same-series, or share only those two categories, render nothing, which is correct.

### URL shape (non-obvious)

Hebrew posts live at `/he/posts/<slug>/` — not `/posts/<slug>/he/`. A recent fix (commit ceb1c3c) corrected this in internal links; preserve the pattern when adding navigation or language-switcher code.

### Templates & styling

- `hugo.toml` — site config (baseURL, languages, taxonomies, menus, markup, outputs, minify).
- `layouts/_default/{baseof,list,single}.html` — base chrome plus list and single-page templates.
- `layouts/partials/` — `header.html`, `footer.html`, `schema.html` (JSON-LD), `share-buttons.html`, `darkmode.html`, `posthog.html`, `skip-link.html`.
- `layouts/shortcodes/callout.html` — callout shortcode.
- `layouts/shortcodes/election-night-table.html` — the election-night post's tables, read
  from that bundle's `night.json` (one file for both translations; list names are translated
  in the shortcode, every other string is in i18n). Values are joined with no-break
  characters so a bloc or a range never splits across lines; that, not overflow, was the
  failure at phone width.
- `layouts/shortcodes/stat-chart.html` — small charts (`stats` tiles, `dumbbell`, `bars`)
  drawn in HTML and CSS from a bundle's `charts.json`, where every title and label is keyed
  by language. No SVG and no script: text stays text, and RTL mirrors through logical
  properties (`inset-inline-start`) alone. Styles are the `.stat-*` block in `main.css`,
  on the existing tokens, so dark mode needs nothing extra. First used by
  `election-2026-polling-place-by-polling-place`. Optional keys: `max` (a fixed scale end, so two charts
  of one measure share a scale), `ticks` (values printed under the tracks), `sign: "-"`
  (prints a minus on the values and the non-zero ticks; bar lengths stay magnitudes, and bar values are `dir="ltr"` because a
  leading minus lands on the wrong side of its number in RTL), `marker` (drawn on `ref`
  rows only: a national threshold across a local bar compares unlike things). Data
  marks are ink, reference marks muted; teal stays the link colour.
- `layouts/_default/_markup/render-table.html` — every markdown table is wrapped in a
  focusable, named `.table-scroll` region (the election-night shortcode does the same). The
  `table` element keeps `display: table`: the old `table { display: block; overflow-x: auto }`
  stripped the table role in WebKit and could not be scrolled from the keyboard. A table's
  description goes in a paragraph **above** the box, tied with `aria-describedby` — a
  `<caption>` is as wide as its table and was cut off inside a narrower scroll box.
- `kicker:` in a post's frontmatter prints a one-word label above the `<h1>`. Used on the two
  election posts. It shows only on the post page, not in listings, search, feeds, tabs or
  share cards, so it cannot by itself tell two titles apart: the Hebrew titles were one word
  apart ("קלפי מול קלפי" / "קלפי אחר קלפי") until the night post became "ליל הבחירות, קלפי
  אחר קלפי" and dropped its Hebrew kicker, which would have repeated the title's opening.
- The table of contents is a sidebar from 992px and a collapsed `<details class="toc-inline">`
  above the body below that; as a sidebar on a phone it rendered after the article.
- `layouts/404.html`: GitHub Pages serves only the root `404.html`, so on a `/he/` path a
  small script fetches the Hebrew `/he/404.html` Hugo builds and swaps in its `<main>`, the
  brand, nav links, language link and footer line (an English footer under `lang=he` is
  bidi-scrambled). The menu and theme buttons are not replaced, only relabelled, because
  their click handlers are bound to the elements. The title comes from `notFoundTitle`.
- `assets/js/search.js` tells a corpus that failed to load from one with no matches, and
  both messages link the archive where the language has one; the full post list stays
  visible under either message. `fold` drops quotes and apostrophes (`" ' ‘ ’ ׳ ״`), so
  `ש"ס` typed on a Hebrew keyboard finds `ש״ס`, and `Ra'am` finds `Ra’am`.
- `.about-body ul li strong` is the homepage's teal bold; it used to be `main ul li strong`,
  which turned every bold lead-in in a post's list link-teal (and 4.19:1 on a callout).
  Links in callouts and quotes use `--brand-primary-hover`, for the same `--bg-code` reason.
- `layouts/_default/taxonomy.html` — term index (`/categories/`). Terms are not posts; before this existed they fell through to `list.html` and rendered as post cards with a bogus date and "0 min read".
- `i18n/{en,he}.toml` — **every** user-facing string in a template, not just the series chrome:
  nav labels, reading time, share buttons, the 404, the homepage section headings. Anything added
  to a template needs an entry in both files, and the two must stay key-for-key identical — a
  missing Hebrew key silently falls back to English, which is exactly the failure this replaced.
- `layouts/partials/category-tags.html` — the category chips. Centralised because two templates
  had drifted: both printed the raw frontmatter slug (`MACHINE-LEARNING`) instead of the term
  page's display title, and both built the href with `relURL`, which is not language-aware and so
  sent Hebrew readers to the English `/categories/<slug>/`. The partial resolves the term page and
  uses its own `.RelPermalink`.
- `layouts/_default/_markup/render-image.html` — markdown image render hook, adding
  `loading="lazy" decoding="async"` and resolving the destination against the page bundle so `src`
  is an absolute `RelPermalink` rather than a bare filename.
- `layouts/partials/post-card.html`, `layouts/partials/project-card.html` — the two card
  types. Both take a `level` in their dict context which sets the heading tag, because the
  same card renders under a page `<h1>` on a listing (h2) and under a section `<h2>` on the
  homepage (h3). Note that `<{{ $h }}>` does **not** work — Go's contextual autoescaping
  emits a literal `&lt;h2`; the open and close tags are built as whole strings and marked
  `safeHTML`. Post cards were duplicated between `list.html` and `index.html` before this
  and had drifted apart on heading level and thumbnail markup.

  A card thumbnail links to the same URL as the title beside it. When it adds nothing —
  a post's og-image, or one of the five generated gradient cards in `data/projects.yaml`
  that show only the project name — the image is `alt=""` and the whole anchor takes
  `tabindex="-1" aria-hidden="true"`, so the card is one link rather than two and a screen
  reader does not read the title twice. `project-card.html` decides this per entry from
  whether `alt` is empty, so the three real screenshots (kana, docaviv+, Scalibur) keep
  their descriptive alt and stay exposed. **Do not "fix" an empty `alt` by describing the
  image** — for those five there is nothing to describe that the heading does not say.
- `layouts/partials/project-row.html` — the same data as a full-width row: thumbnail beside
  the prose, or prose alone at a 68ch measure when there is no image. `/projects/` uses it for
  every entry at full length; the homepage used it for the single `hero: true` entry until
  the November 2026 rewrite took projects off the homepage (`hero` and `featured` in
  `data/projects.yaml` are now unused by any template, kept for the day a teaser returns).
  It prints **where the link goes** under the title — the host for a
  hosted thing, `owner/repo` for a GitHub URL — derived from the URL rather than stored,
  because a second field is one more thing to keep true. It is suppressed when it would
  merely repeat the title (accessinfo.hk).

  `/projects/` groups the entries by `kind` in `data/projects.yaml` (`use` = live and hosted,
  `code` = a repository), because thirteen rows in one list asked the reader to work out from
  each description whether a thing was a website or a checkout. `layouts/projects/list.html`
  **fails the build** if the two groups do not add up to the whole file: a misspelt `kind`
  would otherwise drop a project from the site without a trace. The card grid could not carry
  that page: the descriptions run from 108
  characters to 862, so half of it was ragged and the longest sat in a 45-character column.
  The row links only its title — a separate "View on GitHub" CTA was a second link to the same
  URL, and it was wrong for the five entries that are not on GitHub at all.
- **The homepage is a pitch, not a bio** (November 2026 rewrite, written against the
  October 2026 market research): the proposition in one sentence (`.lede`), one paragraph,
  three proofs with their evidence (`.proof-grid`), **Who I work with** — three stacked
  cards, one per buyer (teams shipping LLM systems; banks and insurers under HKMA ART and
  MAS; evaluation and oversight research), each in that buyer's vocabulary with a reading
  path (since December 2026, each card's first links are essays written for that buyer:
  engineers, risk teams, researchers) — the availability box pointing at `/work/`, `/cv/` and `/contact/`, a credentials
  strip, then **the book** (English only, with a status line from `data/book.yaml`, #53),
  start here, and the three latest posts. The series list and the projects grid left the
  English homepage (the Hebrew one keeps the series list: five of its seven posts are one
  series); `/projects/` is one link away. The English homepage also emits the site's one
  `Person` JSON-LD record (`layouts/partials/person-schema.html`). Regulator facts on the
  homepage and `/work/` were re-checked against the regulators' own texts on 5 December 2026:
  HKMA ART, 15 October 2026, whose Annex C concept note on agentic AI already sets out an
  inventory of material agents and a kill switch and says the HKMA is *exploring* an
  industry-level registry (the discussion paper it promises had not appeared by 5 December; gfrminsite#75 tracks it), and Project SAGE, 2 November 2026, whose four areas include agent identity, "Know Your Agent", verifying an agent's identity and delegated authority;
  MAS Guidelines, 7 October 2026, in force 7 October 2027 in phases: Sections 3 and 4
  (oversight, inventory) from 7 October 2027, Sections 5 and 6 (life-cycle controls,
  including logs and human oversight, para 5.9) by 7 October 2028 (para 1.8). Re-check
  before restating them.
- `/work/` is the selling page: the same three buyers, each with the problem in their
  words, what gets built, one example (only what the CV already says about HSBC), what to
  read, then the work in the field's terms as a table and how an engagement runs. No rates,
  no testimonials, no availability date: the contract decision is live, so "open to" stays.
  The nav is Home · Work · Research · Book · Writing · CV · Contact.
- `/cv/` is a section like `/contact/`: the CV as a page. The two-page PDF is
  `static/guy-freeman-cv.pdf`, linked from `/contact/` only, and is replaced by hand
  when the CV in the Drive folder changes. **Neither carries a phone number or a
  postal address**: the site is public, and the Drive CVs, which do carry the number,
  are for direct applications. Strip the contact line before replacing the PDF.
- The share cards are drawn by `scripts/make-og-cards.py` from TTF instances of the
  site's own woff2 fonts (not committed; see the script's docstring):
  `static/images/og-default.png` for every page without its own, and
  `static/images/og-book.png` for the book, named in `layouts/index.bookhead.html`.
- `layouts/partials/darkmode-init.html` — sets `data-theme` from a blocking script in
  `<head>`. It has to run before the first paint; when this lived with the toggle wiring at
  the end of `<body>`, dark-mode readers saw the whole page render light and then flip.
  `layouts/partials/darkmode.html` keeps only the click handler, which needs the button in
  the DOM. Which icon shows is CSS off `data-theme`, not inline styles from JS. Every
  `localStorage` access is wrapped — it throws outright in some privacy modes — and a value
  is written only on a real click, so a reader who has never chosen keeps following their OS.
- `layouts/index.html`, `layouts/404.html` — homepage and 404 overrides.
- `assets/css/main.css` — active stylesheet (Hugo asset pipeline).
- `assets/js/search.js` — the only JavaScript on the site that is not inline in a partial.
  Minified and fingerprinted, with an `integrity` hash, and loaded only by the two pages that
  carry a search box.
- `static/` — served verbatim at the site root (includes `CNAME`, `favicon.ico`, `robots.txt`, `images/` for non-post-bundle images).

### Post frontmatter conventions

Standard keys seen across current posts:

```yaml
---
title: "..."
subtitle: "..."                     # optional, rendered under title
description: "..."                  # used for <meta name="description"> and og:description
author: "Guy Freeman"
date: YYYY-MM-DD
draft: true                         # work-in-progress; hide from production build
categories: [essays, bayesian, ...] # taxonomy; renders at /categories/<cat>/
series: [coding-agents]             # optional; slug, not display title (see Series above)
series_order: 3                     # required whenever series is set
linkTitle: "Part 3: The Takedown"   # optional; short form used in series nav and related lists
image: og-image.png                 # optional, relative to page bundle; falls back to site default (layouts/_default/baseof.html:19)
drafted_with: claude                # optional; prints one i18n line under the byline (#52). Set it on any post a Claude session drafted.
---
```

**Frontmatter text is not markdown.** `title`, `subtitle` and `description` are emitted raw into `<h1>`/`<p>`/`<meta>`, so goldmark's typographer never sees them and a literal `---` stays three hyphens on the page and in the OG card. Body prose may use `---`; frontmatter must use a real em-dash (`—`). Ten files were fixed for this in Aug 2026 — do not reintroduce it.

**Categories are kept above a floor of roughly two posts each.** A one-post category is a tag on one thing, not a navigation aid. In Aug 2026 the set was consolidated 30 → 15: near-synonyms were folded into one label (`iot`/`raspberry-pi`/`ble`/`health` → `hardware`) and `regulation`/`dmca`/`privacy` were merged into a single `policy` category rather than deleted. `hardware` is the one deliberate singleton. Category pages are `noindex, follow`, so renaming them carries no SEO cost.

Display titles for categories whose slug reads badly in title case (`ai` → "AI", `machine-learning` → "Machine Learning") come from `content/categories/<slug>/_index.md`.

The site default OG image is configured in `hugo.toml` under `params.ogImage`; omitting `image:` from a post's frontmatter is fine — the template falls back gracefully. The recent batch of April 2026 drafts (`accuracy-paradox`, `alignment-axiom`, etc.) omit `image:` entirely and are a good pattern to copy.

### Bilingual navigation

Menus are defined **per language** (`[languages.en.menu]` / `[languages.he.menu]` in `hugo.toml`),
never as one shared `[menu]` block. A shared block emits the same literal `url` values on both
sides, so every Hebrew nav link pointed at `/posts/`, `/series/` and so on — the English pages —
and a Hebrew reader was thrown out of the Hebrew site by any click. For the same reason the brand
link and the RSS link use `.Site.Home.RelPermalink`, not `"/" | relURL`.

The header carries a permanent language toggle: it resolves to the current page's translation when
one exists and to the other language's homepage otherwise, so it is never a dead link. The old
per-post `translation-link` was removed as a duplicate of it (its CSS lingered until Aug 2026).

The nav marks the current section by **comparing paths in the template, not with
`.IsMenuCurrent`** — that only matches entries Hugo can resolve to a `Page`, and these are
defined by literal `url` (see above), so it never matched and `.nav-link.active` was an
unreachable rule for as long as it existed. The comparison is exact for the home entry and
a prefix for the rest, so a post lights up Posts; home has to be exact because `/` and
`/he/` are prefixes of every page in their language. It also sets `aria-current="page"`.

Dates use `time.Format ":date_medium"`, not `.Date.Format "Jan 2, 2006"` — the latter is a literal
Go layout and printed English month names on Hebrew pages.

`[languages.he.params]` in `hugo.toml` carries a Hebrew `description`. Without it every Hebrew
page that has no description of its own fell back to the English bio, because a top-level
`[params]` block is shared across languages.

`layouts/_default/rss.xml` exists for one reason: Hugo's internal feed template hardcodes the
channel description as the English string "Recent content on <site title>", which shipped
untranslated inside the Hebrew feed. It reproduces the internal template field for field and
takes the description from the page or the site instead. If you touch it, re-validate every
feed parses — `public/index.xml`, `public/he/index.xml` and each section's.

### The design system: Ink & ochre, and one type scale

Both were reworked in Aug 2026 after the old palette read "too bright and dull" and the
type had drifted. **Colours are authored in oklch and converted to hex**, so lightness
and chroma stay comparable across tokens; the previous palette put a cool grey ink
(hue ~200) on a warm cream ground (hue ~85), which is most of why the greys read muddy.
The ground is parchment `#efe7d9`, the ink a warm near-black, and there are **two
accents at matched oklch lightness and chroma differing only in hue** — teal
`--brand-primary` for links, ochre `--brand-secondary` for structure. The ochre is
load-bearing, not decorative: it takes the `h2` rules and the availability box, and it
is the only colour on a page that otherwise has none. Dark mode is a *warm* dark; a
neutral grey dark under a parchment light theme reads as two unrelated sites.

**Every token clears 4.5:1 against the surface it sits on.** `--text-muted` is the one
that nearly didn't — it is used for metadata at 13px, which is normal-size text, so it
needs the full ratio, not the large-text 3:1. Re-check with a contrast calculation
before moving any of these, and note the old availability box was white on `#c55a44`
at 4.3:1, i.e. under AA — that is what the new ochre fixed.

`--brand-primary` is a different teal per theme, so any `rgba()` built from it must read
`--brand-primary-rgb`, defined in both `:root` and `[data-theme="dark"]`. Keep the hex
and the triple in step when either moves.

**`--text-muted` does not clear AA on `--bg-code`** — 4.42:1 on the light theme. It is fine
on `--bg-page` (4.79) and `--bg-card` (5.37), which is why it took until the search box to
surface. Placeholder text is text, so the search input's placeholder is `--text-secondary`
(5.16); the magnifier icon beside it keeps `--text-muted`, which is a graphic and only owes
3:1. Anything new that puts small text on the code ground needs the same check.

**Type is four roles and one scale.** `--font-display` (titles), `--font-body` (prose),
`--font-ui` (anything you *scan* rather than read — nav, metadata, chips, counts,
buttons, forms, footer), `--font-mono` (code). Display and body are both Literata;
that is deliberate, and the contrast between a heading and its prose comes from size
and weight, not from a second family.

The scale is **eight steps** (`--fs-h1` … `--fs-micro`) and **three line-heights**
(`--lh-tight/snug/loose`). It replaced twenty distinct font sizes — five of which sat
between 16.8px and 20px, and seven between 11px and 15px — and six line-heights on a
continuum. **Do not add a step without deleting one**; that drift is exactly what this
replaced. The mobile block overrides `--fs-h1/h2/h3` on `:root` rather than restating
each heading, so there is one place to look.

Two sizes are deliberately *off* the scale, and both must stay off it:
`:not(pre) > code` uses `0.9em` because inline code should track whatever it sits in;
and the contact form's inputs are `16px` absolute at ≤575px because iOS Safari zooms
the viewport when a focused control is under 16px.

Fonts are **self-hosted woff2 subsets — the site makes no external requests**, and
that is worth preserving. Literata (variable, opsz + wght) replaced Fraunces, which
was a display face being asked to set both 38px headings and body prose. `baseof.html`
preloads the body face and the UI face **in both languages**: this revises an earlier
note that preloaded Fraunces on English only, and the reasoning changed with the face —
Fraunces drew only headings, which on a Hebrew page are Hebrew glyphs it does not
carry, whereas Literata is the body face and Hebrew prose is full of Latin (dates,
digits, proplang, Booking.com).

RTL is handled by paired `.rtl-content` overrides for physical `margin-`/`padding-`/
`border-left|right`, and every such rule has its pair — except where a **logical**
property is simply correct, as in `.reading-time::before { margin-inline-end }`. Prefer
the logical property in anything new; it needs no pair.

`@media (prefers-reduced-motion: reduce)` must cover `transition-duration` and
`scroll-behavior`, not only `animation-duration` — the stylesheet has 19 transitions
including card lifts and an image zoom, and they all kept running when it did not.

### Code blocks and syntax highlighting

`hugo.toml` sets `noClasses = false`, so Hugo emits
`<div class="highlight"><pre class="chroma"><code class="language-x">` with
`<span class="k">`-style tokens inside. **Nothing in the stylesheet defined those
classes**, so until Aug 2026 every code block on the site rendered as flat,
unhighlighted text and the `style = "monokailight"` setting was inert. Worse, no
`font-family` ever named a monospace, so code fell to the browser default — Courier,
Menlo or Consolas depending on the reader's machine.

`assets/css/syntax.css` supplies the token colours and is **generated — do not
hand-edit**. Light is chroma's `xcode`, dark is `github-dark`; both have their
background and base colour stripped so a block takes `--bg-code` and `--text-primary`
from the palette rather than carrying a third set of colours, and every token that fell
below 4.5:1 against `--bg-code` was walked in oklch until it cleared. It is
concatenated with `main.css` via `resources.Concat` in `baseof.html`, so the page still
makes one stylesheet request.

`main.css` owns the container (`.highlight`, `.highlight pre`) and the mono face.
Inline code is `:not(pre) > code` — the old `code:not(.sourceCode)` also matched the
`<code>` *inside* a highlighted `<pre>`, so every block got a second background, a
border and the link colour on top of its own.

### CSS gotcha: `main li a` underlines list links

`main p a, main li a` give content links a subtle underline. Any list-based component whose
links are *titles* rather than prose therefore gets an underline the post cards do not have —
`.start-here-item .listing-title a` cancels it for that reason. `/archive/` goes the other
way and keeps it: its titles are ink rather than teal, so the underline is the only thing
marking them as links on a page that is nothing but links.

### CSS gotcha: no border-box reset

`assets/css/main.css` has **no** global `box-sizing: border-box`. Anything given an explicit
`width` alongside padding has to set `box-sizing` itself or the page scrolls sideways. `#content`
does exactly this: it needs `width: 100%` because it is a flex item of the sticky-footer `body`
and its `margin: 0 auto` would otherwise shrink it to fit its content.

### RTL

Don't set `dir="rtl"` on `<html>`. RTL is scoped to content via CSS class, not the root element — a prior attempt to flip the whole page broke layout (commit af3013e). If touching language/direction code, preserve this.

The navbar and the footer sit **outside** `.rtl-content`, so they need their own handling and
get it from `html:lang(he) .navbar-container, html:lang(he) .footer-container { direction: rtl }`.
Two things depended on it: a flex row follows `direction`, so the brand moves to the top right
and the copyright to the bottom right without a second `row-reverse` rule; and the footer line
mixes scripts (`© 2026 <name>. <licence> CC BY-SA 4.0`), which in an LTR paragraph the bidi
algorithm reordered into nonsense. Note the nav **links** never needed this — they are inline
boxes of Hebrew text in one bidi run, so the browser already reversed them. Below 768px
`.navbar-menu` is `flex-direction: column`, which `direction` does not disturb.

Type stacks live in `--font-sans` / `--font-serif` rather than as literals, because
`html:lang(he)` overrides them to name real Hebrew faces. Neither Fraunces nor Georgia nor the
Latin subset of IBM Plex Sans carries Hebrew, so every Hebrew glyph used to fall through to
whatever the browser calls `serif`/`sans-serif`. The Latin names stay **first** in the Hebrew
stacks — fallback is per-glyph, so digits and Latin words still set in them. For the same
reason `baseof.html` preloads `fraunces-latin.woff2` on English pages only: Fraunces draws
only headings, and on a Hebrew page the headings are Hebrew.

## The book (`/book/`)

*A Court for Agents* is published at `/book/`, but its source is **`gfrmin/agent-court`**
(`chapters/`, `book.toml`, `theme/`). That repository has its own session: changes to the
book, or to agent-court's CI, go through it, not through this repo. `publish.yml` has four
jobs:

- **`book`** has read-only permissions. It resolves an agent-court commit, checks it out,
  builds it with mdBook, checks every page can take the head fragment
  (`inject-book-head.py --check`, so a bad book fails here and the build falls back), and
  uploads it as an artifact: `book-site` (kept 90 days, uploaded on **every** non-PR run,
  nightly ones included, so the fallback never runs dry), or `book-site-pr` (1 day) on a pull
  request, so PR runs cannot crowd master's books out of the fallback's lookup. mdBook runs
  only here because `book.toml` can name preprocessors, which run commands, and this job
  holds no deploy rights. The commit is:
  - the `book_sha` input of a `workflow_dispatch`, which must be on agent-court's master;
  - otherwise, the last commit agent-court's `book` workflow built **green on a push to
    master**. Runs must come from `gfrmin/agent-court` itself, because a fork's PR from a
    branch named master also reports `head_branch=master`.

  It is never the moving HEAD, so a broken chapter does not reach this site.
- **`build`** runs Hugo and downloads the book. **If the `book` job failed for any reason,
  it falls back to the last `book-site` artifact from a run on this repo's master and
  warns**, so the blog deploys regardless. `scripts/inject-book-head.py` then inserts
  Hugo's `BookHead` output (`layouts/index.bookhead.html`: the PostHog partial, the
  site's `analytics-events.html` called with `(dict "book" true)` so read depth on
  mdBook's `#content > main` is sent as **`book_progress`** rather than `post_progress`,
  and a home link in mdBook's menu bar) before `</head>` in every book page except `toc.html`.
  It edits static files only, and adds a robots `noindex` to the book's `404.html`. It
  writes `public/build-id.txt` (`blog=<sha> book=<sha>`). On a nightly run it then compares
  that with what Pages serves and, if they match, sets `deploy=false`, so the run builds
  but neither deploys nor purges.
- **`deploy`** is unchanged.
- **`purge`** polls GitHub Pages directly, bypassing Cloudflare
  (`scripts/origin-build-id.sh`: `--resolve gfrm.in:443:185.199.108.153 -k`, because Pages
  holds no certificate for a proxied domain; cache-busted per run, because Pages' CDN keeps
  each URL ~10 minutes), until it serves this run's `build-id.txt`. Then it runs `purge_everything`.
  Purging any earlier lets Cloudflare re-cache the previous build from Pages' own CDN.

**Refreshes:**
- every deploy here;
- nightly at 03:17 UTC, which builds but **does not deploy or purge** when the deployed
  `build-id.txt` already matches;
- agent-court's dispatch, if that repo holds a `GFRMINSITE_DISPATCH_TOKEN`: a fine-grained
  PAT on this repo with **Actions: write only**. Not `repository_dispatch`, which needs
  Contents: write and with it the power to push here.

**mdBook is pinned here**: `.mdbook-version` + `.mdbook-sha256`, installed by
`scripts/install-mdbook.sh`, which verifies the checksum. Bump the two files together, and
take the hash from `gh api repos/rust-lang/mdBook/releases/tags/v<ver>` (`.digest`). If
agent-court pins a different version, the build warns rather than fails. The `book` job
fails if the built menu bar loses `.right-buttons`, where the home link goes, which mdBook
0.5 changed. `site-url` lives only in agent-court's `book.toml`.

**The link.** `/book/` is written once, in the English menu entry with
`identifier = "book"`. `layouts/partials/book-url.html` reads it, or calls `errorf`, for
both the homepage and the 404. On a `/book/` path the root 404 calls `location.replace` to
`/book/404.html` (mdBook's own) while still parsing, before the blog's PostHog, which waits
for `load`, can run. That costs the requested URL in the address bar and serves the 404 with
status 200 (hence its `noindex`). Swapping the content in place, as the `/he/` branch does,
is not an option: mdBook's sidebar, search and theme are scripts, which `innerHTML` does not
run, and `document.write` broke the blog's own scripts.

The book has no math, and MathJax (cdnjs) should stay off in `book.toml`; if math ever
arrives, render it at build time.

## Deployment

- Push to `master` → `.github/workflows/publish.yml` builds the book and the site and deploys
  to GitHub Pages; a nightly run and a book dispatch do the same (see above). A red run
  can still have deployed: when only the `book` job failed, the deploy went out with the
  previous book.
- Custom domain `gfrm.in` (the apex; see the top of this file), DNS via Cloudflare.
- **Cloudflare caches aggressively**, so a deploy is not visible until the cache is purged.
  The `purge` job does this after every deploy, once Pages serves it (`purge_everything` on zone `gfrm.in`,
  `a8f9ffe2e792e663242e5e5e7c03d5ff`) using the repo secret `CLOUDFLARE_CACHE_PURGE_TOKEN`.
  That is CI's own token, `gfrminsite-ci-cache-purge`: Cache Purge on gfrm.in only, with a
  keyring copy at `CLOUDFLARE_GFRMINSITE_CI_PURGE_TOKEN`. If the job fails, purge by hand
  and fix the token.
