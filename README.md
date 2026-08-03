# Indigo Night

Dark indigo, editor-inspired Hugo theme for developer portfolios. A
skills taxonomy links roles and projects; includes dark/light mode, a
career journey graph, project filtering, and i18n.

**Demo:** https://lorainemg.github.io/

## Requirements

- Hugo **v0.158.0+**. The standard build is enough — the theme has no
  SCSS and does no image processing, so Hugo **extended** is *not*
  required. (0.158 is the floor because the templates use
  `site.Language.Locale` and `hugo.Data.*`.)
- Node.js **v22.13+** — the theme styles with Tailwind CSS 4 via Hugo's
  `css.TailwindCSS`, which runs the Tailwind CLI from *your site's*
  `node_modules`:

  ```sh
  npm install -D tailwindcss @tailwindcss/cli
  ```

- Go — only if you install the theme as a Hugo module (see below). Hugo
  shells out to the `go` binary to fetch and update the module.

## Installation

Pick **one** of the two paths below. Each one shows the complete
`[module]` block for that path — do not paste both, a `hugo.toml` may
only contain one `[module]` table.

### Path A — as a Hugo module (recommended)

Requires Go. In your site:

```sh
hugo mod init github.com/<you>/<your-site>
hugo mod get github.com/lorainemg/hugo-theme-indigo-night
```

