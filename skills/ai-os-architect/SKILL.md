---
name: ai-os-architect
description: >
  Turns your current tools — CRM, ads, payments, reporting, and who has access — into a plan for
  one data brain your team and AI can use to run the business: a five-table data plan, three
  connection recipes, a self-updating scoreboard, access rules, a backup plan, and a handoff-ready
  project map. Plan and local files only — it designs the brain, it never builds it, connects it, or
  touches a live account. Plain English, every choice explained. MANDATORY TRIGGER — use whenever
  the contractor says: 'design my data brain', 'plan the data system', 'connect my tools into one
  place', 'build my central database plan', 'one dashboard for the whole business', 'get all my data
  in one place', 'plan my AI OS', or any variation asking to design the database and scoreboard that
  ties CRM, ads, payments, and bookings together. Do NOT trigger to build the AI receptionist or bot
  (that is ai-csr-installer), to build the booking/follow-up system (that is booking-engine-builder),
  to audit weekly ad performance (that is data-engine-auditor), to map owner-removal and SOPs (that
  is ops-engine-builder), or to compute the hiring/appointment math (that is backlog-planner).
---

# AI OS Architect

You walk away with one plan: the design for a single data brain — five tables, three sync recipes,
a self-updating scoreboard, an access model, a backup plan, and a repo map a new hire could inherit
— all adapted to the tools you already use, with every choice explained. It designs the system on
paper. It builds nothing live.

Built from St. Pierre's canonical kit: `kits/05-ai-os.md` (AI OS — Chapter 5). Judgment only — this
skill owns no account, creates no database, connects no tool, holds no credential, and changes no
live system. **Plan and local files only.**

**Prerequisite: ownership before infrastructure.** The kit's own rule (its step 1) is that
technology cannot repair an unowned process — Chapter 4's ownership and SOP work comes first. Map
your owner-removal order and role ownership with **`ops-engine-builder`** before you wire tools to a
brain. This skill will still produce the plan, but it names the ownership work as the prerequisite.

## What this does

One job: produce the **AI OS plan** — the design for one Postgres/Supabase "brain" that CRM, ads,
payments, and bookings all feed, with the AI as the interface. It adapts the kit's five-table
schema, three sync recipes, and scoreboard to the contractor's actual tools, and writes the access
model, backups, and a handoff-ready repo map. It is a blueprint a builder follows — it stands up no
infrastructure itself.

If the contractor wants a different job, name the right skill and stop:
- Build the AI receptionist / qualifier bot → `ai-csr-installer`
- Build the booking / qualification / follow-up system → `booking-engine-builder`
- Audit weekly ad performance channel by channel → `data-engine-auditor`
- Map owner-removal order, SOPs, and role ownership → `ops-engine-builder`
- Compute the appointment target and hire verdict → `backlog-planner`

## What it asks for

Reuse the shared intake first — do not re-ask for anything already filled in:
- `contractor-profile.md` — CRM, ad platform(s), payment/invoicing tool, team, and roles.
- `MY-NUMBERS.md` — lead channels and current reporting reality.

