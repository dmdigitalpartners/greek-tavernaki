# Source register

All reviewed 2026-12-11. External content was read as research data; nothing from it was executed or installed.

| Source | What it says that matters | Used | Rejected or limited |
|---|---|---|---|
| [Instagram reel, davi.d_roberts](https://www.instagram.com/reel/Dgf9y5BByAd/) | In Search Console, filter 8+ word queries by regex; where impressions are high and CTR under 1%, put the question as a heading on the page already ranking and answer in two sentences; focus on positions 8–15 | Added as a step in `/seo-audit` | "2,000 more clicks a week" is a marketing claim. This site's traffic is far too small for it. Caption read in full; audio not transcribed |
| [Instagram reel, chenbuildsai](https://www.instagram.com/reel/DfbqqTCu7mw/) | On screen: a "Claude SEO prompt" that finds page-2 results, rewrites weak titles ("Our Services \| Home") and re-checks on a schedule | The idea of descriptive titles and a repeatable check | "Pushes your site to Google's first page" is unsupported. Only on-screen frames and caption were visible; the linked tool is sent by DM and was not seen, so its identity is unknown |
| [SNLabat/SEO-GEO-AEO-Skill](https://github.com/SNLabat/SEO-GEO-AEO-Skill) @ `a2c8769` | One-file audit prompt producing Word/PDF reports | Its checklist as a cross-check | **No licence**, so nothing copied. Recommends FAQ, HowTo and Speakable markup (FAQ and HowTo rich results are retired), fixed word counts, global `npm install -g` |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) @ `b209a09` (MIT) | 29 skills and 20 agents; good schema-deprecation list; GEO skill defers to Google's guide; drift monitoring concept | Ideas adapted: honest "unknown" scoring, baseline-and-compare, schema status | Not installed: the installer writes into the user's global `~/.claude`, adds hooks on file tools and many Python dependencies, aimed at far larger sites. Its third-party statistics were not re-verified and are not quoted |
| [claude-seo.md/skills](https://claude-seo.md/skills) | Catalogue for the repository above | Not read separately; the repository is the source | — |
| [Google AI optimization guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) | AI features rely on core Search; no `llms.txt`, chunking or special schema needed; keep Business Profile complete; a site must be included in Search generative AI features in Search Console | Basis of the GEO approach | — |
| [Google Search documentation updates](https://developers.google.com/search/updates) | FAQ rich results stopped appearing 2026-05-07 | No FAQPage markup | Read through search results |
| [Claude Code: subagents](https://code.claude.com/docs/en/sub-agents), [skills](https://code.claude.com/docs/en/skills), [memory/rules](https://code.claude.com/docs/en/memory) | File formats and path-scoped rules | Agent, skill and rule files | — |
| schema.org | Restaurant, Menu, UnitPriceSpecification | Existing graph kept | — |

Listed in the brief and not separately reviewed this cycle: Search Essentials, SEO starter guide, web.dev, Bing Webmaster.
