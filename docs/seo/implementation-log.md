# Implementation log

Newest first. Status: **local** (verified on this machine), **production** (verified live), **recrawl** (waiting on search engines).

## 2026-12-11 — first cycle, branch `feat/seo-growth-system`

All entries are **production**: approved and deployed 2026-12-11 (commit `056744e`). `seo-check` passed against the live domain; no console or HTTP errors on five pages, mobile and desktop. Search effects are **recrawl**.

### No visible change

| Change | Why | Checked by |
|---|---|---|
| Hero preload on /menu, /about, /contact, /parties uses the same responsive set as the image | Phones downloaded the hero twice | Network weight and LCP before/after |
| Home title and social titles: "Тавернаки (Tavernaki) — гръцки ресторант в Пловдив" (browser tab and search snippet only) | People search the name in Cyrillic | seo-check |
| /menu description no longer mentions a lunch menu | The page does not show one | Read page against snippet |
| Menu structured data in Bulgarian | It was English on a Bulgarian page | Checker compares it with `menu-data.js` |
| `seo-check.mjs`: finds pages itself; checks preload, translation keys, titles, every responsive image, menu data, opening hours, phone | These bugs passed the old check | New check fails on the old code, passes on the new; nine deliberately injected faults all caught |
| sitemap `lastmod` updated on /, /menu, /contact | Their content changed | seo-check |
| Google Maps link replaced in structured data and the address card (/, /contact) | The old short link returned 404, including on the live site | Opened the new URL: it shows the restaurant's listing |
| `.vercelignore`, `.gitignore` | Keep agent files and docs off the website; track agents, skills and rules but not local settings | `git check-ignore` |
| SEO agent, verifier, rule, four commands, `docs/seo/` | Repeatable process | — |

### Visible change (approved 2026-12-11)

| Change | Where |
|---|---|
| Address card opens Google Maps directions, with a text link | /, /contact |
| Eight visitor questions and answers, built from facts already on the site; no FAQ markup (Google retired FAQ rich results) | /contact |
| Footer year 2025 → 2026 | all pages |
| Footer delivery line now translates in English | /menu |
| Hero video recompressed, 11.25 → 4.57 MB | / |
