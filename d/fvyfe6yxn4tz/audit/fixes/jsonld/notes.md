# JSON-LD notes

The site has one public page, so each page type has one file:

- `organization.json`: put it in the `<head>` of the home page as `<script type="application/ld+json">`. Already live in a shorter form (name, url, address, one `sameAs` link, five services); this version adds `@id`, `description`, `knowsAbout` and `provider` links back to the organization.
- `faqpage.json`: put it on `/faq/` once that page is published from `faq.md`. The answers match the visible text word for word.

Optional values the site does not show are left out, not guessed: founder or `Person` node, more `sameAs` profile links (Marketing Arena marketer page, LinkedIn, YouTube), prices on each `Offer`, `areaServed`. Add them when you publish them on the page.

If you add pages with many items (for example one page per service), fill each value from the page: `name` from the H1, `description` from the first paragraph, `url` from the canonical URL, `provider` as the `@id` reference above.
