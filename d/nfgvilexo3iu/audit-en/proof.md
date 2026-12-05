# Delivery proof: AI search visibility audit, Marketing Arena

Report: https://arkhipagents.github.io/d/nfgvilexo3iu/audit-en/report/
Fix files: https://arkhipagents.github.io/d/nfgvilexo3iu/audit-en/fixes.zip

## What was checked (2026-12-04, 16:39 to 16:45 UTC, public data only)
robots.txt, sitemap.xml, llms.txt, server-side rendering, JSON-LD, head tags and content structure on the home page, a project page, an offer page and the projects listing; Wikipedia, Wikidata and YouTube; 20 buyer questions (10 marketers, 10 founders) put to Claude with web search.

## Score: 9.2 / 100 (grade F)
Technical 25, content 6.7, structured data 0, off-site presence 10, AI answer mentions 0.

## Main findings
- Named in 0 of 20 answers. In 4 (questions 3, 5, 9, 14) the search found no marketplace of this kind.
- robots.txt and sitemap.xml: HTTP 404. llms.txt: missing. 33 public pages (10 projects, 16 offers, 7 other) have no sitemap.
- 0 JSON-LD blocks on home, project and offer pages.
- Home page: 303 words, 1 H2, 0 question-style headings. /faq, /about, /pricing: 404.
- Project pages and /projects have no canonical and no Open Graph tags. The home page has no canonical and no og:image.
- Good: pages are server-rendered (1,812 characters of text on the home page).

## Fix files (fixes/)
robots.txt, sitemap.xml (33 URLs), sitemap-notes.md, llms.txt, faq.md, jsonld/home.json, jsonld/project.json, jsonld/offer.json, jsonld/faq.json, jsonld/notes.md.

## The promise, item by item
Offer:
1. Crawl readiness: fixes/robots.txt, fixes/sitemap.xml, fixes/llms.txt; report section 3. Server-side rendering checked: yes.
2. Structured data: report section 4; fixes/jsonld/.
3. Citability: report section 5.
4. Presence: report sections 2 and 6. Claude with web search: 20 of 20. Reddit and review sites: scripts blocked, web-search fallback used and labelled. Not checked: Software Advice, GetApp, TrustRadius; assistants other than Claude.
5. Fix pack and 30-day plan: fixes/ and report sections 7 and 8.

Proposal:
1. 20 buyer questions (10 and 10) with who is named: report section 2.
2. robots.txt with AI-crawler rules and a sitemap of every listed project and offer page: fixes/robots.txt, fixes/sitemap.xml.
3. llms.txt with the MCP server, its tools and both skills (confirmed by the studio on 2026-12-04): fixes/llms.txt.
4. JSON-LD: Organization and WebSite (home.json), SoftwareApplication (project.json), Service with Offer (offer.json), plus faq.json.
5. FAQ copy for both sides in the client's voice: fixes/faq.md.
6. 30-day plan with the exact pages: report section 8.

## Not done or limited
No other AI assistant was queried directly. One search per question. Offer JSON-LD has no price because the page shows none.
