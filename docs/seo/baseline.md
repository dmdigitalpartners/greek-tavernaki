# Baseline

Measured 2026-12-11. "Before" is `main` at 710a194, identical to production that day. "After" is branch `feat/seo-growth-system`, local only.

## Internal diagnostic score

Our own checklist for tracking progress. **It is not a Google score and does not predict ranking.** Each category is passes ÷ (passes + fails). Unknown items are listed but not counted.

| Category | Weight | Before | After | Passes and fails (after) | Not counted (unknown) |
|---|---|---|---|---|---|
| Technical SEO, indexability | 25% | 89 (8/9) | 89 (8/9) | Pass: routes 200, robots and sitemap, canonicals, redirects, real 404, internal files not served, no console or asset errors, project alias noindexed. Fail: stale indexable copy on greek-tavernaki.vercel.app | Index coverage in Search Console |
| On-page, content | 20% | 44 (4/9) | 78 (7/9) | Pass: unique titles, unique descriptions, one H1, alt text, brand in both alphabets in home title, snippets match page content, English toggle translates fully. Fail: /menu has no category headings, /parties title not in searchers' words | — |
| Performance, UX (mobile lab) | 15% | 44 (4/9) | 67 (6/9) | Pass: LCP ≤2.5 s on /contact and /parties, CLS, blocking time, no double hero download, hero video under 5 MB. Fail: LCP on /, /menu, /about | INP, field data |
| Structured data, entity | 10% | 83 (5/6) | 100 (6/6) | Pass: Restaurant graph, NAP matches page, Menu graph, Menu language matches page, prices match data, no self-published ratings | Google Rich Results Test |
| Local | 10% | 67 (4/6) | 83 (5/6) | Pass: NAP consistent on site, hours, click-to-call, map, one-tap directions. Fail: directories disagree | Google Business Profile completeness |
| GEO, AEO readiness | 10% | 50 (3/6) | 67 (4/6) | Pass: text readable without JavaScript, crawlers allowed, business facts stated plainly, visitor questions answered. Fail: no lunch menu, no event dates | Whether AI answers cite the site |
| Architecture, internal links | 5% | 100 (3/3) | 100 (3/3) | Pass: all pages in navigation, all in sitemap, no broken internal links | — |
| Measurement, maintainability | 5% | 25 (1/4) | 75 (3/4) | Pass: automated check, check covers drift bugs, documented process. Fail: no current Search Console data | Call and direction tracking (Microsoft Clarity loads after consent; no call or direction events are set up) |
| **Weighted total** | 100% | **64** | **82** | | |

The directions link and the visitor questions are visual changes awaiting approval. Dropping them lowers Local to 67 and GEO/AEO to 50, and the total to 78.

## Performance, local lab

`npm run seo:cwv`, Puppeteer, mobile profile (4× CPU, 1.6 Mbps, 150 ms). Medians; before = 2 valid runs (a third returned nothing), after = 3. The local server does not compress, so compare these with each other only.

| Page | LCP before | LCP after | Weight before | Weight after |
|---|---|---|---|---|
| / | 3.72 s | 3.73 s | 558 KB | 561 KB |
| /menu | 5.02 s | 3.96 s | 852 KB | 578 KB |
| /about | 3.79 s | 3.31 s | 970 KB | 708 KB |
| /contact | 1.40 s | 1.41 s | 208 KB | 211 KB |
| /parties | 2.24 s | 1.66 s | 381 KB | 245 KB |

CLS stayed at or below 0.01 everywhere. Blocking time after: 0 ms. Desktop LCP was about 1.1 s or less in both versions, with run-to-run noise larger than any difference.

Hero video file: 11.25 MB → 4.57 MB (SSIM 0.972 against the original). It loads after the page, so it does not show in the weights above.

## Performance, production (before only)

One run, 2026-12-11 08:11 UTC, same tool against the live site.

| Page | Mobile LCP | CLS | Weight |
|---|---|---|---|
| / | 3.60 s | 0.001 | 478 KB |
| /menu | 3.43 s | 0 | 694 KB |
| /about | 3.41 s | 0 | 839 KB |
| /contact | 0.79 s | 0 | 77 KB |
| /parties | 1.51 s | 0 | 250 KB |

PageSpeed Insights was not available (keyless quota exhausted). No field data was seen.

## Search performance

The newest data is from the earlier audit: Search Console 2026-08-20 to 08-26, 7 clicks, 232 impressions, CTR 3.0%, average position 6.6. "тавернаки": 91 impressions at position 6.4. "гръцки ресторант пловдив": position 21.2. Nine days of data, now months old. Replace it with a fresh export.
