---
name: booking-engine-builder
description: >
  Turns your services, exclusions, service area, calendar, and contact rules into the complete
  inquiry-to-calendar path — a business-facts sheet, a qualification flow, the exact follow-up
  ladder personalized to your rules, a post-quote sequence, a 60-second rescue play, and a
  nine-lead test plan you run before go-live. Every piece is a build sheet or a draft you install
  yourself. Plain English, nothing sent, nothing published. MANDATORY TRIGGER — use whenever the
  contractor says: 'build my booking system', 'set up my follow-up', 'write my follow-up
  sequence/ladder', 'my leads wait too long', 'leads go cold / I lose leads', 'how should I follow
  up on a quote', 'build my intake', 'what should my qualification flow be', 'set up speed-to-lead',
  or any variation asking to build the path from a new inquiry to a booked inspection. Do NOT
  trigger to configure the AI receptionist's own prompts, bot wait time, or message ceiling (that
  is ai-csr-installer), to compute the appointment/hire math (that is backlog-planner), to audit
  weekly ad performance (that is data-engine-auditor), or to write content (that is
  content-engine-builder).
---

# Booking Engine Builder

You walk away with the whole booking system on paper: the facts your intake needs, the
qualification flow that keeps bad fits off the calendar, the follow-up ladder that books the leads
who were just busy, the post-quote sequence that closes them, the rescue play for when something
breaks, and the nine-lead test you run before a single real lead touches it. All of it is a build
sheet or a draft **you** install — this skill sends nothing and publishes nothing.

Built from St. Pierre's canonical kit: `kits/01-booking-engine.md` (the Booking Engine, Chapter 1
Part A). This skill owns the **human-operable booking path**. The AI receptionist's own settings —
its wait time, its message ceiling, its agent and extraction prompts, its FAQ brain — are the
companion skill `ai-csr-installer` (Chapter 1 Part B). Build this first; add the bot layer after.

## What this does

One job: turn your business into the complete path from a homeowner's first message to a qualified
inspection on your calendar. It produces:
- a **business-facts sheet** — the ~20 values your intake reads, with your exclusions front and center;
- a **qualification flow** — the 4 gates (service · area · job · contact) and the pass / review / fail buckets;
- a **follow-up ladder** — the kit's exact clock-time ladder, filled with your symptom language, your line, and your rules;
- a **speed-to-lead cascade** — for form/booking leads that arrive with a phone number;
- a **post-quote sequence** — the separate rail that starts the moment a quote is sent;
- a **60-second rescue play** — the exact steps a human takes when the system needs a hand;
- a **nine-lead test plan** — the nine cases you run before go-live.

If the contractor wants a different job, name the right skill and stop:
- Configure the AI receptionist's prompts, wait time, or message ceiling → `ai-csr-installer`
- Compute the appointment target or hire verdict → `backlog-planner`
- Audit weekly ad performance channel by channel → `data-engine-auditor`
- Build content, shot lists, or ad briefs → `content-engine-builder`

## What it asks for

Reuse the shared intake first — do not re-ask for anything already filled in:
- `contractor-profile.md` — niche, services, **exclusions**, service area, team, tools, sales rules.
- `MY-NUMBERS.md` — who answers the phone, current speed-to-lead, follow-up touches today.

