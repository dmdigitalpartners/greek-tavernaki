---
name: seo-audit
description: Full SEO, local SEO, GEO and AEO audit of the Tavernaki site without changing application code. Use when asked to audit, review search performance, research competitors or keywords, or find new search opportunities.
argument-hint: "[full | local | geo | competitors | keywords | performance]"
---

Scope is `$ARGUMENTS`; empty means `full`. Change nothing outside `docs/seo/`.

1. Read `docs/seo/README.md`, `baseline.md`, `opportunities.md` and the latest implementation-log entry.
2. Ask whether there is a fresh Search Console export. It is the most valuable input; without it say so and label query advice as unmeasured.
3. Gather evidence for the scope:
   - **technical**: `/seo-check production`, headers, redirects, robots, sitemap, rendered DOM and console errors on mobile and desktop.
   - **performance**: `node _tools/measure-cwv.mjs https://www.tavernaki-plovdiv.com`, three runs. Lab data, not visitor data.
   - **local**: name/address/phone/hours on Google Maps, Wolt, Glovo, Bolt, Tripadvisor and Bulgarian directories, compared with `business-profile.md`.
   - **geo**: search the queries in `keyword-map.md`; note which sources are cited and whether facts about Tavernaki are right. Check Google's current AI optimization guide before advising anything.
   - **competitors**: refresh `competitors.md`.
   - **keywords**: real results and autocomplete (Bulgarian and English). Never state volumes or difficulty you did not measure.
4. With a Search Console export, also run the striking-distance pass: pages ranking 8–15, and long question queries (regex `^(\S+\s+){7,}\S+$`) with many impressions and CTR under 1%. Each is a candidate for a clearer title or a direct answer on the page that already ranks.
5. Score with the weights in `baseline.md`, using the same rubric so runs are comparable. Unmeasured is "unknown", not zero or pass. It is an internal diagnostic, not a Google score.
6. Write `docs/seo/reports/YYYY-MM-DD-audit.md`: findings with evidence, priority (P0–P3), effort, risk, how to validate; changes since the last audit; what could not be checked. Update `opportunities.md`.

Reply with the top five findings and the recommended next action.
