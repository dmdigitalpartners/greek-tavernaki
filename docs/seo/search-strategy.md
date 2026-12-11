# Search strategy

In order of expected value for reservations and orders. This is judgement, based on the evidence in the neighbouring files.

1. **Own the brand name.** In August most impressions were people searching for Tavernaki by name, and the site sat around position 6 behind Maps and delivery platforms. Fix: Business Profile pointing to the site, identical name/address/phone/hours everywhere, links to the site from Facebook, Instagram and listings. Retire the stale copy on `greek-tavernaki.vercel.app`.
2. **Win in Maps for "гръцки ресторант".** Decided mainly by relevance, distance and prominence, which means categories, reviews, photos and activity on the Business Profile. Owner work; see the checklist.
3. **Answer what people check before coming.** Menu with prices, hours, parking, directions, delivery, events. The site now covers these except lunch-menu details and music dates.
4. **Events.** Higher value per booking and little competition in the results seen. Sharpen `/parties` around the words people use, add real facts (capacity, set menus) when the owner supplies them.
5. **Seafood.** A distinct strength with its own searches. Better served by clear sections and real photos on `/menu` than by a new thin page.
6. **English.** Real `/en/` URLs would let tourists find the site in English. About a day of work; worth it only if Search Console shows English demand.

## AI search

Google's guidance is that visibility in AI Overviews and AI Mode comes from ordinary SEO: indexable, useful, accurate pages and a complete Business Profile. So there is no separate GEO workstream, no `llms.txt`, no special markup. What helps this business: the same facts everywhere, plain visible answers, and mentions on the local sites that assistants already cite.

Crawler access: `robots.txt` allows everything, including AI search and training crawlers. That is unchanged. Blocking training crawlers (for example GPTBot, ClaudeBot, Google-Extended) while keeping search crawlers is the owner's choice.

## Not doing

New location pages, blog posts for their own sake, dish-by-dish pages (until Search Console shows dish queries), review markup, paid tools.
