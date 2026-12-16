# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Praxis Saewska** is a multilingual static website for a medical practice, built with **Pelican** (Python static site generator). The site generates 4 language versions (German, English, Russian, Ukrainian) from a single codebase using the **i18n_subsites** plugin with gettext translations.

## Essential Commands

### Building the Site

```bash
# Build entire multilingual site (recommended - compiles translations + generates all languages + sitemap)
./scripts/build.sh

# Manual build process (if needed):
# 1. Compile .po translation files to .mo binary files
python3 scripts/compile_translations.py

# 2. Generate site (development)
uv run pelican content -s pelicanconf.py

# 3. Generate site (production)
uv run pelican content -s publishconf.py
```

### Local Development

```bash
# Preview locally after building
python -m http.server 8000 -d output

# Visit in browser:
# - German (main): http://localhost:8000/de/
# - English: http://localhost:8000/en/
# - Russian: http://localhost:8000/ru/
# - Ukrainian: http://localhost:8000/uk/
```

### Dependency Management

**CRITICAL: Use `uv` exclusively for dependency management. Never use `pip` or `poetry`.**

```bash
uv sync                  # Install/reinstall all dependencies from lockfile
uv add <package>         # Add new package
uv remove <package>      # Remove package
```

## Architecture

### Multilingual Build System

The site uses a sophisticated multilingual architecture:

1. **No root site generation**: `DEFAULT_LANG = "C"` is a technical placeholder. All content is generated in language subdirectories (`/de/`, `/en/`, `/ru/`, `/uk/`)
2. **Language detection**: Browser `Accept-Language` header redirects visitors to appropriate language version (handled by `.htaccess` or Cloudflare Workers)
3. **Shared translations**: UI strings are translated via gettext `.po` files, while site data (hours, contact info) is auto-translated per language from `site_data.py`
4. **i18n_subsites plugin**: `pelican-i18n-subsites` package (`PLUGINS = ["i18n_subsites", "absolute_url_filter"]`), generates separate subsites for each language

### Translation System

**Two-layer translation approach:**

1. **Template UI strings**: Jinja2 templates use `{{ _('string') }}` syntax
   - Translations in `themes/med_praxis/translations/{lang}/LC_MESSAGES/messages.po`
   - Compiled to `.mo` binary files by `scripts/compile_translations.py`
   - Loaded by Pelican i18n extension at build time

2. **Site data (hours, contact)**: Python dictionaries in `site_data.py`
   - `get_opening_hours_for_lang(lang)` function translates "Geschlossen" to appropriate language
   - Injected into each language's config via `I18N_SUBSITES` dict in `pelicanconf.py`

### Content Organization

```
content/
├── articles/              # Service pages (Category: Articles) and news (Category: News)
├── archive/               # Unpublished content — excluded from the build
├── pages/
│   ├── index.{lang}.md    # Homepage (service cards) for each language
│   ├── about.{lang}.md    # About page
│   ├── faq.{lang}.md      # FAQ page
│   ├── contact.{lang}.md  # Contact page
│   ├── impressum.{lang}.md # Legal notice (Impressum)
│   └── privacy.{lang}.md  # Privacy policy
├── images/
├── llms.txt               # Summary for AI models (keep service list current)
├── _redirects             # Cloudflare Pages redirects
└── _worker.js             # Cloudflare Worker: Accept-Language redirect of /

Languages: de (German), en (English), ru (Russian), uk (Ukrainian)
```

**Content linking**: Pages with the same `Slug:` but different `Lang:` are automatically linked as translations by the i18n_subsites plugin.

### Configuration Files

- **`site_data.py`**: Single source of truth for working hours, contact info, practice info
  - Edit this file to update data across all languages
  - `OPENING_HOURS` dict uses German "Geschlossen" as canonical closed text, translated per language
  - `CLOSED_TEXT` dict provides translations for closed status

- **`pelicanconf.py`**: Development configuration
  - Disables root site generation (`INDEX_SAVE_AS = ""`, etc.)
  - Configures `I18N_SUBSITES` with per-language settings (URLs, locales, translated site data)
  - Sets up i18n_subsites plugin and Jinja2 i18n extension
  - Imports and uses `get_opening_hours_for_lang()` to inject translated data

