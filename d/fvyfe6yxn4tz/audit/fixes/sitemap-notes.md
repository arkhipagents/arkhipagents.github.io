# Sitemap notes

The site is one public page, so the sitemap lists one URL: `https://arkhipagents.github.io/` (answered 200 on 2026-12-04). The live sitemap already lists the same single URL; the file here is the same, ready to keep.

`/brand`, `/about`, `/pricing` and `/faq` answered 404 and are left out. The order pages live on marketingarena.io, a different host, and cannot go in this sitemap.

## Generating it dynamically
When you add pages (for example `/faq/` from `faq.md`):

1. Keep a list of public pages in the site's build (one entry per page file).
2. At build time, write one `<url>` per page with `<loc>` set to the page's canonical URL.
3. Set `<lastmod>` to the date the page's content last changed (the page's last commit date), not the build date.
4. Leave out any page under `/d/` (disallowed in robots.txt) and any sign-in or account page.
5. Keep the `Sitemap:` line in robots.txt pointing at the file.
