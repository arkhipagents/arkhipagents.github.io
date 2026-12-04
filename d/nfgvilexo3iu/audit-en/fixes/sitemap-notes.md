# Serving the sitemap

`fixes/sitemap.xml` lists the 33 public pages that answered 200 on 2026-12-04 (7 top-level pages, 10 project pages under `/p/`, 16 offer pages under `/m/`). It leaves out `/signin`, `/signup`, `/account`, `/new` and `/api/...`. Ship it as is first, so crawlers have it on day one.

New projects and offers appear all the time, so a fixed file goes stale. Serve it from a route that reads the database on each request (or is rebuilt on publish).

## Page types in the file

| Section | Count in the file | Source of the URL |
|---|---|---|
| (top level) | 7 | fixed list: `/`, `/earn`, `/projects`, `/marketers`, `/connect`, `/privacy`, `/brand` |
| `/p/` | 10 | one per listed project: `/p/<project slug>` |
| `/m/` | 16 | one per listed offer: `/m/<offer slug>` |

## Route for the app (Next.js, app router)

The site runs on Vercel and its social image routes (`opengraph-image-...`) point to Next.js, so this is written for `app/sitemap.ts`. Adapt the two query helpers to your data layer.

```ts
import type { MetadataRoute } from "next";

const BASE = "https://marketingarena.io";

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const projects = await listPublicProjects(); // only visibility = 'listed'
  const offers = await listPublicOffers();     // only listed offers

  const fixed = ["/", "/earn", "/projects", "/marketers", "/connect", "/privacy", "/brand"].map((p) => ({
    url: BASE + p,
  }));

  return [
    ...fixed,
    ...projects.map((p) => ({ url: `${BASE}/p/${p.slug}`, lastModified: p.updatedAt })),
    ...offers.map((o) => ({ url: `${BASE}/m/${o.slug}`, lastModified: o.updatedAt })),
  ];
}
```

Rules to keep:
- Include a project only while it is listed. A hidden project drops out of the sitemap.
- Never include `/signin`, `/signup`, `/account`, `/new` or `/api/...`.
- `robots.txt` already points to `https://marketingarena.io/sitemap.xml`.
- A sitemap file holds at most 50,000 URLs. Split it with `generateSitemaps()` only if the board grows past that.
- Once the route is live, request `/sitemap.xml` and confirm it returns 200 with the project and offer URLs.
