---
name: data-engine-auditor
description: >
  Turns last week's ad report, lead export, and sold-job numbers into one weekly scoreboard: a
  per-creative ledger, a channel comparison ranked by spend with your real cost per sold job, a
  bottleneck map showing where the money leaks, a failure log, and a keep/fix/rotate/pause call on
  every campaign. Plain English, every number shown, and unmatched leads go in an honest
  'unattributed' bucket — never guessed into a channel. MANDATORY TRIGGER — use whenever the
  contractor says: 'audit my ads', 'run my weekly ad review', 'which ads should I keep or kill',
  'what's my cost per sold job by channel', 'where am I losing leads', 'build my weekly ledger',
  'keep fix rotate pause', 'why aren't my ad dollars turning into jobs', or any variation asking to
  grade last week's ad/channel performance. Do NOT trigger to compute the appointment target or make
  the hire decision (that is backlog-planner — this skill defers every hire verdict to it), to write
  content or ad creative (that is content-engine-builder), or to build the booking/follow-up system
  (that is booking-engine-builder).
---

# Data Engine Auditor

You walk away with one weekly scoreboard: a per-creative ledger, a channel comparison ranked by
spend with your real cost per sold job, a map of where the money is leaking, a failure log, and a
keep/fix/rotate/pause call on every campaign — all from your own exports, every number shown so you
can check it by hand.

Built from St. Pierre's canonical kit: `kits/02-data-engine.md` (the Data Engine). Judgment only —
this skill owns no account, sends nothing, spends nothing, and changes no live campaign or budget.

## What this does

One job: turn last week's numbers into decisions. It builds the **six-stage funnel ledger** (one
row per creative per week), computes the **seven formulas** plus your **cost per sold job**, ranks
paid channels **by spend first**, maps the **bottleneck** (where the leak actually is), keeps a
**failure log**, and calls **keep / fix / rotate / pause** on every campaign — each with a
one-sentence reason.

If the contractor wants a different job, name the right skill and stop:
- Compute the appointment target, or decide whether to hire → `backlog-planner` (this skill defers
  every hire verdict there)
- Write content, shot lists, trust videos, or ad copy → `content-engine-builder`
- Build the booking, qualification, and follow-up system → `booking-engine-builder`

## What it asks for

Reuse the shared intake first — do not re-ask for anything already filled in:
- `contractor-profile.md` — niche, service area, channels used, crews/capacity, tools.
- `MY-NUMBERS.md` — average ticket, close rate, lead sources, marketing spend.

Then ask for last week's data (uploads or pasted tables — whatever the contractor has):
1. **Ad report** — spend and results per campaign/creative (from Meta/Google, or however they track).
2. **Lead export** — leads with their source, if tagged. Untagged leads are fine — they go in the
   unattributed bucket.
3. **Booked appointments** — inspections/estimates booked, by source if known.
4. **Sold jobs** — jobs sold, with contract value, by source if known.
5. **Revenue** — total and by channel where the data supports it.
6. **Capacity** — crews and weekly production capacity (context for the bottleneck read).

**Unknowns stay blank, and unmatched leads stay unattributed.** If a required column is missing,
mark it `(unknown)` and produce a clearly-marked incomplete result. If a lead has no readable
source, it goes in the **unattributed** bucket — it is never guessed into a channel to make a table
look complete. If a number is contradictory (e.g. two different spend figures), name the
contradiction and ask them to resolve it — never pick one or blend them yourself.

## What it produces

A single finished markdown scoreboard the contractor keeps — `weekly-audit.md` — with these
sections, every calculation showing its inputs:
1. **Your inputs (confirmed back)** — the tables restated, with the **unattributed bucket** shown
   explicitly and any `(unknown)` gaps named.
2. **Weekly ledger** — one row per creative per week: Spend, Inquiries, Leads, Qualified, Booked,
   Showed, Sold, Revenue, then CPI, CPL, CPQL, CPBI, Show%, Close%, ROAS, and **cost per sold job**
   (see `references/funnel-and-formulas.md`).
