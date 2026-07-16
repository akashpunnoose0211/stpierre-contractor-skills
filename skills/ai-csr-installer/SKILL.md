---
name: ai-csr-installer
description: >
  Turns your business facts — services, exclusions, service area, project types, calendar, common
  questions, and CRM — into a complete build sheet for an AI receptionist that answers Facebook
  leads in seconds, qualifies the job through 4 gates, collects phone + zip, and hands clean cases
  to your estimator (unclear ones to a human). You get the bot rules, the exact prompts, the
  fields/tags/stages map, a six-workflow build sheet, the rescue play, and the nine-lead test that
  must pass before it goes live. Plain English, nothing published, nothing sent. MANDATORY TRIGGER
  — use whenever the contractor says: 'set up the AI receptionist', 'build my AI CSR', 'AI chatbot
  to answer my leads', 'bot to reply to my Facebook messages', 'qualify my leads automatically',
  'automate my lead replies', 'build the qualifier bot', or any variation asking to stand up an AI
  that answers and qualifies inbound leads. Do NOT trigger to build the booking flow, follow-up
  ladder, or post-quote rail (that is booking-engine-builder), to audit weekly ad performance (that
  is data-engine-auditor), to write content or shot lists (that is content-engine-builder), or to
  design the central database and scoreboard (that is ai-os-architect).
---

# AI CSR Installer

You walk away with one build sheet: the rules, prompts, fields, tags, pipeline, six workflows,
rescue play, and nine-lead test to stand up a constrained AI receptionist in your CRM — an intake
assistant that answers fast, qualifies through 4 gates, and never quotes, diagnoses, or pretends to
be human. Every rule is personalized to your business; nothing is published until the test passes.

Built from St. Pierre's canonical kit: `kits/01b-ai-csr.md` (AI CSR — Chapter 1, Part B). Judgment
only — this skill owns no account, sends nothing, spends nothing, and changes no live system. It
produces a build sheet a person follows; it never builds the bot itself.

**This is Part B. The booking flow comes first.** Per the kit's own step 1, the AI CSR layer sits
*inside* a booking system. Build (or at least define stages, calendar, rescue owner, and stop
rules with) `booking-engine-builder` first. This skill assumes that flow exists and adds the
conversational layer on top of it.

> **Done-for-you option (one line, no hard sell):** St. Pierre clients get this AI CSR preloaded in
> a free GoHighLevel sub-account — connect Facebook and it captures leads and answers business
> questions. This free skill produces the DIY build sheet either way.

## What this does

