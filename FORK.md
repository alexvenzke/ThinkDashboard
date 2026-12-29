# Fork notes

Personal fork of [MatiasDesuu/ThinkDashboard](https://github.com/MatiasDesuu/ThinkDashboard) (`upstream` remote).
Image: `ghcr.io/alexvenzke/thinkdashboard`, built by `.github/workflows/docker-publish.yml` on every push to `main`.

Differences from upstream:

- Layout: CSS variables for spacing (`static/css/dashboard.css`), columns sized by longest bookmark name,
  effective columns limited to the number of categories, wider page container.
- Per-page `columns` setting (`Page.Columns` in `models.go`, config tab "pages").
- `[name]` category headings and active page tab in the accent colour; online links neutral,
  accent on hover/selection (`static/css/status.css`).
- Config: bookmarks are sorted by category on save; button to sort by category and name.
- CI: publishes to our namespace, `govulncheck` (report only), weekly upstream watcher, Dependabot; Go 1.26 base image.

Theme `graphit-warm` is data (`colors.json`), not code.

Operations (deploy hosts, theme values, upstream merge steps, rollback) are documented in the
`docker` repo: `docs/THINKDASHBOARD-FORK.md`.
