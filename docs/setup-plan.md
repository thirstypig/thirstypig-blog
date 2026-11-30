---
id: DOC-024
type: plan
status: draft
phase: null
owner: james
tags: [build-deploy]
links: [DOC-001, ADR-001]
updated: "2026-11-30"
---

# Setup plan (plans only, nothing here has been executed)

Written 2026-11-30 during the Vibe Coding Playbook rollout.

## 1. Testing plan

Already installed: Vitest (`src/utils`, `src/plugins`, `scripts/*.test.mjs`),
pytest (`scripts/test_*.py`), Playwright (14 specs in `tests/e2e/`, run in CI
and nightly against production), plus `tsc` typecheck and a pre-commit hook.
Nothing new needs installing.

Gaps worth covering next with Playwright, in priority order:
1. Venue tags on a post page: a known tagged post renders its `<VenueTags>` pills from `/venue-tags/{place_id}.json`, and an untagged post renders none (the pipeline's silent-zero-output failure class).
2. TinaCMS Hit List manager round-trip: with the GitHub API mocked, saving an entry with non-ASCII text and a colon produces YAML that js-yaml accepts (the UTF-8 and quote-forcing invariants).
3. Post page layout order: title, location card, venue tags, caption, hero, gallery, related posts, in that order, with related posts outside `.prose`.
4. Consent: GA4 and AdSense scripts stay inert until opt-in, and "Cookie preferences" in the footer reopens the banner (check whether `consent.spec.ts` already covers withdrawal).
5. Search: a query returns results ranked by tag mention count.

## 2. Module isolation plan

Route files in `src/pages/` never move. The plan extracts logic, never routes.

Current mapping (from DOC-001 section 5): `venue-tags` (`scripts/venue-tags/`, `VenueTags.astro`, `src/utils/venue-tags.ts`), `hitlist` (`hitlist.astro`, `hitlist-entry.ts`, `validate_hitlist.mjs`), `taxonomy` (`src/pages/{cities,regions,cuisine,categories,tags}`, `regions.ts`, `TagGraph.astro`), `post-layout` (`BlogPost.astro`, `RelatedPosts`, `PostCard`, `PostGrid`), `ads-consent`, `seo`, `images`, `admin` (`tina/`), and `content-pipeline` (32 loose Python scripts).

Order, lowest risk first:
1. Leave well-bounded modules (`venue-tags`, `hitlist`, `images`) as they are; they already have tests beside their utils.
2. Move route-file logic that has grown (data shaping inside `src/pages/*.json.ts` endpoints) into `src/utils/` modules with unit tests; the route file keeps only the call.
3. Group `content-pipeline` scripts by job (titles, descriptions, locations, images) under `scripts/content-pipeline/<job>/`, updating any workflow or doc that calls them by path.
4. `tina/` admin screens last: they carry the GitHub-write invariants and are hardest to test.

What could break: workflows and launchd jobs that call scripts by path; Python imports from `scripts/shared`; the docs board's title and tag parsing; the Vercel build if a moved util is imported by a `.json.ts` endpoint at build time.

## 3. Logging plan

There is no server; the site is static on Vercel.
- Build time: Astro build output, `validate:hitlist`, and the Python pipelines' own console output. Pipelines should keep printing count assertions (posts scanned, venues tagged, files written) and exit non-zero on zero output, since silent success is this repo's known failure class.
- Scheduled jobs (GitHub Actions `instagram-sync`, `hitlist-sync`, `nightly`): the Actions log is the record; add a one-line summary of counts at the end of each job.
- Client: cookieless Vercel Analytics is already loaded. Client error reporting is optional and not recommended unless a real problem appears; any added service must be disclosed on `/privacy`.
