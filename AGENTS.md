# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository.

## What this is

Shang-Wei LIN's personal academic website, live at https://shangweilin.github.io/. It is a Jekyll site built on a vendored copy of the [minimalist](https://github.com/BDHU/minimalist) theme: the theme's layouts, includes and Sass live in this repo (there is no `theme:` in `_config.yml`) and are edited in place.

## Commands

```bash
bundle exec jekyll serve    # preview at http://localhost:4000, rebuilds on save
bundle exec jekyll build    # one-off build into _site/ (gitignored)
ruby -ryaml -e 'ARGV.each { |f| YAML.load_file(f) }' _data/*.yml    # quick syntax check of the data files
```

- `jekyll serve` does not reload `_config.yml`; restart it after editing that file.
- `deploy.sh` does not deploy anything. It runs `jekyll serve` inside the `jekyll/jekyll` Docker image, as an alternative to a local Ruby.
- There are no tests and no linter. `script/` and `jekyll-theme-minimalist.gemspec` are leftovers from the upstream theme: `script/cibuild` needs a `.rubocop.yml` that does not exist, and `script/release` publishes the theme gem. Do not run them for site work. Keep the gemspec, because the `Gemfile` loads Jekyll through it.
- `Gemfile.lock` is tracked even though `.gitignore` lists it, so `bundle update` shows up as a diff.

## Deployment

Pushing to `main` is the deploy. GitHub Pages builds the branch root with its own Jekyll (classic "deploy from a branch" mode, no Actions workflow), which differs from the local setup:

- Production runs Jekyll 3.10 with GitHub's allow-listed plugins; local runs Jekyll 4.3 from `Gemfile.lock`. `jekyll-sitemap`, `jekyll-seo-tag` and `jemoji` exist on both. `jekyll_bootstrap5_tabs` only loads locally, so never use its `{% tabs %}` tags. Tabs are hand-written Bootstrap markup instead.
- A YAML syntax error in `_data/` fails the production build, so build locally before pushing.
- Every file in the repo root is published as-is unless `exclude:` in `_config.yml` lists it (`/README.md`, `/deploy.sh`, `/script/...` are all reachable on the live site). A new file that should stay off the site, as this one does, needs an entry there. Jekyll 3 replaces the default exclude list instead of merging with it, which is why `Gemfile`, `Gemfile.lock`, `node_modules` and the `vendor/` paths are repeated in that list. Keep them.

## How the pages are put together

- **One layout.** `_layouts/default.html` renders a fixed left sidebar (photo, name, title, email, and the links under `sidebar:` in `_config.yml`) and a right-hand `<section>` that starts with the nav bar and then the page content. The affiliation line is hardcoded in the layout. The Google Analytics ID is hardcoded in `_includes/head-custom-google-analytics.html`; the `google_analytics` key in `_config.yml` only switches the snippet on.
- **Nav bar.** `_includes/navigation.html` reads `_data/navigation.yml`. A page shows up in the nav only when it is listed there. `another-page.md` is an unlinked theme sample.
- **Home page tabs are fed from `_posts/`.** `index.html` has four tabs (Biography, Work Experience, Education, Awards). Each tab prints the content of one post, found by exact title, e.g. `where: "title", "Shang-Wei LIN's Bio"`. The posts, all dated 1980-02-07, are content fragments and not a blog. Edit the text in the post file. If a post's `title:` changes, change the matching string in `index.html` too, or the tab renders empty with no error.
- **Publication page is data-driven.** `publication.html` has two tabs that include `_includes/journals.html` and `_includes/conf-papers.html`, which loop over `_data/journal-papers.yml` and `_data/conference-papers.yml`. The two includes are near-identical copies, so a rendering change has to be made in both. Each list sits in a `<div class="scroll-pane">` in `publication.html`, a fixed-height scroll area defined at the end of `assets/css/style.scss`; it is switched off for print and for screens up to 720px wide.
- **Research page keeps its text in Markdown inside tabs.** `research.html` has two tabs (Research Interest, Research Topics). Each tab's text is written as Markdown in a `{% capture %}` block at the top of the file and printed with `markdownify`, because Markdown is not processed inside the HTML tab wrapper. Edit the text in those blocks and keep it unindented.
- **Bootstrap is mixed-version and scoped.** Pages with tabs wrap their content in `<div class="bootstrap-iso">` and link `assets/css/bootstrap-iso.css`, which is Bootstrap 4.6 CSS prefixed with `.bootstrap-iso` so it does not restyle the theme. The JavaScript is Bootstrap 5.1 from a CDN, loaded in the layout, so tab markup must use the `data-bs-toggle` / `data-bs-target` attributes. The `</head> <link ...> <head>` lines at the top of `index.html`, `research.html` and `publication.html` are how those pages pull in the stylesheet; copy them along with the wrapper when adding another tabbed page.
- **Styles.** `assets/css/style.scss` imports `_sass/jekyll-theme-minimalist.scss` and adds site-specific rules. Colours are CSS custom properties from `_sass/colors.scss`. `color-scheme` in `_config.yml` (`light`, `dark`, `auto`, `auto-default-dark`) picks which `assets/css/colors-*.scss` the layout loads.

## Adding a publication

This is the most common change in the repo. Add one entry to `_data/journal-papers.yml` or `_data/conference-papers.yml`:

```yaml
- authors:
  - name: Given Names
    last-name: Surname
  - name: Shang-Wei
    last-name: Lin
  highlight-author:
    name: Shang-Wei
    last-name: Lin
  title: "Quote the title: required when it contains a colon"
  venue: Full Venue Name (ACRONYM)
  publish-detail:
  year: 2026
  remark: (accepted for publication)
```

- The first entry in each file is a blank template. It is skipped at render time because its first author has no name. Copy it, fill in the copy, and leave the template at the top.
- File order is display order, and nothing is sorted. Entries run newest first, so a new paper goes directly below the template. The list is an `<ol reversed>`, so the numbers count down without any manual numbering.
- Write `last-name` in normal case; the include upper-cases it and prints `name LAST-NAME`.
- The author whose `name` equals `highlight-author.name` is underlined. Only `name` is compared.
- An unquoted title containing `: ` is a YAML error and has broken the build before.
- `publish-detail` holds page ranges such as `pp. 90-99` and is left empty when unknown. `remark` is free text printed after the year; existing values are `(accepted for publication)` and award notes such as `(Best Paper Award)`.
- Commit messages for these follow `Add the <VENUE> <journal|conference> paper accepted on <year>.`
