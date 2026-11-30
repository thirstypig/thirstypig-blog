---
id: DOC-023
type: guide
status: active
phase: null
owner: james
tags: [docs-system]
links: [DOC-009, ADR-001, DOC-001]
updated: "2026-11-30"
---

# Architecture decisions (pointer)

The Vibe Coding Playbook asks for a decisions file here. This repo already
keeps decisions in two places, so this file points to them instead of
starting a third log that would drift:

- Big, costly-to-reverse decisions: ADRs in [`engineering/adrs/`](engineering/adrs/).
- Small calls, one line each: [`engineering/decision-log.md`](engineering/decision-log.md) (DOC-009).

Read both before changing architecture, and record new decisions there, not here.

## Entries recorded here

- (identified 2026-11-30): Static-only architecture; admin writes go through the GitHub REST API from the browser, with no server, database or auth provider. See ADR-001.
- 2026-11-30: Adopted the Vibe Coding Playbook in `CLAUDE.md`. Its "/features" rule maps onto the 13 module tags in DOC-001 section 5; route files stay in `src/pages/` and stay thin; "/shared" maps to `src/utils/`, `src/components/`, `src/layouts/` and `scripts/shared/`. No rule may require moving a route file.
