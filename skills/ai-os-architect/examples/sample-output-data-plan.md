# AI OS Plan — Ridgeline Foundation Repair (SAMPLE)

> Produced by the AI OS Architect skill from `sample-ai-os-intake.md`. This is a **plan** a builder
> follows — it stands up no database, connects no tool, and holds no credential. Every choice is
> explained so a non-technical owner can hand it off.

**Prerequisite (Chapter 4):** ownership + SOP work is done (ops-engine-builder). The brain is
durable because the processes under it are owned. Build order: schema → CRM → ads → payments →
scoreboard → repo → questions → access → backups.

## 1. Five-table data plan (adapted to Ridgeline's tools)

One Postgres database on Supabase, five tables: `contacts`, `conversations`, `ad_results`,
`bookings`, `jobs`. Adaptations:
- `contacts.crm_id` ← GoHighLevel contact ID (upsert key).
- `jobs.service_line` ← foundation repair · basement waterproofing · crawl space encapsulation ·
  concrete leveling.
- `ad_results` fed from Meta + Google LSA (columns unchanged; the recipe differs per platform).

Full starter schema: `references/five-table-schema.md`. Don't over-design — five tables are enough;
grow as real data arrives.

## 2. Three connection recipes (plans, not credentials)

| Recipe | Source | Trigger | Verify |
|---|---|---|---|
| 1 · CRM → `contacts` | GoHighLevel | every 15 min | change a test contact → row updates in 15 min |
| 2 · Ads → `ad_results` | Meta + Google LSA | daily 6am | yesterday's spend matches Ads Manager to the cent |
| 3 · Payments → `jobs` | Stripe webhook | on payment/invoice | test invoice appears as a job row, right amount, right contact |

Each stores a **watermark** ("last successful sync"). Add a small `contact_events` table before
wiring Recipe 1's tag-change log. Credentials go into the builder's **vault** — never into this
plan, prompts, or the repo. The office manager supplies the CRM key; the ads VA supplies the ads
credential; nobody shares a login.

## 3. Scoreboard plan — both Monday-7 lists, labeled

Two self-updating views: `weekly_funnel` (per creative/week: spend, inquiries, leads, qualified,
booked + cost-per math) and `monday_numbers` (the weekly roll-up).

- **The Blueprint's Monday 7 (business scoreboard):** qualified inspections booked · inspections
  completed (show rate) · sold jobs + close rate · avg ticket vs last 4 weeks · weeks of backlog ·
  crew capacity vs sold work · **cost per sold job by channel.** (Sourced from `bookings` + `jobs`.)
- **The funnel 7 (marketing scoreboard) = `monday_numbers`:** spend · inquiries · leads · qualified
  · booked · cost/lead · cost/qualified.

These are two different seven-number lists — presented separately, never blended. **Decision metric:
cost per SOLD job.** Cost per booked inspection / cost per lead / cost per qualified are operational
intermediates, labeled as such — not the channel-funding metric.

## 4. Access rules

Through the team's code workspace, never shared passwords. Roles: office manager → CRM + brain; ads
VA → ads + brain **read**; nobody gets Stripe "just in case." Trust ladder: the outside builder
starts at **Sandbox (1)** against test data, earns **Scoped (3)** for one reversible surface at a
time. Service tokens are for automations, not humans. Work through tickets with a rollback line each.

## 5. Backup plan

Supabase weekly automatic backup **on day one.** Credentials in one vault — never in prompts, the
repo, or screenshots. **Engine owner: the owner** (name in the README). A system nobody owns rots in
a quarter.

## 6. Handoff-ready project map

Private GitHub repo: `README.md` (the 4 rules) · `/sql` · `/recipes` · `/prompts` · `/dashboards` ·
`/docs`. The four README rules: source of truth · reversible writes · test on yourself · one owner.
A new hire connects their AI tool to the repo and inherits the OS in an hour.

**Desired questions → which table answers them:**
- "Most sold-job revenue by creative last month" → `ad_results` × `jobs`.
- "Cost per sold job by channel" → `ad_results` (spend) × `jobs` (sold) — the decision metric.
- "Booked inspections this week from the crack-over-door video" → `bookings` × `contacts.utm_content`.
- "On pace for the next hire?" → trailing-8-week booked from `bookings` as **trend context**; the
  hire **verdict** defers to `backlog-planner` (Blueprint green-light rule).

---
_This plan takes no live action. It creates no database, connects no tool, generates no token, and
changes no account. A builder follows it — testing each recipe on test data first, live only after
each verify step passes._