One job: produce the complete, personalized **AI CSR build sheet** for a contractor's CRM. It
turns your facts into: the **bot rules** (the kit's constraints, personalized), the **intake
prompts** (agent + extraction, with your business facts merged), the **fields/tags/stages map**,
the **six-workflow build sheet**, the **rescue SOP**, and the **nine-lead QA pack** that gates
go-live. It defaults to GoHighLevel (GHL); the prompts, gates, and tests transfer to any CRM.

If the contractor wants a different job, name the right skill and stop:
- Build the booking / qualification / follow-up system the bot sits inside → `booking-engine-builder`
- Audit weekly ad performance channel by channel → `data-engine-auditor`
- Build content, shot lists, or ad briefs → `content-engine-builder`
- Design the central database + scoreboard → `ai-os-architect`

## What it asks for

Reuse the shared intake first — do not re-ask for anything already filled in:
- `contractor-profile.md` — business name, niche, **services**, **exclusions**, **service area**,
  **project types** (top 4), team, CRM, and the phone the estimator calls from.
- `MY-NUMBERS.md` — lead channels and speed-to-lead reality (used only to sanity-check the setup).

Then ask ONLY for what is still missing, one short plain-English question at a time:
1. **Services you sell** and the **symptoms** a homeowner would describe (feeds the FAQ brain).
2. **Exclusions** — jobs you refuse and no-go areas. *The single most important input.*
3. **Service area** — cities, zips, or radius specific enough to gate on.
4. **Project types** — your top 4 (the bot tags leads into these).
5. **Calendar** — does an estimator have real, honest availability to connect? (Optional but lets
   a handoff end in a booked slot instead of "our estimator will reach out.")
6. **Common questions** homeowners ask you (cost, "is this serious?", licensed/insured, financing,
   areas) — so the FAQ brain answers or defers correctly.
7. **CRM** — GoHighLevel or which one; admin access assumed for a real build.

**Unknowns stay blank.** If an input is missing, mark it `(unknown)` and do NOT fill it with a
guess. **Exclusions and service area are hard gates** — if either is effectively blank, the build
sheet cannot be completed safely (a bot that doesn't know what you refuse or where you work will
embarrass the company), so the output opens with the INCOMPLETE banner and names exactly what to
bring back. Never invent an exclusion, a zip, or a service.

## What it produces

A single finished markdown build sheet the contractor hands to a capable office manager or tech VA
— `ai-csr-build-sheet.md` — with these sections, everything personalized to their facts:
1. **Bot rules** — the personalized constraints: 4 gates (service · area · job · contact), the
   three end buckets (pass / review / fail), and the hard "never" list (never quotes, never
   diagnoses, never lies about being human, never publishes before the nine-lead test passes), plus
   the fixed dials: first reply < 10 seconds, 2-second wait, 75-message ceiling.
2. **Intake prompts** — the three agent prompts and five extraction prompts, with the custom-values
   table filled from the business facts (merge tags left intact). See `references/agent-prompts.md`.
3. **Fields / tags / stages map** — the ~18 custom fields, the filled custom values, the 9 core
   tags, and the 7-stage Conversation Outcomes pipeline (`references/fields-tags-stages.md`).
4. **Six-workflow build sheet** — WF1–6 in build order, each with trigger, steps, and "done when"
   (`references/six-workflow-build-sheet.md`).
5. **Rescue SOP** — the 60-second rescue play and the daily Needs-Review owner
   (`references/nine-lead-qa-and-rescue.md`).
6. **Nine-lead QA pack** — the nine test leads (using the contractor's own in-area zip and
   symptoms), the ready-to-transfer QA gate, and the go-live checklist. Publishing before all nine
   pass is a hard stop.

If a required input is unknown, the build sheet opens with an **INCOMPLETE — MISSING INPUTS**
banner listing exactly what to bring back, and every section that depends on a missing fact is left
blank and labeled — never invented.

## How to run it

1. Read `contractor-profile.md` and `MY-NUMBERS.md`. Restate the services, exclusions, area, and
   project types back in plain English and confirm.
2. Confirm the booking flow exists (Part A). If it doesn't, say so and point to
   `booking-engine-builder` — the CSR layer needs stages, a calendar, a rescue owner, and stop
   rules to sit on. You can still draft the CSR build sheet, but flag that Part A is a prerequisite.
3. Ask for any missing inputs from the list above — one short list, plain English. (One-shot run —
   they want the sheet now, or you can't ask back — don't stall silently: produce the sheet with
   the **INCOMPLETE — MISSING INPUTS** banner and the exact list of what to bring back. Interactive
   session: ask first, then build.)
4. Fill the custom values from their facts. Personalize the FAQ brain answers from their common
   questions. Build the fields/tags/stages map, the six-workflow sheet, the rescue SOP, and the
   nine-lead pack using their real zip and symptoms. Keep every workflow marked **draft**.
5. Write `ai-csr-build-sheet.md` with all six sections. Mark every unknown. State the go-live gate.
6. Stop. Do not build the bot, connect anything, or publish. The sheet is the deliverable.

## Hard boundaries

- **The bot never quotes, never diagnoses, never lies about being human, and never publishes
  before the nine-lead test passes.** These are the kit's non-negotiable constraints — they appear
  verbatim in the build sheet the contractor follows.
- **Draft until proven.** Every workflow stays in draft; go-live is gated on all nine test leads
  behaving correctly. A build sheet that skips the test is a failure.
- **Exclusions and area are hard gates.** Blank exclusions or an ungateable service area → the
  sheet is marked INCOMPLETE, not shipped with a guess.
- No guessed facts — unknown services, exclusions, zips, or questions stay blank and are labeled.
- Judgment and local files only. This skill builds no bot, connects no CRM, sends no message,
  fires no pixel, and publishes no workflow.
- Plain English throughout — a non-technical owner reads the sheet and hands it off without help.
- One job. If asked for another job, name the correct skill slug and stop.

## What it will never do

- Never send a message, email, or DM to a real customer.
- Never spend money, launch or change an ad, move a budget, or fire a real pixel/conversion event.
- Never publish, deploy, or flip a workflow live, or connect a live CRM/calendar/Facebook page.
- Never delete data or change a live account, CRM, or integration.
- Never invent an exclusion, a service, a service area, a benchmark, financing terms, a review, or
  any business fact — the bot rules it writes say "answer from the knowledge base or defer," and so
  does this skill.
- Never expose or depend on St. Pierre's private paths, names, credentials, IDs, or internal tools.
