# 10xLabs Docs

End-user guides published at <https://docs.10xlabs.in>, built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/).

## Edit

Pages are Markdown files in `docs/`; the menu is `nav` in `mkdocs.yml`. Every push to `main` rebuilds and publishes
the site (`.github/workflows/pages.yml`). The build is strict: a broken link fails it.

Preview locally:

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/mkdocs serve
```

## Keep it public-safe

This site is public. Keep out customer names, internal trainer notes, admin procedures (creating logins, resetting
passwords) and anything about our infrastructure.

## Hosting

- GitHub Pages, source: GitHub Actions (Settings → Pages).
- Custom domain `docs.10xlabs.in` (`docs/CNAME`), with a DNS `CNAME` record `docs` → `10xlabs-in.github.io`.
