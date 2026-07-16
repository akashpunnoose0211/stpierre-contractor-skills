---
name: backlog-planner
description: >
  Turns your real numbers — revenue goal, average job size, close rate, appointments, capacity,
  and spend — into your monthly appointment target, a cost-per-sold-job view, a hire-or-wait
  verdict, your Monday scoreboard, and a 90-day plan you can keep. Plain English, every number
  shown so you can check it by hand. MANDATORY TRIGGER — use whenever the contractor says:
  'how many appointments do I need', 'what's my number', 'run my backlog numbers', 'can I afford
  to hire', 'is it safe to hire', 'do I need another crew/estimator', 'build my 90-day plan',
  'what are my numbers', 'how many jobs do I need to hit my goal', or any variation asking for
  their hiring math, appointment target, or growth plan. Do NOT trigger to build the booking
  workflow or follow-up ladder (that is booking-engine-builder), to audit weekly ad performance
  (that is data-engine-auditor), or to write content (that is content-engine-builder).
---

# Backlog Planner

You walk away with one page: the number of qualified appointments you need every month, whether
it is safe to make your next hire, and a 90-day plan to get the backlog healthy — all from your
own numbers, with every calculation shown so you can check it on a napkin.

Built from St. Pierre's canonical kit: `kits/00-backlog-blueprint.md` (the Blueprint). Judgment
only — this skill owns no account, sends nothing, spends nothing, and changes no live system.

## What this does

One job: turn your revenue goal into a hiring and appointment plan. It computes your **Next-Hire
Number** (qualified inspections per month), shows your **cost per sold job**, gives a **hire /
fix-first verdict** using the Blueprint's green-light rule, lays out the **Blueprint's Monday 7**
scoreboard, and writes a **90-day plan** naming the one constraint to fix first.

If the contractor wants a different job, name the right skill and stop:
- Build the booking/qualification/follow-up system → `booking-engine-builder`
- Audit weekly ad performance channel by channel → `data-engine-auditor`
- Build content, shot lists, or ad briefs → `content-engine-builder`

## What it asks for

Reuse the shared intake first — do not re-ask for anything already filled in:
- `contractor-profile.md` — niche, services, service area, team, capacity, sales rules.
- `MY-NUMBERS.md` — revenue goal, average ticket, close rate, appointments booked, backlog weeks,
  crew capacity, marketing spend, lead-source mix.

Then ask ONLY for what is still missing, one short plain-English question at a time. The numbers
this skill needs:
1. Monthly revenue goal ($)
2. Average ticket — a typical sold job's dollar size ($)
3. Close rate — sold jobs ÷ inspections you actually ran (%)
4. Qualified inspections booked per month right now (#)
5. Weeks of sold backlog on the board right now (#)
6. Crew count and each crew's weekly production capacity ($)
7. Marketing spend per month ($) and roughly where leads come from

**Unknowns stay blank.** If the contractor doesn't have a number, mark it `(unknown)` and do NOT
compute anything that depends on it. Never fill a blank with a benchmark, average, or guess. If a
number is contradictory (e.g. two different average tickets), name the contradiction and ask them
to resolve it — do not pick one or blend them yourself.

## What it produces

A single finished markdown plan the contractor keeps — `backlog-plan.md` — with these sections,
every calculation showing its inputs:
1. **Your numbers** — confirmed back, with any `(unknown)` gaps named.
2. **Monthly appointment target** — the Next-Hire Number, with the full math (see
   `references/blueprint-math.md`).
3. **Cost per sold job** — blended, and the channel view if the data supports it; compared to the
   Blueprint's published ranges (`references/channel-benchmarks.md`).
4. **Hire or fix first** — the green-light rule checked leg by leg (Demand, Profit, Capacity),
   with the failing/unconfirmed legs named (`references/hiring-triggers.md`).
5. **The Blueprint's Monday 7 (business scoreboard)** — labeled as such, filled from the numbers.
6. **90-day plan** — monthly targets, the backlog build to 3–6 weeks, and the ONE constraint to
   fix first.

If any required input is unknown, the plan opens with an **INCOMPLETE — MISSING INPUTS** banner
listing exactly what to bring back, and every section that depends on a missing number is left
blank and labeled — never estimated.

## How to run it

1. Read `contractor-profile.md` and `MY-NUMBERS.md`. Restate the numbers back to the contractor
   in plain English and confirm.
2. Ask for any missing inputs from the list above — one short list, plain English. (If the run is
   one-shot — the contractor wants the plan now, or you can't ask back — don't stall silently:
   produce the plan with the **INCOMPLETE — MISSING INPUTS** banner and the exact list of what to
   bring back. Interactive session: ask first, then build.)
3. Do the math exactly as `references/blueprint-math.md` shows it:
   - Jobs needed / month = revenue goal ÷ average ticket (round up — you must cover the goal).
   - Next-Hire Number = jobs needed ÷ close rate (round up — you can't book a fraction).
   - Compare booked appointments to the target; compare backlog to the 3–6 week healthy range.
4. Run the green-light rule (`references/hiring-triggers.md`): Demand held 4 straight weeks +
   Profit + Capacity. Check each leg; if a leg's data is missing, mark it unconfirmed and say so.
5. Write `backlog-plan.md` with all six sections. Show every calculation. Mark every unknown.
6. Stop. Do not take any live action.

## Hard boundaries

- **No guessed numbers.** Unknown inputs stay blank and are named as missing. A confident,
  fully-populated plan built on missing or contradictory data is a failure — surface the gap.
- Every calculation is shown with its inputs so the contractor can hand-check it.
- Benchmarks are only ever quoted from the Blueprint's tables, labeled as published ranges, never
  presented as the contractor's own number.
- Drafts and local files only. No sending, spending, publishing, deleting, or live-account changes.
- Plain English throughout — a contractor completes the intake and reads the result without help.
- One job. If asked for another job, name the correct skill slug and stop.

## What it will never do

- Never send a message, email, or DM to a real customer.
- Never spend money, launch or change an ad, or move a budget.
- Never publish, deploy, or flip a workflow live.
- Never delete data or change a live account, CRM, or integration.
- Never invent benchmarks, attribution, reviews, or business facts.
- Never expose or depend on St. Pierre's private paths, names, credentials, IDs, or internal tools.
