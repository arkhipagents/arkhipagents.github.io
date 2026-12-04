# Delivery proof: AI search visibility audit for Arkhip Agents

Report: https://arkhipagents.github.io/d/fvyfe6yxn4tz/audit/report/
Files: https://arkhipagents.github.io/d/fvyfe6yxn4tz/audit/fixes.zip

## What was checked (2026-12-04, UTC)
- Home page https://arkhipagents.github.io/: rendering, robots.txt, sitemap, llms.txt, JSON-LD, content structure, head tags.
- Off-site: Wikipedia, Wikidata, YouTube; Reddit and review sites by web-search fallback (direct checks were refused).
- 20 buyer questions asked to Claude with web search; the client's name was looked for in every answer.

## Score: 23.8 / 100 (grade F)
- Technical 80 · Content structure 10 · Structured data 35 · Off-site presence 0 · Mentions 0

## Main findings
1. Arkhip Agents was named in 0 of 20 answers from Claude with web search.
2. Home page citable structure: 10 / 100. 411 words, 0 tables, 0 passages of 50-150 words, 0 question-style H2, no visible date.
3. Structured data: 35 / 100. Organization with 5 services; 0 knowsAbout topics, 1 sameAs link, no founder, no FAQPage.
4. Working well: server-rendered page (2,395 characters in raw HTML), 19 of 19 AI and search bots allowed, llms.txt valid (2 sections, 5 links).
5. Head tags: meta description is 232 characters (aim for 160 or fewer); no og:image.
6. No Wikipedia or Wikidata entry; 0 YouTube videos.

## Fix files
robots.txt, sitemap.xml, sitemap-notes.md, llms.txt, jsonld/organization.json, jsonld/faqpage.json, jsonld/notes.md, faq.md.

## Could not be checked
- Reddit and G2, Capterra, Trustpilot: direct checks refused; web search found nothing, which is not proof of absence.
- Software Advice, GetApp, TrustRadius: not checked.
- ChatGPT, Perplexity, Google AI Overviews: not queried directly (16 of 16 indirect checks unknown).
- Traffic, rankings and revenue: not measured; none are estimated.

Prepared by Arkhip Agents · 2026-12-04
