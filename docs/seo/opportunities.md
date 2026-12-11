# Opportunities

Updated 2026-12-11. "Visual" means ask before doing it.

| ID | P | Item | Evidence | Effort | Risk | Visual | Needs | Validate by |
|---|---|---|---|---|---|---|---|---|
| O1 | P0 | Remove or redirect the stale `greek-tavernaki.vercel.app` | 200, no noindex, no canonical, old title, Takeaway links | Minutes | Low | No | Owner finds the account | URL returns 308 or 404 |
| O2 | P1 | Deploy this branch | Fixes are local only | Minutes | Low | Includes visual changes | Approval | `/seo-check production` |
| O3 | P1 | Claim and complete Google Business Profile | Listing showed "Claim this business" on 2026-12-11; brand ranked behind Maps and platforms (Aug) | Ongoing | Low | No | Owner | Calls, directions, brand position |
| O4 | P1 | Fresh Search Console export and striking-distance pass | Newest data is 9 days from August | 30 min | None | No | Owner export | — |
| O5 | P1 | Consistent address, hours, email in directories | 28 vs 28а; 23:00 vs 00:00; old email | 1 h | Low | No | Owner | Spot check |
| O6 | P2 | Mobile LCP under 2.5 s on `/`, `/menu`, `/about` | Lab 3.4–3.6 s on production before this work | Half a day | Medium: touches fonts and hero | Possibly | — | `npm run seo:cwv`, PageSpeed |
| O7 | P2 | `/parties` title and description in searchers' words | Autocomplete: "ресторант за рожден ден пловдив" | 20 min | Low | No (tab title and snippet) | Owner confirms event types | GSC queries for /parties |
| O8 | P2 | Publish the lunch menu | "обедно меню пловдив" has many variants; site mentions lunch without listing it | Half a day | Low | Yes | Owner sends dishes and prices | New queries on /menu |
| O9 | P2 | Visible H2 heading per menu category | `/menu` goes from H1 straight to dish H3s | 1 h | Low | Yes | Approval | Outline in checker |
| O10 | P2 | Event dates on the site when announced | No dated events are published | 1 h per event | Low | Yes | Client decision | Event queries |
| O11 | P3 | Real `/en/` pages with hreflang | EN is a toggle on one URL | ~1 day | Medium | No | English demand in GSC | Indexed EN URLs |
| O13 | P3 | Host fonts locally | Render-blocking Google Fonts stylesheet; also removes a third-party request | 2 h | Low | Should be none | — | LCP/FCP |
| O14 | P3 | Run PageSpeed Insights and Rich Results Test | PageSpeed keyless quota was exhausted on 2026-12-11 | 10 min | None | No | A browser | — |
