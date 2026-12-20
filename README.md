# CellForge landing page

Static SEO landing site for CellForge, published with GitHub Pages at
https://luffy1042.github.io/

The working PDF-to-Excel tool runs at https://cellforge-lyart.vercel.app/ —
GitHub Pages is static hosting only, so it hosts the landing content while the
Python extraction engine stays on Vercel.

## Pages

- `/` — main landing page
- `/features/` — feature detail
- `/how-it-works/` — process explainer
- `/use-cases/` — use cases
- `/faq/` — FAQ with FAQPage structured data
- `/privacy/` — privacy notes
- `404.html` — custom not-found page

## SEO assets

- `robots.txt` and `sitemap.xml`
- Canonical URLs, Open Graph and Twitter card tags on every page
- JSON-LD structured data (WebSite, SoftwareApplication, FAQPage, BreadcrumbList)
- `.nojekyll` so all files are served unchanged

## Updating

Edit the HTML files directly, commit, and push to `main`. GitHub Pages usually
publishes within a minute.
