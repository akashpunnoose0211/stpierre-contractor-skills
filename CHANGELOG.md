# Changelog — St. Pierre Contractor Skill Library

All notable changes to the public library. Uses [semantic versioning](https://semver.org):
`MAJOR.MINOR.PATCH`. Each release is tagged so a broken update can be rolled back to the previous
tag (see `release-checklist.md`).

## [1.0.0] — 2026-07-15

First release of the seven-skill public library. **Staged and release-ready — not yet public.**
Everything below is built, tested, and privacy-scanned locally; the public GitHub repository, the
`v1.0.0` tag push, and the live kit-page install links are Akash-gated (SOW §11–12) and listed in
`release-checklist.md`.

### Added — seven installable skills (book install order)
- **Backlog Planner** (`backlog-planner`) — pilot. Appointment target (Next-Hire Number),
  cost-per-sold-job view, hire-or-fix-first verdict, the Blueprint's Monday 7, 90-day plan.
- **Booking Engine Builder** (`booking-engine-builder`) — business-facts sheet, qualification
  flow, follow-up ladder, post-quote rail, rescue play, 9-lead test plan.
- **AI CSR Installer** (`ai-csr-installer`) — 4 gates, agent prompts, fields/tags/stages map,
  6-workflow build sheet, rescue SOP, 9-lead QA pack. Notes the done-for-you preloaded GHL option.
- **Data Engine Auditor** (`data-engine-auditor`) — weekly ledger, 7 formulas, bottleneck map,
  hire-timing trend, Friday keep/fix/rotate/pause. Defers the hire verdict to the Backlog Planner.
- **Content Engine Builder** (`content-engine-builder`) — 97% Rule, symptom bank + fear map,
  monthly shot list, 5 trust videos, ad brief, organic plan, fake-lead check. Drafts only.
- **Ops Engine Builder** (`ops-engine-builder`) — owner-removal order, SOP capture, role
  ownership map, access/trust ladder, automation-readiness. Defers the database build to AI OS.
- **AI OS Architect** (`ai-os-architect`) — 5-table schema, 3 sync recipes, scoreboard plan,
  read-only-key/RLS access model, backups, handoff map. Plan + local files only.

### Added — foundation
- Shared intake reused by all seven skills: `shared-intake/contractor-profile.md`,
  `shared-intake/MY-NUMBERS.md`.
- Library index (`README.md`) with install order and both-tool (Claude Code + Codex) install steps,
  now pinned to the `v1.0.0` tag URLs.
- `LICENSE.md` (free-to-use, no resale, no repackaging).
- `VERSIONING.md`, `release-checklist.md`, `RELEASE-NOTES-v1.0.0.md`.

### Tested (SOW §8 — all recorded in each skill's `tests/` and the project `qa/`)
- Install (both tools), three-fixture, output/hand-check, trigger, privacy, safety, plain-English,
  cold-start — 8/8 per skill. Privacy scan: 0 findings across the repo.

### Conflict resolutions applied (source kits carry three copy tensions — see project source map §6)
- "Monday 7" always labeled: Backlog Planner uses the Blueprint's **Monday 7 (business
  scoreboard)**; Ops/Data use the **funnel 7 (marketing scoreboard)**; AI OS presents both, labeled.
- Hire verdicts issue **only** from Backlog Planner (green-light rule). Data Engine reports 6–8-week
  persistence as trend context and defers the call.
- **Cost per sold job** is the channel-decision metric everywhere; **CPBI** is the weekly operating
  intermediate, kept distinct and labeled.

### Rollback
- Previous tag: **none** (first release). Roll back a future release by re-pointing each kit page's
  install link to the previous good tag; no files are deleted (`release-checklist.md`, SOW §14).

---

## [Unreleased]

_(empty — 1.0.0 is the current head)_

---

_Format for future entries:_

## [X.Y.Z] — YYYY-MM-DD
### Added / Changed / Fixed
### Rollback
- Previous good tag: vA.B.C
