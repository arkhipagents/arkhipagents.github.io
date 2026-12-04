# JSON-LD: how to fill the blocks

Paste each block into the `<head>` of the page type as `<script type="application/ld+json">`, rendered on the server so crawlers see it in the HTML. None of these pages carried JSON-LD when checked on 2026-12-04.

| File | Page type | Schema type | Filled from |
|---|---|---|---|
| `home.json` | `/` | Organization + WebSite | the home page; sits on the home page only |
| `project.json` | `/p/<slug>` (10 pages) | SoftwareApplication | `/p/marketingarena.io` |
| `offer.json` | `/m/<slug>` (16 pages) | Service with Offer | `/m/arkhip-agents-ai-search-audit` |
| `faq.json` | `/` or a new `/faq` page | FAQPage | `faq.md`, word for word |

`project.json` and `offer.json` are the real values of one page each. For every other page of the same type, generate the block from the same fields.

## Project pages (`/p/<slug>`)

| JSON-LD property | Field on the page |
|---|---|
| `@id` and `url` | the page's own canonical URL, `https://marketingarena.io/p/<slug>` |
| `name` | project name (the page H1) |
| `description` | tagline, then the "What it does" text |
| `sameAs` | the project's own website (the "Visit ..." button), when it has one; leave the property out when it has none |
| `audience.audienceType` | "Who it is for" |
| `image` | the project's screenshots, in page order; leave out when it has none |
| `applicationCategory` | `BusinessApplication` as a default; set it per project if the project record has a category |
| `operatingSystem` | `Web` for products with a website; leave out for others |
| `installUrl` | leave out unless the project has a link to start using it |
| `publisher` | always `{"@id": "https://marketingarena.io/#organization"}` (the Organization block on the home page) |

## Offer pages (`/m/<slug>`)

| JSON-LD property | Field on the page |
|---|---|
| `@id` and `url` | the page's own canonical URL, `https://marketingarena.io/m/<slug>` |
| `name` | offer title (the page H1) |
| `description` | the offer summary, same text as the meta description |
| `serviceType` | the offer's channel or kind of work |
| `provider.name` and `provider.url` | the seller's name and the seller link on the page ("Visit ...") |
| `offers.seller` | same seller |
| `offers.price` and `offers.priceCurrency` | the offer's price, when the page shows one (see below) |
| `broker` | always `{"@id": "https://marketingarena.io/#organization"}` |

## Additions to make (left out of the blocks because the pages do not show them)

- Price: `/m/arkhip-agents-ai-search-audit` shows no price, so `offer.json` has none. Offers that do state one (for example "$10" in a title or a price line) should add `"price": "<number>"` and `"priceCurrency": "USD"` inside `offers`. Show the price on every offer page so the block can carry it.
- Delivery time: the page says delivery is within 48 hours. Showing it as a field makes it quotable.
- Profile links: no social or directory profiles are shown on the site, so the Organization block has no `sameAs`. Add the company's public profiles (for example LinkedIn, GitHub, YouTube) to `sameAs` once they exist.
- Founder or team: not shown anywhere on the site, so there is no `founder` property.
- Dates: no visible publish or update date on any page checked. Add `dateModified` to project and offer pages once the page shows one.
- Open Graph and canonical tags: project pages and `/projects` have no canonical link, no `og:title`, no `og:description` and no `og:image` (see `data/head-project.json`, `data/head-projects-list.json`). Offer pages already have them.
