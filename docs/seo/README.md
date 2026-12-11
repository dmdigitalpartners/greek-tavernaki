# SEO system for tavernaki-plovdiv.com

The working memory of the `seo-growth-agent`. Created 2026-12-11. Earlier work: [`_docs/SEO-AUDIT.md`](../../_docs/SEO-AUDIT.md) (2026-08-29).

## How to use it

In Claude Code, from the project folder (restart the session once so new agents and skills load):

| Command | What it does | Changes the site? |
|---|---|---|
| `/seo-check` | Regression check, local. `/seo-check production` for the live site. About a minute | No |
| `/seo-audit` | Full audit. Narrow it with `local`, `geo`, `competitors`, `keywords`, `performance` | No, writes only here |
| `/seo-optimize` | Implements open P0/P1 items, verifies, logs. Asks before visual changes and before pushing | Yes |
| `/seo-report` | Progress report; `owner` (Bulgarian, plain) or `internal` | No |

Or ask in plain words: "use seo-growth-agent to…". `seo-verifier` is a second, read-only agent that tries to prove the first one wrong.

A good rhythm: `/seo-check` after any site edit; a Search Console export plus `/seo-audit` once a month.

## What is where

| File | Content |
|---|---|
| [business-profile.md](business-profile.md) | Verified facts, and what still needs the owner |
| [baseline.md](baseline.md) | Scores and measurements to compare against |
| [keyword-map.md](keyword-map.md) | Which page answers which search |
| [search-strategy.md](search-strategy.md) | Where the growth is |
| [competitors.md](competitors.md) | Other Greek restaurants in Plovdiv |
| [opportunities.md](opportunities.md) | Open work, prioritised |
| [implementation-log.md](implementation-log.md) | What changed, why, how it was checked |
| [owner-checklist.md](owner-checklist.md) | Actions that need account access |
| [source-register.md](source-register.md) | Research sources and what was taken or rejected |
| [reports/](reports/) | Dated audits and reports |

This repository is public. Nothing private goes in this folder. It is excluded from deployment by `.vercelignore`.

## Tools

No paid services. `_tools/seo-check.mjs` (`npm run seo:check`), `_tools/measure-cwv.mjs` (`npm run seo:cwv`), `_tools/validate-menu.mjs`. There is no CI; the checker is the local gate before a push.

Not connected, so not available to the agent: Search Console API, Google Business Profile, GA4, PageSpeed API key. Search Console data arrives as a manual export.
