---
name: seo-report
description: Produce a plain-language SEO progress report for the Tavernaki site owner or for Daniel, comparing the previous and current state. Use when asked for an SEO report, status or progress update.
argument-hint: "[owner | internal]"
---

Audience is `$ARGUMENTS`; default `owner`. For the owner write in Bulgarian, without jargon.

1. Read the two newest reports in `docs/seo/reports/`, `baseline.md`, `implementation-log.md`, `opportunities.md`.
2. Run `/seo-check production` so "current" is current.
3. If a Search Console export or Business Profile figures were provided, compare the same date ranges. If not, say search results were not measured. Do not substitute estimates.
4. Write `docs/seo/reports/YYYY-MM-DD-report.md`: what was done; what the numbers show (measured only); what is still open; what it means for reservations and orders; the next three actions, saying who does each.

The repository is public: leave out anything private.