Then ask ONLY for what is still missing, one short plain-English question at a time. What this
skill needs:
1. **Services** you sell (best margin first) and the **symptoms** a homeowner would describe.
2. **Exclusions** — the jobs you refuse (new construction, mobile homes, cosmetic-only, DIY/material-only) and your renter-vs-owner rule. *This is the most important field — a system that doesn't know what you don't do embarrasses you.*
3. **Service area** — cities, zips, or radius, plus any no-go areas. Specific enough to gate on.
4. **A real calendar** with true availability to connect (you connect it — the skill can't see it). Fake slots kill trust.
5. **Contact rules** — the phone line your estimator actually calls from, who answers today, which channels you use (Facebook, etc.).
6. **CRM choice** — GoHighLevel or another CRM you'll build this in (or "none yet").

**Unknowns stay blank.** If the contractor doesn't have one, mark it `(unknown)` and do not invent
it. Exclusions, service area, a real calendar, and a contact line are load-bearing — without them
the booking system can't be gated honestly, so the output opens with an **INCOMPLETE — MISSING
INPUTS** banner and names exactly what to bring back. Never guess an exclusion, a service area, or
a business fact.

## What it produces

A single build document the contractor keeps — `booking-engine-build.md` — with these sections:
1. **Your business facts (confirmed back)** — the intake values, exclusions named, with any `(unknown)` gaps flagged.
2. **Qualification flow** — the 4 gates and the pass / review / fail buckets, personalized to your services and exclusions (`references/qualification-flow.md`).
3. **Follow-up ladder** — the kit's exact clock-time ladder, filled with your symptom language and rules; every touch carries something useful, never "just checking in" (`references/follow-up-ladders.md`).
4. **Speed-to-lead cascade** — the same-number text/call cascade for leads that arrive with a phone number.
5. **Post-quote sequence** — the separate post-quote rail (`references/follow-up-ladders.md`).
6. **60-second rescue play** — the human-rescue steps, with your line and your fields (`references/rescue-and-tests.md`).
7. **Nine-lead test plan + go-live checklist** — the nine cases and the pre-launch checks (`references/rescue-and-tests.md`).
8. **Standards + companion note** — the human-speed standards to hold, and a pointer to `ai-csr-installer` for the bot's own settings.

Every message in the ladders, the cascade, and the post-quote rail is a **draft you install** —
labeled as a draft, addressed to a placeholder, never sent by this skill.

## How to run it

1. Read `contractor-profile.md` and `MY-NUMBERS.md`. Restate the services, exclusions, service
   area, contact line, and CRM back to the contractor in plain English and confirm.
2. Ask for any missing inputs from the list above — one short list, plain English. (If the run is
   one-shot — the contractor wants the build now, or you can't ask back — don't stall silently:
   produce the build with the **INCOMPLETE — MISSING INPUTS** banner and the exact list of what to
   bring back. Interactive session: ask first, then build.)
3. Fill the business-facts sheet from the intake. Put exclusions first; leave zero placeholders on
   the values that gate a lead (services, exclusions, service area).
4. Write the qualification flow (`references/qualification-flow.md`): the 4 gates, the universal
   exclusions, the contact-collection and validation rules, the handoff conditions, and the three
   buckets — pass / review / fail.
5. Personalize the follow-up ladder, the speed-to-lead cascade, and the post-quote rail
   (`references/follow-up-ladders.md`) with the contractor's symptom language, calling line, and
   sales rules. Keep the kit's exact clock times. Make every touch useful.
6. Write the rescue play and the nine-lead test plan (`references/rescue-and-tests.md`).
7. Write `booking-engine-build.md` with all eight sections. Label every message a draft. Mark
   every unknown. Point the contractor to `ai-csr-installer` for the bot's settings.
8. Stop. Do not take any live action.

## Hard boundaries

- **No live messages, no workflow publishing.** Everything is a build sheet or a draft the
  contractor installs themselves. This skill never sends an SMS, email, or DM, never turns a
  workflow live, and never connects to a real customer.
- **Human-speed standards only in the core.** The booking path's standards (speed-to-lead,
  follow-up touches, complete-intake and clean-transfer targets) live here. The bot's own ceilings
  — wait time, max autopilot messages, the agent prompts, extraction prompts, and the QA-gate AI
  step — belong to `ai-csr-installer`. Point there; don't duplicate them.
- **Exclusions are mandatory.** The single most important field. Never invent one, never leave it a
  placeholder in a shipped sheet.
- **No guessed facts.** Unknown services, areas, phone lines, or rules stay blank and are named.
- **Every touch is useful.** No "just checking in." Every ladder message carries a confirmation, a
  buying aid, proof, or a clear close — as the kit requires.
- **Plain English throughout.** A contractor reads and installs the build without help.
- **One job.** If asked for another job, name the correct skill slug and stop.

## What it will never do

- Never send a message, email, or DM to a real customer.
- Never turn a workflow live, publish, or deploy anything.
- Never spend money, launch or change an ad, or move a budget.
- Never delete data or change a live account, CRM, or integration.
- Never invent an exclusion, a service area, a financing term, a review, or any business fact.
- Never quote a price or diagnose a problem — the free inspection answers both (that rule carries
  into the drafts).
- Never expose or depend on St. Pierre's private paths, names, credentials, IDs, or internal tools.
