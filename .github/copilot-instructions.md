# Copilot Instructions for Praxis Saewska Website

## Project Overview

**Praxis Saewska** is a **multilingual static website** for a medical practice built with **Pelican** (static site generator) and **i18n_subsites** plugin. The site generates 4 language versions (German, English, Russian, Ukrainian) from a single codebase.

## Architecture

### Build Pipeline
1. **`site_data.py`** → Central data source for working hours, contact info, practice info (auto-translated per language)
2. **Translation files** → `.po` files compiled to `.mo` files (via `scripts/compile_translations.py`)
3. **Pelican + i18n_subsites** → Generates `/de/`, `/en/`, `/ru/`, `/uk/` subdirectories
4. **`content/_worker.js`** (Cloudflare) / **`.htaccess`** → Browser-based language detection redirects `/` to appropriate language version

### Key Design Decisions
- **DEFAULT_LANG = 'C'** is a technical placeholder (not in `I18N_SUBSITES`). All real languages, including English, are generated as subsites
- **German (de)** is the primary language, also gets `/de/` subsite (not root)
- **Root directory disabled** → No content generated in output root; all content in language subdirectories
- **Pelican plugins** → `i18n_subsites` (package `pelican-i18n-subsites`) and `absolute_url_filter` (in `themes/med_praxis/`)

## Essential Commands

```bash
# Build entire multilingual site (compile translations + generate all languages)
./scripts/build.sh

# Compile .po translation files to .mo binary files
python3 scripts/compile_translations.py

# Generate site (development configuration)
uv run pelican content -s pelicanconf.py

# Generate site (production configuration)
uv run pelican content -s publishconf.py

# Preview locally
python -m http.server 8000 -d output
# Visit: http://localhost:8000/de/, http://localhost:8000/en/, etc.

# Dependency management (uv only, never pip)
uv sync                 # Install/reinstall all dependencies
uv add <package>        # Add new package
```

## File Structure & Conventions

### Content Files
- **Pages**: `content/pages/{filename}.{lang}.md` (e.g., `about.de.md`, `about.en.md`)
- **Articles**: `content/articles/{filename}.{lang}.md` — service pages (`Category: Articles`) and news (`Category: News`)
- **Archive**: `content/archive/` — unpublished content, excluded from the build
- **Languages**: `de`, `en`, `ru`, `uk`
- **Required metadata**: `Title:`, `Lang:`, `Slug:` (slugs must match across languages to link translations)

### Configuration Files
- **`site_data.py`** → EDIT HERE for working hours, contact, practice info
- **`pelicanconf.py`** → Pelican config, i18n_subsites settings, URL patterns, theme setup
- **`themes/med_praxis/`** → Theme templates and static assets
- **`themes/med_praxis/translations/{lang}/LC_MESSAGES/messages.po`** → UI string translations

### Output Structure
```
output/
├── de/               # German site
├── en/               # English site
├── ru/               # Russian site
├── uk/               # Ukrainian site
└── theme/            # Static assets (CSS, JS, images)
```

## Updating Content

### Edit Site-Wide Data
Edit `site_data.py` for:
- **OPENING_HOURS** → Auto-translated to all 4 languages
- **CONTACT_INFO** → Applied across all language versions
- **PRACTICE_INFO** → Name, doctor, specialty
- **CLOSED_TEXT** → Translations for "closed" status

After editing, rebuild: `./scripts/build.sh`

### Edit Pages
1. Open `content/pages/{pagename}.{lang}.md`
2. Edit Markdown content
3. Rebuild: `./scripts/build.sh`

### Add/Update Translations
1. Edit `.po` file: `themes/med_praxis/translations/{lang}/LC_MESSAGES/messages.po`
2. Add/update `msgid` and `msgstr` pairs
3. Compile: `python3 scripts/compile_translations.py`
4. Rebuild: `./scripts/build.sh`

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

## Multilingual System Details

### Translation Flow
- **Template strings** → Wrapped in `_('string')` in Jinja2 templates
- **gettext system** → Pelican i18n extension translates at build time
- **Per-language config** → Each language in `I18N_SUBSITES` dict gets own URL patterns, opening hours translations
- **Content linking** → Pages/articles with same slug but different lang are linked as translations

### URL Patterns
Each language subsite inherits these patterns:
- `/{lang}/` → Homepage (index.html)
- `/{lang}/about/` → Static page
- `/{lang}/blog/{slug}/` → Article
- `/{lang}/blog/category/{category}/` → Category archive

### Language Detection
`.htaccess` checks `Accept-Language` header:
- `Accept-Language: de` → `/de/`
- `Accept-Language: en` → `/en/`
- `Accept-Language: ru` → `/ru/`
- `Accept-Language: uk` → `/uk/`
- Default (no match) → `/de/` (German)

## Deployment

**Automatic via Cloudflare Pages:**
1. Push to `main` branch
2. Cloudflare runs `cloudflare-build.sh` (pip install from `requirements.txt`, compile translations, pelican build, sitemap)
3. `output/` is deployed to https://praxis-saewska.de

GitHub Actions workflows (`cloudflare-pages.yml`, `deploy.yml`) are manual-only (`workflow_dispatch`).

## Critical Implementation Patterns

### When Adding New Content
- **Always create files for all 4 languages** (de, en, ru, uk) with matching `Slug:`
- **Use consistent metadata** across language variants
- **Rebuild** with `./scripts/build.sh` to compile translations and generate output

### When Modifying Configuration
- **DO NOT** manually edit `output/` directory (deleted and regenerated)
- **Edit source files only** (content/, site_data.py, pelicanconf.py)
- **Always use `uv`** for dependencies, never `pip` or `poetry`

### Translation Strings in Templates
- String marked for translation: `{{ _('About') }}`
- Add translation to `.po` files for each language
- Compile translations: `python3 scripts/compile_translations.py`

## Testing Checklist

- [ ] `./scripts/build.sh` completes without errors
- [ ] All 4 language versions exist in `output/{de,en,ru,uk}/`
- [ ] Language switching navigation works
- [ ] Site data (hours, contact) displays correctly in all languages
- [ ] Links between languages work (translation detection)
