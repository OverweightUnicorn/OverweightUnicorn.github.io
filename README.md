# Unicorns Can Mod — project site

Jekyll site for my extensions, apps and mods, deployed to GitHub Pages at
https://overweightunicorn.github.io.

- `/` — intro to my work and a card per project
- `/<slug>/` — a project's page
- `/<slug>/privacy-policy/` — its privacy policy (link this in the Chrome Web Store / Play Console)

## Add a project

1. Add an entry to `_data/apps.yml` keyed by the slug (name, kind, status, tagline, store link, privacy details).
2. Copy `_templates/app/` to `<slug>/` and replace `YOUR-SLUG` / `YOUR APP`.
3. Write the overview in `<slug>/index.md`. The privacy policy is generated from the `privacy:` block in `apps.yml`; anything you write in `<slug>/privacy-policy.md` is added to it.

## Run locally

```bash
bundle install
bundle exec jekyll serve --livereload
```

## Deploy

Pushing to `main` runs `.github/workflows/pages.yml`. One-time setup: repo
Settings → Pages → Build and deployment → Source: **GitHub Actions**.
