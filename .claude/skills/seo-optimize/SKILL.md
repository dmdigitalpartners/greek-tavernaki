---
name: seo-optimize
description: Implement the highest-value, low-risk SEO improvements from the latest audit on the Tavernaki site and verify them. Use when asked to fix SEO issues, improve rankings or work through the SEO backlog.
argument-hint: "[opportunity id or topic]"
---

1. Read `docs/seo/opportunities.md` and the newest report in `docs/seo/reports/`. If the newest is over three months old, run `/seo-audit` first.
2. Pick `$ARGUMENTS`, or else open P0 and P1 items. Skip anything blocked on the owner and say what it is waiting for.
3. **Before editing, list every change that will be visible on the site and wait for a yes.** Non-visual changes can proceed.
4. Create a branch. Capture a baseline (`npm run seo:check`; `npm run seo:cwv` if performance is involved).
5. Implement. Follow `.claude/rules/seo.md`.
6. `npm run build`, `npm run seo:check`, compare mobile and desktop screenshots (`node screenshot.mjs http://localhost:3000/<page>`), check both languages.
7. Run the `seo-verifier` agent on substantial changes and fix what it confirms.
8. Update `implementation-log.md` and `opportunities.md`. Commit. Ask before pushing: `main` deploys to production.

Report what changed, the evidence it worked, and what can only be confirmed after deployment or recrawl.
