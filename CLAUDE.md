# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Hugo static website for **Zaanse Wielerclub DTS** (Door Training Sterk), a Dutch cycling club founded in 1921. All site content is in Dutch. Built on the `hugo-fresh` theme (Bulma CSS).

## Commands

```bash
hugo server              # dev server at http://localhost:1313/ with live reload
hugo --gc --minify       # production build into public/ (same as CI)
```

There are no tests or linters; a successful `hugo` build is the check.

## Architecture

### Configuration (`hugo.yaml`)
Almost all site-wide structure lives here: navbar (with dropdowns), hero section, footer quick-link columns, sidebar, homepage section tiles and sponsor logos (`params.hero.clientlogos`, files in `static/images/logos/clients/`). Notable settings:
- `markup.goldmark.renderer.unsafe: true` — raw HTML in markdown is allowed and widely used.
- `disableKinds: [taxonomy, taxonomyTerm]` — no tags/categories pages.
- The theme is imported as a Hugo module path `github.com/StefMa/hugo-fresh`, resolved from `themes/github.com/StefMa/hugo-fresh/` (no `go.mod`).
- `hugo.toml.old` is a stale previous config; ignore it.

### Theme (vendored, customized)
`themes/github.com/StefMa/hugo-fresh/` and `themes/github.com/jgthms/bulma/` are **committed directly into this repo** (not live submodules — `.gitmodules` is stale and points at paths that don't exist). The theme has club-specific edits, e.g. the `nieuws` layout in `layouts/_default/nieuws.html` and `layouts/partials/single/nieuws_single.html`. Edits can be made in the theme or overridden in the root `layouts/`.

### Root `layouts/` overrides
- `layouts/shortcodes/`: reusable components used from markdown — `newsimage`, `cta`, `faq`, `form`/`lidworden`/`proefles`/`proefles-jeugd` (sign-up forms), `event-schedule`/`event-day-card`/`points-table` (race pages), `verzet-rekentool` (gear calculator).
- `layouts/_default/nieuws-overview.html`: the news listing page (used by `content/nieuws/overview.md`).
- `layouts/contact.html`, `layouts/partials/{footer,hero-body}.html`.

### Content
- `content/nieuws/`: news articles (`layout: nieuws`).
- `content/categorie/`: rider categories (jeugd, nieuwelingen, junioren, sportklasse, elite/belofte).
- `content/wedstrijden/`: race pages.
- `content/*.md`: standalone pages (contact, lid-worden, trainingen, koersklas, ...).
- `content/_to_delete/`: obsolete content, not to be edited.

### Deployment
`.github/workflows/pages.yaml` builds with Hugo extended **0.152.2** (`--gc --minify`, TZ Europe/Amsterdam) and deploys to GitHub Pages on push to `master`. `public/` is gitignored.

## Content Authoring Rules

### Never add an H1 (`# ...`) heading in markdown
The page title is rendered as the `<h1>` by the layout from the frontmatter `title`. Do not start content with `# Title` or use `#` headings anywhere in the body; use `##` and lower. Set or change the visible page title via `title:` in the frontmatter.
### News article frontmatter
```yaml
---
title: "Article Title"
date: 2025-01-15
layout: nieuws
sidebar: false
include_footer: True
image: "/images/news/<topic>/image.jpg"   # header image, also used on the overview
---
```
Standalone pages typically use `sidebar: True`, `sidebarlogo: logo`, `include_footer: True`.

### Images
Put news images in a per-topic folder `static/images/news/<topic>/` and reference them with root-absolute paths (`/images/news/...`). In the body use:
```markdown
{{< newsimage src="/images/news/<topic>/photo.jpg" alt="Description" caption="Optional caption" >}}
```

### Internal links
Use `ref`, e.g. `[KOERS•KLAS]({{< ref "koersklas.md" >}})`, so broken links fail the build.
