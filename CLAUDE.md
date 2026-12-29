# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal blog and portfolio for Yago Azedias built with Jekyll and a custom design called **Quiet Violet**. The site started from the academicpages theme, and some of its unused files are still in the repo. Hosted on GitHub Pages at `blog.yagoazedias.com`. Uses the `github-pages` gem which pins Jekyll to ~3.10.x.

## Build & Development Commands

```bash
# Install dependencies
bundle install

# Run local development server
make run
# or directly: bundle exec jekyll serve

# Production build (used by CI)
JEKYLL_ENV=production bundle exec jekyll build
```

## Deployment

Automated via GitHub Actions (`.github/workflows/jekyll.yml`). Pushing to `main` triggers a build and deploy to GitHub Pages. No manual deployment needed.

## Content Structure

- `_posts/` — Blog posts in Markdown, named `YYYY-MM-DD-title.markdown`
- `_pages/` — Static pages (about, cv, 404, archive pages)
- `_publications/` — Publication entries
- `_talks/` — Talk entries
- `_teaching/` — Teaching entries
- `_portfolio/` — Portfolio entries
- `_data/navigation.yml` — Header navigation links
- `_data/resume.yml` — Content of the CV page
- `_layouts/` — `default` (shell), `home` (post list at `/`), `single` (posts and pages), `archive` (tags and other lists)
- `_sass/_quiet-violet.scss` — All site styles; design tokens are the CSS variables at the top
- `assets/` — CSS, JS, and static assets
- `images/` — Site images
- `CNAME` — Custom domain configuration

## Configuration

- `_config.yml` — Jekyll site config (theme, plugins, metadata, collections, author profile)
- Plugins: `jekyll-feed`, `jekyll-sitemap`, `jekyll-redirect-from`, `jemoji`
- Posts use YAML front matter with `title`, `date`, `topic` (the label shown on the home list), `tags`, `permalink`, and optionally `excerpt`
- Collections (publications, talks, teaching, portfolio) are defined in `_config.yml` with default layouts
