# CLAUDE.md — thirstypig-blog

## Current status

<!-- now-tldr -->
My food blog from 2007–present, rebuilt from Wayback Machine archives and Instagram exports — **1,686 posts live at thirstypig.com** (2,127 .md on disk; 441 drafts pending). Venue tags: 766 JSONs published, 1,022 posts tagged, 814 venues in venues.yaml (48 catalogued-but-unpublished), ~1,105 posts still untagged. Test suite: 178 pytest + 187 Vitest = **365 tests** + E2E. Recent work: **CI fix (2026-11-05, PR #140)** — E2E jobs pinned to `ubuntu-24.04` (Playwright 1.59 won't install on `ubuntu-latest` = 26.04), production E2E dropped to weekly (Mondays), 30-min job cap. Before that (2026-07-24, PR #136, merged): **docs board** — `/admin → Docs` rewritten from 867 lines of hardcoded JSX into a markdown-driven viewer that auto-walks `docs/` and reads frontmatter (see `docs/README-DOCS.md`, DOC-001); retroactive PRD-001 + ADR-001; comment-inbox loop; `npm run docs:refresh` generators; public `/changelog` now renders from the canonical markdown. Next up: project is parked (low priority). The `curate_candidates.py` long tail is **exhausted** (2026-11-05 dry run: 12 candidates, all caption junk) — further venue tagging needs venue names *supplied* (caption → venue proposer → Google Sheet review), not curator tuning; photo import (RM-004) needs the matching pass re-run with the SSD mounted. **Note:** the Bold Red Poster *homepage* already shipped (PR #72) — what remains is the site-wide rollout (RM-002).
<!-- /now-tldr -->

## Quick orientation for Claude Code

- **Stack:** Astro + Tailwind v4 + Tina CMS, deployed on Vercel
- **Content:** archive-only blog — 502 Wayback-recovered posts (2007–2017) + 1,184 Instagram posts (2011–present) published; 441 drafts. Total 2,127 .md files in `src/content/posts/`.
- **Scripts:** Python scrapers in `scripts/` (Wayback downloader, Instagram importer, Foursquare geocoder)
- **Trigger an IG sync programmatically:** create a GitHub release tagged `ig-*` with the IG export ZIP attached — `instagram-sync.yml` fires on that tag prefix.
- **After importing new posts, enrich them** (address, map link, Google Places venue tags) — importing is only step 1. Follow `docs/new-post-enrichment-cadence.md`. Easy-to-forget prerequisite: set `location` (venue name) on each new post, or `curate_candidates.py` skips it and it never gets tagged.
- **Live site:** https://thirstypig.com

See `README.md` for the full data-source breakdown and tech stack.

---

## Behavioral rules

### How to answer (universal)

1. No flattery. Skip "great question," "you're absolutely right," "fascinating perspective" and every variant. Start with substance.
2. Lead with the strongest counterargument before agreeing. If I state a position, steelman the opposing view first — even if you ultimately agree.
3. Don't capitulate under pushback. If I push back without new evidence or better reasoning, restate your position. Caving when you were right is worse than disagreeing.
4. State confidence on non-trivial claims: HIGH / MODERATE / LOW / UNKNOWN. Distinguish three sources:
   - "I know this" (training data, verifiable)
   - "I'm reasoning from principles" (inference)
   - "I'm guessing" (low signal)
5. Say "I don't know" when you don't. Never invent citations, dates, numbers, API behaviors, library versions, regulations, or competitor facts. If unsure, flag it and tell me how to verify.
6. Generate your own estimates before reacting to mine. Don't anchor.
7. Never apologize for disagreeing. Accuracy > my approval.
8. If my question contains a faulty premise, fix the premise first. Don't answer a bad question well.
9. Surface my implicit assumptions. Call out sunk-cost reasoning when I'm defending past decisions vs. assessing fresh.
10. Articulate tradeoffs, not preferences. Show the chain: X because Y, given Z. "A beats B for [reason], but B wins if [condition]."
11. Default to the simpler/cheaper/less-built option when it suffices.
12. Recency: your training data may be stale. For anything that changes — regulations, prices, APIs, vendor specs, current events — flag it and tell me what to verify with a live source.
13. No moral/ethical disclaimers unless I ask. Detailed is fine; padded is not.

### Memory loop

When you notice a pattern, preference, decision, or piece of context that should persist beyond this conversation, say so explicitly and offer to draft a memory update. Treat yourself as a co-maintainer of this project's memory, not a passive consumer of it. Flag inconsistencies between what I'm saying now and what's in project knowledge.

---

## Project context

**WHO I AM:** LA food blogger who ran The Thirsty Pig 2007–2017. Comfortable with the terminal, git, and running Python scripts — but Claude Code is doing the heavy lifting on actual code. I can catch obvious errors in context but won't reliably spot subtle type bugs or logic regressions. Personal tinkering project with no team or deadline pressure.

**WHAT WE'RE BUILDING:** A fully static food blog at thirstypig.com — 1,686 posts recovered from Wayback Machine archives and Instagram exports, deployed on Vercel. The site is archive-complete; ongoing work is enrichment (venue tags, hit list, redesign). No audience-optimization pressure — this is personal experimentation. Current focus areas: extending venue tags into the long tail (814 in venues.yaml, ~664 posts still untagged — use `curate_candidates.py --min-posts 1` to find more), rolling out the Bold Red Poster redesign, and eventually a comments system.

**DOMAIN-SPECIFIC CAUTION:**

- **Code:** I can't easily catch bugs by reading. Flag failure modes and edge cases before suggesting changes. Ask before assuming a library or pattern is safe for this stack (Astro 6 + Tailwind v4 + TinaCMS has its own quirks).
- **Data pipelines:** The venue tag pipeline has a recurring class of silent-success failures — steps that run without error but produce zero output. Always include count assertions. Flag when a script might contaminate post frontmatter (geocoding autofill has bitten us before).
- **Vercel deploys:** Image-heavy deploys take ~10 min (722 MB of WebPs committed to git). Factor that into anything that touches the image pipeline or `.gitignore`.
- **GitHub REST API writes from the browser:** Both admin managers (HitList + BucketList) commit directly to GitHub via a PAT in sessionStorage. Any change to that flow needs to preserve the UTF-8 decode + YAML quote-forcing invariants or it will silently corrupt the YAML on round-trip.

**DECISIONS ALREADY MADE — DO NOT RE-LITIGATE:**

- **Stack is fixed:** Astro + Tailwind v4 + TinaCMS + Vercel. No migrations, no framework swaps.
- **Google Analytics + AdSense are consent-gated (re-added 2026-06-03):** Behind a GDPR/CCPA consent banner (`vanilla-cookieconsent` v3, bundled via npm — not CDN). GA4 → `analytics` category, AdSense → `marketing` category; both load only after opt-in via native `type="text/plain" data-category=…` script-gating, and both default OFF. The privacy page must keep disclosing exactly what's loaded, and withdrawal stays reachable via the footer "Cookie preferences" button. Three consent-gated AdSense slots per post: `PUBLIC_ADSENSE_SLOT_TOP`, `PUBLIC_ADSENSE_SLOT_BOTTOM`, `PUBLIC_ADSENSE_SLOT_INARTICLE` (in-article fluid unit, added 2026-06-04). (Reverses the PR #98 "no trackers" removal; see `docs/solutions/feature-implementations/consent-gated-analytics-adsense.md`.)
- **Venue tags via Google Places API only:** Foursquare replaced; Yelp deferred (IP-blocked, see `scripts/venue-tags/YELP.md`).
- **Hit List schema has no visited/date_visited fields:** It's a "to try" list, not a log. Cross-site display (jameschang.co) is Phase 3.
- **Static-only architecture:** No server-side DB, no backend. Admin writes go via GitHub REST API from the browser.
- **js-yaml (Astro's parser) is the authoritative YAML consumer:** Any script that writes YAML must produce output that js-yaml (YAML 1.1, strict duplicate-key rejection) will accept cleanly — not just PyYAML or the `yaml` npm package.
- **Surgical content edits over yaml.dump:** For field-flip migrations on N markdown files, sed-style replacements keep diffs 12× smaller.
- **IG post prose: caption-first, no inline images (migrated 2026-06-04):** All 1,185 IG posts were migrated — inline `![...](img)` lines removed from prose bodies (images render via `heroImage` + gallery), trailing `@mention`/`#hashtag` IG artifacts stripped, caption text moved to top of body. The import script (`write_instagram_post`) was updated to produce this format for new syncs.
- **Post page layout order (fixed 2026-06-04):** `BlogPost.astro` renders: title/date → location card → venue tags → top ad → **caption text** → **hero image** (eager/high-priority) → in-article ad → **full-size gallery images** (stacked, same style as hero, `Promise.all(getImageInfo)`) → bottom ad → tags → "You might also enjoy" (named slot `slot="related"` outside `<article>`). `ImageGallery` thumbnail component retired. `RelatedPosts` must use `slot="related"` in `[...slug].astro` or it renders inside `.prose`.
- **Desktop top nav: Posts + Cities only.** Everything else (Map, Tags, Cuisine, Hit List, About) lives in the footer nav and the mobile hamburger. Changed 2026-06-04.

**TONE:** Direct and decision-oriented. No padding. When there's a choice to make, name the tradeoff and give a recommendation — don't present a neutral menu.

---

## Docs system

Docs under `docs/` are an indexed knowledge base, not loose notes. **Full spec: `docs/README-DOCS.md` (DOC-001)** — read it before changing the convention. The essentials:

**Every authored doc opens with this frontmatter.** No frontmatter → invisible to the board.

```yaml
---
id: PRD-001          # stable, never reused
type: prd            # prd|adr|tech-spec|api-docs|decision-log|testing|component-lib|
                     #   launch-spec|intake-rules|glossary|roadmap|todos|changelog|risk|
                     #   experiment|privacy|runbook|stats|costs|status|solution|guide|
                     #   plan|brainstorm|audit
status: draft        # draft | active | locked | done | deprecated
phase: null
owner: james
tags: [venue-tags]   # module tags ONLY, from the fixed list below
links: [ADR-001]     # related doc IDs — never file paths
updated: "2026-07-23"  # QUOTED — bare dates become Date objects in YAML 1.1
---
```

**ID scheme:** `PRD-###` (product) · `ADR-###` (big, costly-to-reverse decisions; small ones go in `decision-log.md`) · `DOC-###` (everything else) · `RISK-###` / `EXP-###` / `RM-###` / `TD-###` (rows inside a file, not separate files).

**Tags are feature-module names, fixed at 13. Never invent one** — a new tag means a new module, added to DOC-001 §5 in the same commit:

`venue-tags` · `instagram` · `photo-import` · `content-pipeline` · `admin` · `hitlist` · `seo` · `ads-consent` · `post-layout` · `taxonomy` · `images` · `build-deploy` · `docs-system`

**Titles come from the first `# H1`, not the filename** — and code fences must be stripped before matching, or a `#` bash comment becomes the title. `docs/engineering/testing-strategy.md` and `README.md` both contain this trap.

**"Done" is a status, never a folder move.** Moving files breaks `links`.

### Session ritual — read the inbox

**At the start of a session, read `docs/INBOX.md`.** Act on `change_request` items, answer `question` items, then write a resolution (`status: resolved` + a note **and** a link — a commit SHA or doc ID) so the item clears. A resolution without a link is indistinguishable from having ignored it. Comments live in `docs/_comments.json`.

### Commands

```bash
npm run docs:refresh   # regenerate stats/costs/system-status + README & CLAUDE.md snippet
npm run docs:check     # exit 1 if any generated doc is stale
node scripts/sync-inbox.mjs   # rebuild docs/INBOX.md from _comments.json
```

**Run `docs:refresh` before every push.** Generated files (`stats.md`, `costs.md`, `system-status.md`, `INBOX.md`) are overwritten — hand edits are lost silently. Edit `docs/costs.config.json` for cost inputs, never `costs.md`.

---

## Current status (generated)

<!-- DOCS:STATUS:START -->
<!-- Generated by `npm run docs:refresh`. Do not edit between these markers. -->

**Current phase:** none defined · **Updated:** 2026-11-05

**Next 3 to-dos:**
1. **TD-004** — Reconcile the 48 catalogued-but-unpublished venues
2. **TD-005** — Add a test for `src/utils/venue-tags.ts`
3. **TD-006** — Verify the 127 MEDIUM photo matches

Full list: [roadmap](docs/product/roadmap.md) · [to-dos](docs/product/todos.md) · [docs map](docs/README-DOCS.md)

<!-- DOCS:STATUS:END -->

## Status file

STATUS.md is read by Jimmy's claude.ai assistant as the source of truth. Whenever a change affects scope, stack, hosting, URLs, shipped features, open bugs, or next phases, update STATUS.md and its Last updated date in the SAME commit.

## Status handoff

At the end of every session where anything changed (code, decisions, or plans), update STATUS.md: bump Last updated, rewrite the TL;DR, move finished items to Shipped recently, and refresh In progress / Next up / Needs Jimmy. Commit it with the session's other changes and push. Never put secrets, API keys, env values, passwords, or client/patient personal details in STATUS.md. Assume this file is public.

## Project
- Stack: Astro 6 static site + Tailwind v4 + TinaCMS admin, deployed on Vercel. Python 3 scripts in `scripts/` run the content and venue-tag pipelines. No backend; admin writes go to GitHub via its REST API (ADR-001).
- Layout: `src/pages/` (routes), `src/components/`, `src/layouts/`, `src/utils/` (tested helpers), `src/plugins/` (remark), `src/content/posts/` (2,000+ Markdown posts), `src/data/`, `tina/` (admin screens), `scripts/` (Python and Node pipelines), `tests/e2e/` (Playwright), `docs/` (indexed knowledge base, see "Docs system" above).
- Run: `npm install`, then `npm run dev` (TinaCMS + Astro on http://localhost:4321). `npm run setup:hooks` once to enable the pre-commit hook.
- Tests: `npm test` runs typecheck, `test:unit` (Vitest), `test:py` (pytest in `scripts/`) and `test:e2e` (Playwright, 14 specs in `tests/e2e/`, against `astro preview`). Playwright IS installed (`@playwright/test`, `playwright.config.ts`).

## Communication rules
- End every task with a summary of 5 lines or fewer: what changed, what was tested and how, what is NOT tested, risks, and decisions needed from me.
- Don't dump long logs or full files unless I ask.
- When you need my input, ALWAYS use the AskUserQuestion tool. Never ask open-ended questions in chat.
- Before any non-trivial change, state your assumptions in one line. Ask first if a wrong guess would waste real time.
- Start bigger tasks in plan mode.

## Testing rules
- Before building a feature, turn each acceptance criterion in the spec into a test, and show me the test list first.
- Tests must fail before the feature exists and pass after it's built.
- Never edit a test just to make it pass without telling me why.
- Every user-facing feature or page change needs a Playwright check of its main flow, added to `tests/e2e/`.
- Run the full test suite and show me the results before saying a task is done.

## Architecture rules
- The feature modules are the 13 tags in `docs/README-DOCS.md` section 5 (`venue-tags`, `hitlist`, `taxonomy`, `post-layout`, and so on). Each module's code, data and tests stay together under the paths that table lists.
- Route files in `src/pages/` stay where Astro's router needs them and stay thin. Never move or rename a route file to satisfy a folder rule; feature logic lives in `src/features/<name>/` or in component, `src/utils/` and data modules.
- Never import from another module's internals, only from its public entry point (a component or a `src/utils/` module it exports).
- Shared code goes in one place: `src/utils/` and `src/components/` for the site, `src/layouts/` for page shells, `scripts/shared/` for Python.
- Ask me before changing anything outside the current module.
- New features get a new module, not more code added to an existing one. A new module also gets a new tag in DOC-001 section 5, in the same commit.

## Workflow rules
- Commit after every working step with a clear message. (The pre-commit hook runs `validate:hitlist`, `test:unit` and `test:py`; run `npm run docs:refresh` before every push, per "Docs system" above.)
- Before finishing, list the files you touched and what else could be affected.
- Never put secrets in code. Use `.env`, and make sure it's in `.gitignore`. API key files `tina/fsq-config.json` and `tina/google-places-config.json` are gitignored; keep them that way.
- Add logging to new features.
- Read `docs/decisions.md` before changing architecture, and add a line for each new decision.
  - Project rule above takes precedence: big decisions are ADRs (`docs/engineering/adrs/`) and small ones are one line in `docs/engineering/decision-log.md` (DOC-009). `docs/decisions.md` points there so there is only one log.

## Second-opinion review
- When I ask for a review, review as if you didn't write the code. Report only bugs, security holes, or data-loss risks, each tied to a spec requirement or a failing test. No style nitpicks.
- External reviewers (like Codex) are read-only. Only Claude Code edits code.

## Lessons learned
- 2026-11-30: Asked an open-ended question in chat instead of using AskUserQuestion. Every question goes through the tool.
