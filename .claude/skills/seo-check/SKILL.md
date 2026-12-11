---
name: seo-check
description: Quick SEO regression check for the Tavernaki site (metadata, links, assets, canonicals, sitemap, structured data, translations). Use after editing pages, menu data or routing, and before a push.
argument-hint: "[production]"
---

Read-only. Do not fix anything unless asked.

1. If `$ARGUMENTS` contains "production": `node _tools/seo-check.mjs https://www.tavernaki-plovdiv.com`.
2. Otherwise make sure the local server is up (`curl -sf localhost:3000 >/dev/null`, else start `npm run serve` in the background), then `npm run seo:check`.
3. If `js/menu-data.js` changed, also `node _tools/validate-menu.mjs`.

For a production run, also confirm with `curl -sI`:
- `/index.html` and `/pages/menu.html` answer 308;
- `https://greek-tavernaki-iota.vercel.app/` sends `x-robots-tag: noindex`;
- `/docs/seo/README.md` answers 404.

Report: pass or fail, each error with its likely cause and fix. Warnings in one short list.
