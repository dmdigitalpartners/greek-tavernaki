---
paths:
  - "index.html"
  - "404.html"
  - "pages/**"
  - "js/**"
  - "sitemap.xml"
  - "robots.txt"
  - "vercel.json"
  - "serve.mjs"
---

# SEO guardrails for this site

When you add or change a page, route, menu item, visible copy or navigation:

- Tell the user before making visual changes and wait for a yes.
- Title, meta description, canonical, Open Graph: unique per page, changed in **both** the HTML and the `bg` string in `js/translations.js`, with `en` kept in step.
- New page: add it to `vercel.json` rewrites and redirects, `serve.mjs` ROUTES, `sitemap.xml`, and link to it from at least one other page. Add JSON-LD with a BreadcrumbList.
- Update `lastmod` in `sitemap.xml` only for pages whose content really changed.
- Business facts (address, phone, hours) must stay identical across HTML, JSON-LD, `js/site-config.js` and `docs/seo/business-profile.md`.
- Images need `alt`, `width`, `height`. A preloaded responsive image needs `imagesrcset` matching the `<img>`.
- Never add `aggregateRating`.
- After changes: `npm run build`, then `npm run seo:check` with `npm run serve` running.

For anything larger, use the `seo-growth-agent` agent.
