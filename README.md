# dropnook.app

The small overview page at **https://dropnook.app/**: it presents dropnook's apps to host
yourself and sends you on to their own sites.

| | Site | Code | Licence |
|---|---|---|---|
| **Drop** — instant sharing for your home network | https://drop.dropnook.app/ | [dropnook/drop](https://github.com/dropnook/drop) | AGPL-3.0 |
| **Unraid Secretary Office** — a whole team for your Unraid server | https://uso.dropnook.app/ | [dropnook/UnraidSecretaryOffice](https://github.com/dropnook/UnraidSecretaryOffice) | GPL-3.0-or-later |
| **Zeropunch** — a punch clock that knows nothing about you | https://zeropunch.dropnook.app/ | [dropnook/zeropunch](https://github.com/dropnook/zeropunch) | AGPL-3.0 |

Below the three products, a quieter section «From the neighbourhood» / «Aus der Nachbarschaft» lists the projects
from [helminet.ch](https://helminet.ch/), helmi1987's collection of their own projects (which in turn
lists Drop and the office), with Benj's own line of introduction. Helminet is an independent
project; the descriptions are shortened from helminet.ch, the logo is a copy in `logos/`.

The cards come from helminet.ch itself: `tools/import-helminet.py` reads https://helminet.ch/llms-full.txt (helmi1987's
own projects) and writes them between `<!-- helminet:start -->` and `<!-- helminet:end -->` in both pages; the
workflow `.github/workflows/helminet.yml` runs it every morning and commits when helminet.ch changed. Links,
licence and language always come from there; our own German and English sentence per project lives in
`neighbours/helminet.json` (with the description it was written from, `upstream`). The newest first, by the last commit (helminet's
«Letzte Änderung» for the day, the commit time from GitHub within it — never `pushed_at`, which moves with any push). A
new project shows helminet's English description in both pages until it gets its sentences there; a project
helminet.ch drops leaves the page. Run it by hand with `python3 tools/import-helminet.py` (`--check` only tells whether anything would change). Each card shows the project's logo and preview picture from its page on helminet.ch, copied into
`neighbours/img/` (checked: PNG/JPEG/WebP by their first bytes, SVG without scripts or external references; size caps) —
a project without a preview gets the same space with its logo in the middle.

## What is here

Plain static files, no build step (the neighbourhood cards are refreshed by a small script, see above), nothing loaded from third parties, no cookies.

| File | What it is |
|---|---|
| `index.html`, `de/index.html` | The page in English and German (Swiss spelling: «ss», never «ß»). Edit both together. |
| `site.css` | One stylesheet in the family of the product sites. Each card wears its product's accent (`--dn`, `--uso`, `--zp`); the three cards stand in two columns, the long one (USO) on the right over both rows; the neighbourhood cards wear none. The pages load it as `site.css?v=N`: raise `N` in both pages when it changes. |
| `lang.js` | The start page is English; a browser that prefers German goes to `/de/` — unless EN or DE was clicked before, which is kept (`localStorage` `dropnook.lang`). As on the product sites. |
| `theme.js` | The ☀/☾ switch: light, dark, or automatic as the system; a second click on the chosen side goes back to automatic (`dropnook.theme`). Pictures with a `prefers-color-scheme` `<source>` follow the choice. |
| `logos/` | The products' title graphics and icons. `drop-title-*.svg` is the app's name «Drop» in the lettering of the brand's wordmark, made here. Copied unchanged: `dropnook-title-*.svg` (the brand's wordmark) from `dropnook.app/docs`, `dropnook-icon.svg` from `dropnook.app/static/icon.svg` (the same drop as `docs/icon.png`), `uso-title-*.svg` and `uso-icon.svg` from the office's site. `helminet-wide-*.svg` and `helminet-icon-*.svg` are copies of `https://helminet.ch/logo/wide-*.svg` and `icon-*.svg` (light: blue, dark: white), checked: plain paths, no scripts, no links. |
| `icon.svg`, `icon.png`, `apple-touch-icon.png`, `favicon.ico` | The dropnook avatar (from the GitHub profile), rounded for the tab; the PNGs and the ICO are renders of it. |
| `social-preview.png` | 1200×630 card with the three names, a screenshot of `tools/social-card.html` at that size in headless Chrome: serve the repo root (`python3 -m http.server 8765`), open `http://localhost:8765/tools/social-card.html` at 1200×630 and take the screenshot. Look at the result before committing it. |
| `robots.txt`, `sitemap.xml` | For search engines; the sitemap lists `/` and `/de/` with hreflang. |
| `llms.txt`, `llms-full.txt` | For AI search and for helminet.ch: the products in the layout of helminet's own `llms-full.txt` (German description, logos as extra keys). Written by `tools/build-llms.py` from the product cards and GitHub (language, topics, last push) — edit the cards, never these files; the daily workflow rewrites them. |

The pages carry canonical and hreflang links (en, de, x-default), Open Graph tags and schema.org JSON-LD: the
`Organization` dropnook, the `WebSite`, the `WebPage`, and one `SoftwareApplication` per product. The
applications use the same `@id` as on their own sites (`https://drop.dropnook.app/#software`,
`https://uso.dropnook.app/#software`, `https://zeropunch.dropnook.app/#software`), so search engines can join them.

## Checking it

Open `index.html` in a browser for a quick look. For the real paths (the language links and the redirect use
`https://dropnook.app/`), serve the folder at the root of a host — any static host will do. Check both
languages, both themes, and a phone width (375 px): no horizontal scroll, no console errors.

## When something changes

- A product's tagline, licence or URL changes → both `index.html` files (card text, links, JSON-LD) and, if the
  names change, `social-preview.png`.
- A product's logo changes → copy the new file into `logos/` under the same name.
- New page → add it to `sitemap.xml`.
- A Helminet project changes or goes → the neighbourhood section in both `index.html` files; a new Helminet logo
  → copy it into `logos/` under the same name.