Then add this **single** `[module]` block to your `hugo.toml` — the
import pulls in the theme, and the two mounts are what make the
dev-server pick up new Tailwind classes (see
[Required site configuration](#required-site-configuration)):

```toml
# hugo.toml — module install
[module]
  [[module.imports]]
    path = "github.com/lorainemg/hugo-theme-indigo-night"
  [[module.mounts]]
    source = 'assets'
    target = 'assets'
  [[module.mounts]]
    disableWatch = true
    source = 'hugo_stats.json'
    target = 'assets/notwatching/hugo_stats.json'
```

### Path B — as a plain clone (no Go needed)

```sh
git clone https://github.com/lorainemg/hugo-theme-indigo-night themes/hugo-theme-indigo-night
```

```toml
# hugo.toml — plain-clone install
theme = "hugo-theme-indigo-night"

[module]
  [[module.mounts]]
    source = 'assets'
    target = 'assets'
  [[module.mounts]]
    disableWatch = true
    source = 'hugo_stats.json'
    target = 'assets/notwatching/hugo_stats.json'
```

## Required site configuration

On top of the `[module]` block from your install path, your `hugo.toml`
needs the taxonomy and the build settings below:

```toml
[taxonomies]
  skill = "skills"

[build]
  [build.buildStats]
    enable = true
  [[build.cachebusters]]
    source = 'assets/notwatching/hugo_stats\.json'
    target = 'css'
```

### `[build.buildStats]` is mandatory

**If you omit `[build.buildStats] enable = true`, your site builds
successfully and comes out unstyled.** Hugo exits 0, prints no warning,
and emits a stylesheet that is missing every utility class the theme's
templates use — there is no error to tell you what went wrong.

Tailwind 4 scans `hugo_stats.json` (Hugo's record of the classes,
elements and ids the templates actually emitted) to decide which
utilities to generate. Without `buildStats`, that file is never written,
Tailwind sees no class names, and the CSS ends up nearly empty. Copy the
block above verbatim.

The `[[build.cachebusters]]` entry and the two `[[module.mounts]]`
entries exist so the dev server rebuilds the CSS when a template
introduces a new class. Production output is byte-identical without
them, but `hugo server` will serve stale CSS — keep them.

See `exampleSite/hugo.toml` for a complete, working configuration.

## Content layout

```text
content/experience/*.md    one file per role
content/projects/*.md      one file per project
data/skills.yaml           skill chips on the home page
data/stats.yaml            the numbers strip under the hero
data/education.yaml        degree, certifications, publications
data/achievements.yaml     awards / talks / competitions
static/files/              your CV PDF, if you have one
i18n/                      optional string overrides
```

Every section is optional: partials that find no content or no data
render nothing at all.

## Site parameters

All of these live under `[params]` in `hugo.toml` and are optional
unless noted.

| Param | Effect |
| --- | --- |
| `tagline` | Appended to the home page `<title>`, and used as the default `<meta name="description">` for pages without their own description. |
| `location` | Renders as the hero's "Based in" fact. |
| `cvPath` | Path to your CV **relative to `static/`** — e.g. `files/alex-doe-cv.pdf` for `static/files/alex-doe-cv.pdf`. The header's Download CV button appears only when this is set and non-empty. |
| `accentColor` | Any CSS color that `oklch(from …)` accepts (hex, `oklch()`, …). Overrides the theme's accent; the deep/hover accents and the violet used by the journey gradient are derived from it for both dark and light mode. |
| `logoText` | The header wordmark. Defaults to the lowercased first word of `title`. |
| `social.github` | GitHub URL — hero chip and footer link. |
| `social.linkedin` | LinkedIn URL — hero chip and footer link. |
| `social.email` | Email address — hero chip and footer link (`mailto:`). |

### `[params.hero]`

| Param | Effect |
| --- | --- |
| `name` | The `<h1>`. Text wrapped in `*asterisks*` is rendered with the gradient accent, e.g. `"Alex *Doe*"`. Falls back to `hero.headline`, then to the site `title`. |
| `role` | One-line role description under the headline (Markdown). |
| `now` | The "Now" fact. **Leave it unset** and the theme derives it from your current role — the `content/experience/` entry with `endDate: null` — rendering "*Job title* at *Company*", linked if that role has a `website`. Set it to a string to override with your own text (Markdown). If you have no current role and no `now`, the fact is omitted. |
| `focus` | "Focus" fact (Markdown). |
| `openTo` | "Open to" fact (Markdown). |
| `intro` | Longer intro paragraph under the facts (Markdown). |

Top level (not under `[params]`): `locale` sets `<html lang>` — e.g.
`locale = "en-us"`.

## Front matter

### Experience — `content/experience/*.md`

```yaml
---
title: Senior Fullstack Developer   # the role title
company: Acme Corp                  # groups roles; also the journey waypoint label
location: Springfield, USA          # optional, shown in the meta line
workMode: Remote                    # optional, shown in the meta line
employmentType: Full-time           # optional, shown in the meta line
website: https://example.org/       # optional; links the company name
startDate: 2024-05-01               # required, drives ordering and duration
endDate: null                       # null = current role ("present")
skills: [Python, TypeScript]        # links the role to /skills/<term>/ pages
softSkills: [Ownership]             # rendered as non-linking tags
---

- The body is free-form Markdown; a bullet list reads best.
```

The body renders inside the timeline entry. Several roles sharing one
`company` are collapsed into a single LinkedIn-style timeline entry with
the roles nested under it, and the group's duration spans from the
earliest start to the latest end. Ordering is current roles first (by
`startDate` descending), then past roles by `endDate` descending.

`content/experience/_index.md` should cascade `build: {render: link}` and
`sitemap: {disable: true}` so roles don't generate standalone pages —
copy it from `exampleSite/`.

Note that experience entries do **not** support a `links` list; that is a
project-only field.

### Projects — `content/projects/*.md`

```yaml
---
title: Orbit Tracker
description: One-line summary, shown on the card and the detail page.
category: web            # drives the filter chips on /projects/
skills: [Python, FastAPI]# links the project to /skills/<term>/ pages
github: https://github.com/example/orbit-tracker   # optional
links:                   # optional; rendered in the detail page's LINKS card
  - name: Live demo
    url: https://example.org/demo
featured: true           # true = also shown on the home page
weight: 1                # ordering (lower first), everywhere projects are listed
---
```

**With body text** the project gets its own detail page. **Without body
text**, add `build: {render: link}` and `sitemap: {disable: true}` to the
front matter so no empty page is generated; the card then links straight
to `github`.

When `links` is absent but `github` is set, the LINKS card falls back to
a single source link.

## Data files

### `data/skills.yaml`

Display groups for the home page's skills section.

```yaml
- group: Languages
  items: [Python, TypeScript]
- group: Backend & Databases
  items: [FastAPI, PostgreSQL]
```

Items are matched case-insensitively against the `skills` taxonomy built
from your content. A match becomes a link to that skill's page; an item
used nowhere renders dimmed and unlinked.

### `data/stats.yaml`

The strip of numbers under the hero.

```yaml
- value: "5+"            # a literal value
  label: years of experience
- count: projects        # auto: number of pages in content/projects/
  label: projects built
- count: skills          # auto: total items across data/skills.yaml, as "N+"
  label: technologies worked with
```

Each entry needs a `label` plus either a literal `value` or a `count`.
The only recognised `count` values are `projects` and `skills`.

### `data/education.yaml`

Every top-level key is optional; the section only renders if at least one
of them (or `achievements.yaml`) has content.

```yaml
degree:
  title: BSc. Computer Science
  institution: Springfield University
  years: 2016-2020
  gpa: 3.9 / 4          # optional
  note: Thesis on …     # optional
certifications:
  - name: Data Engineer Associate
    issuer: DataCamp
    year: 2024
    url: https://example.org/cert   # optional; omit or "" for an unlinked entry
publications:
  - name: A Paper Title, Some Journal (2021)
    url: https://example.org/paper  # optional
```

### `data/achievements.yaml`

A flat list, rendered beside education.

```yaml
- title: Hackathon Winner
  event: Springfield DevFest 2023
  url: https://example.org/writeup   # optional; links the title
```

## Overriding the interface strings

Every visible string the theme adds itself comes from `i18n/en.toml` in
the theme. To change any of them, create `i18n/en.toml` in **your**
project and redefine only the keys you want — your file wins over the
theme's, key by key:

```toml
# i18n/en.toml
[section_skills]
other = "Things I use"

[download_cv]
other = "Résumé (PDF)"
```

To translate the theme, copy the theme's `i18n/en.toml` to
`i18n/<lang>.toml` in your project and translate the values. The keys
cover navigation (`nav_*`), section headings (`section_*`), hero facts
(`hero_*`), the TOC (`toc_*`), date units (`yr`, `mo`, `present`, `now`),
and the project detail page (`facts`, `stack`, `links`, …).

## Running the example site

```sh
cd exampleSite
npm install
hugo server --themesDir ../..
```

(The clone directory must be named `hugo-theme-indigo-night` for
`--themesDir ../..` to resolve.)

## License

[MIT](LICENSE)