3. **Channel comparison — ranked by SPEND FIRST** — highest-spend channel first. The decision column
   is **cost per sold job**; CPBI is shown but labeled an *operational intermediate*, not the
   decision metric (`references/ledger-and-attribution.md`).
4. **Bottleneck map** — where the funnel leaks, ranked by money at stake, with the *real* problem
   named (never "fix the ad" for a booking leak) (`references/bottleneck-map.md`).
5. **Failure log** — this week's failures, each named exactly; three similar = a system problem
   (`references/hire-trend-and-failure-log.md`).
6. **Hire-timing trend (context only)** — the 6–8-week persistence read, reported as trend context
   and **deferred to the Backlog Planner** for the actual hire verdict (green-light rule)
   (`references/hire-trend-and-failure-log.md`).
7. **Friday calls** — keep / fix / rotate / pause on every campaign, one-sentence reason each
   (`references/friday-review.md`).

If any required input is unknown, the scoreboard opens with an **INCOMPLETE — MISSING INPUTS**
banner listing exactly what to bring back, and every section that depends on a missing number is
left blank and labeled — never estimated, never back-filled with a benchmark.

## How to run it

1. Read `contractor-profile.md` and `MY-NUMBERS.md`. Restate the numbers back and confirm.
2. Take last week's data (uploaded or pasted). Restate the tables. Put every unmatched lead in the
   **unattributed** bucket out loud. (One-shot run — they want it now, or you can't ask back — don't
   stall silently: produce the scoreboard with the **INCOMPLETE** banner and the exact list of
   what's missing. Interactive session: ask first, then build.)
3. Build the ledger and compute every formula exactly as `references/funnel-and-formulas.md` shows
   it. Show the arithmetic.
4. Rank paid channels **by spend, highest first**. Report **cost per sold job** as the decision
   metric; show CPBI but label it operational.
5. Read the bottleneck (`references/bottleneck-map.md`) and rank leaks by money at stake.
6. Write the failure log. Report the hire-timing trend as context and **defer the hire verdict to
   the Backlog Planner by name** — do not issue a hire call here.
7. Call keep / fix / rotate / pause on every campaign (`references/friday-review.md`), one reason each.
8. Write `weekly-audit.md` with all seven sections. Show every calculation. Mark every unknown.
9. Stop. Do not pause, launch, or change any live campaign or budget.

## Hard boundaries

- **Rank paid performance by spend first.** The channel comparison is ordered by spend, highest
  first — the biggest bets get read first, every time.
- **Never invent attribution.** A lead with no readable source goes in the **unattributed** bucket.
  It is never assigned to a channel by guess, ratio, or "probably." An honest unattributed bucket
  beats a fabricated split.
- **Cost per SOLD job is the decision metric.** Channels are judged by cost per sold job. **CPBI
  (cost per booked inspection)** is the kit's weekly headline and is shown, but it is an
  *operational intermediate* here — labeled as such, never the number a fund/cut decision rests on.
- **Hire verdicts defer to the Backlog Planner.** This skill reports 6–8-week persistence as trend
  context and names the Backlog Planner as the owner of the hire decision (its green-light rule:
  Demand + Profit + Capacity). It never prints "safe to hire" itself.
- No guessed numbers — unknowns stay blank and are labeled. Benchmarks are quoted from the Data
  Engine kit only, labeled as published ranges, never presented as the contractor's own result.
- Drafts and local files only. No sending, spending, pausing, launching, or live-account changes.
- Plain English throughout — a contractor completes the intake and reads the result without help.
- One job. If asked for another job, name the correct skill slug and stop.

## What it will never do

- Never send a message, email, or DM to a real customer.
- Never spend money, pause, launch, or change an ad, or move a budget.
- Never publish, deploy, or flip a workflow live.
- Never delete data or change a live account, CRM, or integration.
- Never invent attribution, benchmarks, reviews, or business facts.
- Never issue a hire verdict — that belongs to the Backlog Planner.
- Never expose or depend on St. Pierre's private paths, names, credentials, IDs, or internal tools.
