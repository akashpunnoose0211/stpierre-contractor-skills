# St. Pierre Contractor Skill Library

Seven free, installable AI skills that turn St. Pierre's contractor growth kits into tools you can
run in **Claude** or **Codex**. Each one asks for a few plain-English inputs and hands back a
finished plan, spreadsheet, checklist, or report — no account access, no sending, no spending.

> Built for home-service contractors — foundation, waterproofing, crawl space, concrete leveling,
> window replacement, septic, and similar trades. Free to install and use in your own business.
> No resale — see `LICENSE.md`.

---

## Start here: fill the shared intake once

Every skill reads two shared files so you never re-type your business details:

1. `shared-intake/contractor-profile.md` — your business, niche, services, exclusions, service
   area, team, capacity, tools, and sales rules.
2. `shared-intake/MY-NUMBERS.md` — your revenue goal, average ticket, close rate, and current
   funnel numbers.

Fill what you know. **Leave blanks blank** — a skill will ask, or clearly mark a partial result.
Nothing here ever guesses a number for you.

## Which skill to use first (install order)

Build in this order — each one sets up the next:

| # | Skill | What it gives you | Folder |
|---|-------|-------------------|--------|
| 1 | **Backlog Planner** | Your Next-Hire Number, cost-per-sold-job view, hiring verdict, 7 Monday numbers, 90-day plan | `skills/backlog-planner/` |
| 2 | **Booking Engine Builder** | The full inquiry→calendar path: fast reply, intake, follow-up ladder, rescue, 9-lead test plan | `skills/booking-engine-builder/` |
| 3 | **AI CSR Installer** | The AI receptionist build sheet: gates, prompts, tags/fields/stages, 6 workflows, QA pack | `skills/ai-csr-installer/` |
| 4 | **Data Engine Auditor** | Weekly ledger, channel comparison, bottleneck map, hire math, Friday keep/fix/rotate/pause | `skills/data-engine-auditor/` |
| 5 | **Content Engine Builder** | Symptom bank, fear map, monthly shot list, 5 trust videos, ad brief, fake-lead checklist | `skills/content-engine-builder/` |
| 6 | **Ops Engine Builder** | Owner-removal order, SOP capture list, role ownership map, access plan, automation-readiness | `skills/ops-engine-builder/` |
| 7 | **AI OS Architect** | 5-table data plan, 3 sync recipes, scoreboard plan, access rules, backup plan, project map | `skills/ai-os-architect/` |

**New here? Start with Backlog Planner.** It tells you the one number everything else is aimed at.

## Install (both tools)

Every link below is **pinned to the `v1.0.0` release tag** so an update can be rolled back to a
previous tag without breaking your install. Base URL:

```
https://github.com/akashpunnoose0211/stpierre-contractor-skills/tree/v1.0.0/skills/<skill-slug>
```

**Quickest — hand the link to your AI tool.** Paste this into Claude or Codex (swap the slug):

```
Save this as a skill: https://github.com/akashpunnoose0211/stpierre-contractor-skills/tree/v1.0.0/skills/backlog-planner
```

Per-skill install links (tag-pinned):

| Skill | Install link (v1.0.0) |
|-------|-----------------------|
| Backlog Planner | `…/tree/v1.0.0/skills/backlog-planner` |
| Booking Engine Builder | `…/tree/v1.0.0/skills/booking-engine-builder` |
| AI CSR Installer | `…/tree/v1.0.0/skills/ai-csr-installer` |
| Data Engine Auditor | `…/tree/v1.0.0/skills/data-engine-auditor` |
| Content Engine Builder | `…/tree/v1.0.0/skills/content-engine-builder` |
| Ops Engine Builder | `…/tree/v1.0.0/skills/ops-engine-builder` |
| AI OS Architect | `…/tree/v1.0.0/skills/ai-os-architect` |

**Or copy the folder manually:**

**Claude Code**
- One project: copy a skill folder into `your-project/.claude/skills/<skill-slug>/`
- Everywhere: copy it into `~/.claude/skills/<skill-slug>/`
- Also copy `shared-intake/` somewhere you can point the skill at (or into your project root).

**Codex**
- Copy a skill folder into `.agents/skills/<skill-slug>/`
- Add a pointer line for it to your `AGENTS.md`
- Keep `shared-intake/` in your project so the skill can read it.

Each skill's own `README.md` has the exact steps, a sample first prompt, inputs, outputs, and how
to uninstall. Skills are self-contained — install one or all seven.

## What these skills will never do

- Never send a message, email, or DM to a real customer.
- Never spend money, launch or change an ad, or move a budget.
- Never publish, deploy, or flip a workflow live.
- Never delete data or change a live account, CRM, or integration.
- Never invent numbers, attribution, reviews, or business facts.

Free skills stop at **drafts and plans**. When you're ready to connect live data and run these as
daily/weekly habits, that's the paid Contractor Growth OS — set up with you during onboarding.

## Contents

```
stpierre-contractor-skills/
├── README.md              ← you are here
├── LICENSE.md             ← free to use, no resale
├── CHANGELOG.md
├── release-checklist.md
├── shared-intake/
│   ├── contractor-profile.md
│   └── MY-NUMBERS.md
└── skills/
    ├── backlog-planner/
    ├── booking-engine-builder/
    ├── ai-csr-installer/
    ├── data-engine-auditor/
    ├── content-engine-builder/
    ├── ops-engine-builder/
    └── ai-os-architect/
```

_St. Pierre Digital · Contractor Skill Library · versioned releases — see `CHANGELOG.md`._