- **`publishconf.py`**: Production configuration
  - Inherits from `pelicanconf.py`
  - Sets production `SITEURL` (https://praxis-saewska.de)
  - Updates `I18N_SUBSITES` with absolute URLs for each language

### URL Structure

Each language subsite has its own URL namespace:

```
/{lang}/                           # Homepage
/{lang}/{slug}/                    # Static pages (about, faq, contact)
/{lang}/blog/{slug}/               # Blog articles
/{lang}/blog/category/{slug}/      # Category archives
/{lang}/blog/                      # Article archives
```

Root directory (`/`) serves language detection (`.htaccess` or `_worker.js` for Cloudflare).

## Editing Content

### Update Site-Wide Data (Hours, Contact, Practice Info)

**Edit `site_data.py` only** - changes apply to all languages automatically:

```python
OPENING_HOURS = {
    'monday': '09:00 - 15:00',
    'tuesday': '12:15 – 19:00',
    # Use 'Geschlossen' for closed days (auto-translated)
    'friday': 'Geschlossen',
}

CONTACT_INFO = {
    'address_street': 'Uhlandstr. 87',
    'address_city': '10717 Berlin',
    'phone': '+49 30 12345678',
    'email': 'info@praxis-saewska.de',
}
```

After editing, rebuild: `./scripts/build.sh`

### Update Page Content

1. Open `content/pages/{page}.{lang}.md` (e.g., `about.de.md`)
2. Edit Markdown content
3. Ensure metadata is consistent:
   ```markdown
   Title: Page Title
   Lang: de
   Slug: about
   Template: about
   ```
4. **Critical**: Keep `Slug:` identical across all language versions to link translations
5. Rebuild: `./scripts/build.sh`

### Update UI Translations

1. Edit `.po` file: `themes/med_praxis/translations/{lang}/LC_MESSAGES/messages.po`
2. Add/update `msgid` and `msgstr` pairs:
   ```
   msgid "About"
   msgstr "Über uns"
   ```
3. Compile translations: `python3 scripts/compile_translations.py`
4. Rebuild: `./scripts/build.sh`

### Add New Page

1. Create files for all 4 languages: `{pagename}.de.md`, `{pagename}.en.md`, `{pagename}.ru.md`, `{pagename}.uk.md`
2. Use same `Slug:` across all versions
3. Set appropriate `Template:` (see `themes/med_praxis/templates/` for available templates)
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

## Theme Structure

```
themes/med_praxis/
├── templates/              # Jinja2 templates
│   ├── base.html          # Base template with language switcher
│   ├── index.html         # Homepage template
│   ├── about.html         # About page template
│   ├── faq.html           # FAQ template
│   ├── contact.html       # Contact template
│   └── ...
├── static/
│   ├── css/
│   │   └── styles.css     # Main stylesheet
│   └── ...
└── translations/           # UI string translations
    ├── de/LC_MESSAGES/messages.po
    ├── en/LC_MESSAGES/messages.po
    ├── ru/LC_MESSAGES/messages.po
    └── uk/LC_MESSAGES/messages.po
```

Templates use `{{ _('string') }}` for translatable UI strings and access site data via `{{ OPENING_HOURS }}`, `{{ CONTACT_INFO }}`, etc.

## Deployment

### Cloudflare Pages (Production)

**Automatic deployment via Cloudflare's build pipeline**:

The site uses Cloudflare Pages with a custom build process configured in `wrangler.toml` and `cloudflare-build.sh`.

#### Cloudflare Build Settings

Configure these settings in your Cloudflare Pages dashboard (or they're read from `wrangler.toml`):

- **Build command**: `./cloudflare-build.sh`
- **Build output directory**: `output`
- **Root directory**: (leave empty / project root)
- **Environment variables**:
  - `PYTHON_VERSION`: `3.12`
  - `UV_VERSION`: `latest`

#### Build Process

The `cloudflare-build.sh` script performs these steps:

1. Installs Python dependencies via `pip install -r requirements.txt` (`requirements.txt` is exported from `uv.lock` — regenerate it with `uv export --no-hashes --format requirements-txt -o requirements.txt` after changing dependencies)
2. Compiles translations (`scripts/compile_translations.py`)
3. Generates site with `pelicanconf.py`
4. Cleans up unnecessary root files
5. Generates sitemap

#### Deployment Flow

1. Push to `main` branch (or configured production branch)
2. Cloudflare detects changes and triggers build
3. Runs `cloudflare-build.sh` in Ubuntu container
4. Deploys `output/` directory to Cloudflare's edge network
5. Site live at https://praxis-saewska.de

**Note**: Unlike the GitHub Actions workflow, Cloudflare's build pipeline runs the complete build including translation compilation, so `.mo` files don't need to be committed.

### GitHub Actions (Alternative/Legacy)

Both workflows (`cloudflare-pages.yml`, `deploy.yml`) are manual-only (`workflow_dispatch`); pushes to `main` deploy through Cloudflare's own pipeline.

**Manual deployment via GitHub Actions** (`.github/workflows/cloudflare-pages.yml`):

1. Trigger workflow manually from Actions tab
2. Workflow runs full build process with `uv`
3. Compiles translations
4. Uploads `output/` to Cloudflare Pages via API

This workflow can be used for manual deployments or as a backup deployment method.

## Critical Implementation Patterns

### Adding Translated Content

- **Always create content for all 4 languages** with matching `Slug:` metadata
- Edit `site_data.py` for data that should be consistent across languages
- Edit `.po` files for UI strings that need translation
- Run `scripts/compile_translations.py` after editing `.po` files

### Modifying Configuration

- **Never edit `output/` directory** - it's deleted and regenerated on each build
- **Always use `uv`** for dependency management
- Test changes locally with development config before deploying with production config

### Translation Workflow

1. Identify string type:
   - **Site data** (hours, contact) → Edit `site_data.py`
   - **UI strings** (navigation, buttons) → Edit `.po` files
   - **Content** (page text) → Edit `.md` files for each language

2. Make changes in appropriate location
3. Compile translations if `.po` files were modified
4. Rebuild site with `./scripts/build.sh`
5. Test all 4 language versions locally

### pelicanconf.py Language Configuration

The `I18N_SUBSITES` dictionary is the heart of the multilingual system. Each language must specify:
- `SITENAME`, `SITEURL`, `LOCALE` (environment settings)
- `LANG_PREFIX` (for navigation links)
- `*_SAVE_AS` and `*_URL` patterns (enable page/article generation)
- `OPENING_HOURS`, `CONTACT_INFO`, `PRACTICE_INFO`, `CLOSED_TEXT` (translated site data)

When adding a new language, copy an existing entry and update all values accordingly.