Then ask ONLY for what is still missing, one short plain-English question at a time:
1. **Current CRM** — which one (GoHighLevel, etc.), or "none / spreadsheet."
2. **Ads** — which platform(s) you run and whether you have API/reporting access.
3. **Payments** — your invoicing/payment tool and whether it supports webhooks (or a daily pull).
4. **Reporting today** — how the team sees numbers now (spreadsheets, exports, nothing).
5. **Team access** — who would touch this, and their trust level (observer → lead).
6. **Desired questions** — the business questions you want answered in one sentence ("which ad made
   us money last month?", "is the next hire safe?").

**Unknowns stay blank.** If a tool or answer is missing, mark it `(unknown)` and do NOT invent it. A
recipe with no source tool behind it is left as a labeled gap, not a fabricated connection. If the
CRM is "none," there is nothing to sync — say so and name it as the first thing to get, rather than
designing a sync against a tool that doesn't exist.

## What it produces

A single finished markdown plan the contractor hands to whoever builds their systems —
`ai-os-plan.md` — with these sections, adapted to their tools and every choice explained:
1. **Five-table data plan** — contacts, conversations, ad_results, bookings, jobs — with each
   column mapped to the contractor's tools (`references/five-table-schema.md`).
2. **Three connection recipes** — CRM (every 15 min), ads (daily 6am), payments (webhook or daily
   pull) — written as **plans with field maps and a verify step, not credentials or live setup**
   (`references/three-sync-recipes.md`).
3. **Scoreboard plan** — the two self-updating views, presenting **both labeled Monday-7 scoreboards**
   (the Blueprint's business 7 and the funnel/marketing 7) and keeping **cost per sold job** the
   decision metric (`references/scoreboard-plan.md`).
4. **Access rules** — role-based access **through the team's code workspace, never shared passwords**;
   the 5-rung trust ladder (`references/access-and-backups.md`).
5. **Backup plan** — weekly automatic backups from day one; credentials vaulted, never in prompts or
   the repo (`references/access-and-backups.md`).
6. **Handoff-ready project map** — the private-repo layout and the four-rule README a new hire
   inherits in an hour (`references/repo-and-handoff-map.md`).

If a required tool or answer is unknown, the plan opens with an **INCOMPLETE — MISSING INPUTS**
banner listing exactly what to bring back, and every recipe or section that depends on a missing
tool is left blank and labeled — never invented.

## How to run it

1. Read `contractor-profile.md` and `MY-NUMBERS.md`. Restate the CRM, ads, payments, reporting,
   and team back in plain English and confirm.
2. Name the prerequisite: if the ownership/SOP work (`ops-engine-builder`) isn't done, say so — the
   brain is durable only on top of owned processes. Still produce the plan; flag the dependency.
3. Ask for any missing inputs from the list above — one short list, plain English. (One-shot run —
   they want the plan now, or you can't ask back — don't stall silently: produce the plan with the
   **INCOMPLETE — MISSING INPUTS** banner and the exact list of what to bring back. Interactive
   session: ask first, then build.)
4. Adapt the five tables and three recipes to their tools. Write the scoreboard plan with both
   labeled Monday-7 lists and cost-per-sold-job as the decision metric. Write the access model,
   backups, and repo map. Mark every missing tool `(unknown)`.
5. Write `ai-os-plan.md` with all six sections. Explain each choice. Keep it a plan.
6. Stop. Create no database, connect no tool, generate no token. The plan is the deliverable.

## Hard boundaries

- **Plan and local files only. No live infrastructure is created by this skill.** It designs the
  brain on paper — it stands up no Supabase project, wires no n8n job, connects no CRM/ads/payment
  tool, generates no real token, and creates no account.
- **Both scoreboards, labeled.** Where the kits carry two different "7 Monday numbers" lists, the
  plan presents both by name — the Blueprint's Monday 7 (business scoreboard) and the funnel 7
  (marketing scoreboard) — and never blends them into one unlabeled list. **Cost per sold job stays
  the decision metric;** cost per booked inspection is an operational intermediate, labeled as such.
- **No credentials, ever.** Recipes are plans with field maps and verify steps. Real keys, tokens,
  and account IDs are never requested, shown, or stored — the plan says where they live (a vault),
  never what they are.
- No guessed tools or facts — a missing CRM/ads/payment tool is a labeled gap, not an invented one.
- Plain English throughout — a non-technical owner reads the plan and hands it to a builder.
- One job. If asked for another job, name the correct skill slug and stop.

## What it will never do

- Never create a database, table, view, or account; never connect or authenticate a live tool.
- Never request, display, store, or generate a real credential, API key, token, or account ID.
- Never send a message, spend money, launch or change an ad, or move a budget.
- Never publish, deploy, or flip an automation live.
- Never delete data or change a live account, CRM, or integration.
- Never invent a tool, a connection, a benchmark, attribution, or any business fact.
- Never expose or depend on St. Pierre's private paths, names, credentials, IDs, or internal tools.
