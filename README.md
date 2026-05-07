# FBYT Error Pages

Static HTML pages served via GitHub Pages and used as Cloudflare zone-level Custom Error Pages for `fbyt.io`.

## Pages

- `waf-block.html` — Shown when a WAF rule blocks a request. Currently used by the country-restriction rule (17 sanctioned/restricted regions).

## How it's wired up

1. This repo is published via GitHub Pages from the `main` branch.
2. Cloudflare's `custom_pages/waf_block` for the `fbyt.io` zone is pointed at the GitHub Pages URL.
3. When the WAF blocks a request, Cloudflare serves this page (cached at the edge).

## Updating

Edit the HTML, commit to `main`, and Cloudflare will pick up the change on its next refresh (or hit "Republish" in the dashboard).
