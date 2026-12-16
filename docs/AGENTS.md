# Repository Guidelines

## Project Structure & Module Organization
- The site is generated with the `pelican` framework: documentation: https://docs.getpelican.com/en/latest/ git: https://github.com/getpelican/pelican
- site themes (created using [Jinja2](https://palletsprojects.com/p/jinja/) templates)
- `content/pages/{slug}.{lang}.md` holds page content (`index` = homepage with service cards); keep slugs aligned across languages (de/en/ru/uk) and include `Title`, `Lang`, `Slug`, `Template` metadata.
- `content/articles/{slug}.{lang}.md` holds service pages (`Category: Articles`) and news (`Category: News`); `content/archive/` holds unpublished content and is excluded from the build.
- `content/images/` for assets; `output/` is generated and should not be committed.
- `themes/med_praxis/templates/` contains Jinja2 templates; shared styles/scripts live in `themes/med_praxis/static/`, translations in `themes/med_praxis/translations/{lang}/`.
- `site_data.py` is the single source for opening hours, contact details, and practice info; configs import it directly.
- `pelicanconf.py` drives local builds, `publishconf.py` production; `scripts/build.sh` runs the typical multilingual build flow; `cloudflare-build.sh` is the Cloudflare Pages build.

## Content Workflows (articles, services, news)

All content exists in 4 languages: `{slug}.de.md`, `{slug}.en.md`, `{slug}.ru.md`, `{slug}.uk.md` with an identical `Slug:`. German is the primary language. Source texts are often provided in Russian — translate them faithfully into the other languages and do not invent medical claims.

### Article metadata

```markdown
Title: …
Date: 2026-12-16 10:00
Modified: 2026-12-16 10:00
Category: Articles        # or News
Status: published
Tags: …                   # localized tags
Slug: kebab-case-slug
Lang: ru
Summary: One-sentence summary (shown on cards and in the "Latest News" block)
```

Articles live in `content/articles/` and are served at `/{lang}/blog/{slug}/`. The homepage "Latest News" block shows the 3 newest articles by `Date:` (any category) — give a new announcement a later time than other posts of the same day if it should appear first.

### Categories

- **`Articles`** — service pages (one per service), e.g. `urogynecology`, `outpatient-surgery`, `specialized-consultations`, `menopause-consultation`.
- **`News`** — announcements: new services (`{service-slug}-launch`), closures (`{season}-closure-{year}`, e.g. `christmas-closure-2026`), online booking, etc.

### Adding a new service

1. Service page in `content/articles/{slug}.{lang}.md` (`Category: Articles`).
2. Optional launch announcement `{slug}-launch.{lang}.md` (`Category: News`) linking to `/{lang}/blog/{slug}/`.
3. Homepage card: append a block to `content/pages/index.{lang}.md` (the `## …` heading becomes the section title via JS):
   ```markdown
   ### [Service title](/{lang}/blog/{slug}/)

   Short description (1–2 sentences).
   [Mehr erfahren](/{lang}/blog/{slug}/)   # en: Read more · ru: Подробнее · uk: Детальніше
   ```
4. Add the service with a link to the `## Leistungen` list in `content/llms.txt`.

### Hiding / unpublishing content

Do **not** use `Status: hidden` or delete files. Move the files (all 4 languages) with `git mv` to `content/archive/` — that folder is excluded via `ARTICLE_EXCLUDES`/`PAGE_EXCLUDES` in `pelicanconf.py`, so nothing is generated and the page drops out of the sitemap. To restore, move them back. When hiding a **service**, also:
- remove its card from `content/pages/index.{lang}.md`;
- remove mentions from `content/pages/about.{lang}.md` and `content/llms.txt` (`## Leistungen` list and intro texts);
- add 301 redirects for the old URLs to the language homepage in `content/_redirects` (Cloudflare Pages format: `/de/blog/{slug}/ /de/ 301`).

Outdated closure/holiday announcements should be moved to `content/archive/` once the period is over.

### Conventions

- Online booking link: `https://app.arzt-direkt.de/praxis-saewska/booking` (arzt-direkt).
- Signatures: service pages — `д-р Заевская и команда практики` / `Dr. Saewska und das Praxisteam` / `Dr. Saewska and the practice team` / `д-р Заєвська та команда практики`; news — `Ваша команда Praxis Saewska` / `Ihr Team der Praxis Saewska` / `Your Praxis Saewska team` / `Ваша команда Praxis Saewska`.
- Insurance wording: `Privatversicherte`; statutory patients `GKV` as `Selbstzahler / IGeL`.
- Dates in text use `DD.MM.YYYY`.
- Opening hours and contact data come only from `site_data.py`; for a temporary closure write a News article instead of changing `site_data.py`.
- Verify with a build: all 4 `output/{lang}/blog/{slug}/` directories exist and hidden slugs are absent.

## Build, Test, and Development Commands
- `uv sync` installs dependencies (Python 3.12+).
- `./scripts/build.sh` compiles translations and generates the multilingual dev site into `output/`.
- `python3 scripts/compile_translations.py` compiles `.po` files to `.mo` whenever translation strings change.
- `uv run pelican content -s pelicanconf.py` builds for development; add `-lr` for autoreload + local server.
- `uv run pelican content -s publishconf.py` builds with production URLs; run before releasing.
- `python -m http.server 8000 -d output` previews the generated site locally.

## Coding Style & Naming Conventions
- The site deploys to [Cloudflare Pages](https://pages.cloudflare.com/) on push to `main` (`cloudflare-build.sh`); GitHub workflows are manual-only.
- Python: 4-space indentation, prefer small pure helpers; keep data in `site_data.py` and avoid hardcoding hours/contact info elsewhere.
- Templates: use `_('text')` for strings needing translation; keep shared pieces in `macros.html`; avoid inline styles.
- Content: name files `about.de.md`, `faq.en.md`, etc.; keep slugs consistent across languages; use Markdown headings rather than HTML unless necessary.
- Assets: place theme assets under `themes/med_praxis/static/`; use lowercase-kebab filenames.

## Testing Guidelines
- Rebuild before submitting: `uv run pelican content -s publishconf.py` (or `./scripts/build.sh` for the dev path) and scan console output for warnings.
- Confirm `output/de`, `output/en`, `output/ru`, `output/uk` exist with expected pages; spot-check language switcher and nav.
- After translation changes, ensure `.po` files are compiled and rendered; optionally validate HTML via `html5validator --root output/` if available.

## Commit & Pull Request Guidelines
- Commits: concise, imperative titles that reflect scope (e.g., "Update about page titles", "Add blog translations"); group related content/template changes.
- PRs: include a summary of pages/templates touched, language coverage, and the build command run; attach before/after screenshots for visual updates when feasible; link issues/tickets when applicable.
- Exclude generated `output/` files and virtualenv artifacts; commit compiled `*.mo` only alongside their updated `.po` sources.

## Security & Configuration Tips
- No secrets belong in this repo; configs assume a public Cloudflare Pages deployment.
- When adding assets or redirects, ensure `STATIC_PATHS` and production settings in `publishconf.py` still cover them.
