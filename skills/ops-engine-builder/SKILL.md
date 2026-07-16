---
name: ops-engine-builder
description: >
  Turns the roles the owner still performs, the repeat work, the team, and the tools into an
  Owner-Exit plan: the order to remove the owner (truck → back office → sales last), an SOP capture
  list, a role ownership map (one owner, one backup, one written rule, one number, one exception
  path per recurring result), an access plan with the trust ladder, and an automation-readiness
  checklist that refuses to automate a step until a person owns and proves it. Plain English,
  nothing automated, nothing connected. MANDATORY TRIGGER — use whenever the owner says: 'get me out
  of daily operations', 'the business can't run without me', 'map my owner exit', 'who should own
  what', 'build my SOPs / turn my work into SOPs', 'I'm the bottleneck', 'what should I delegate
  first', 'are we ready to automate this', 'set up team access / roles', or any variation asking how
  to hand off the work and run without the owner. Do NOT trigger to build the shared database, the
  sync pipes, the schema, or the RLS/read-only-key lockdown (that is ai-os-architect), to compute
  the hire verdict (that is backlog-planner), or to build the booking/follow-up system (that is
  booking-engine-builder).
---

# Ops Engine Builder

You walk away with the operating plan that gets you — the owner — out of daily operations in the
right order: what to hand off first, which work to turn into an SOP while you still do it, who owns
each recurring result, how team access is granted safely, and the one rule that decides when a step
is finally ready to automate. All of it is a plan and a set of sheets. This skill automates nothing,
connects nothing, and grants no access.

Built from St. Pierre's canonical kit: `kits/04-ops-engine.md` (the Ops Engine, Chapter 4). This
skill owns the **people-and-process operating layer**. The technical build underneath it — the
shared database (the "brain"), the three sync pipes, the schema, the scoreboard *views*, and the
read-only-key / row-level-security lockdown — is the companion skill `ai-os-architect` (Chapter 5).
Build the ownership first; the database stores what owned, proven work produces.

## What this does

One job: sequence the Owner Exit and name who owns what before anything is automated. It produces:
- an **owner-removal order** — truck first, back office second, sales last, with your roles mapped in;
- an **SOP capture list** — which roles to record-while-you-do-them, in exit order;
- a **role ownership map** — for each recurring result: one owner, one backup, one written rule, one number, one exception path;
- an **access plan** — own logins (never shared identity), access by role, and the trust ladder (0 Observer → 4 Lead);
- an **automation-readiness checklist** — each step scored against the order-is-law rule; ready vs. blocked, and why.

If the owner wants a different job, name the right skill and stop:
- Build the shared database, sync pipes, schema, scoreboard views, or RLS lockdown → `ai-os-architect`
- Compute the appointment target or hire verdict → `backlog-planner`
- Build the booking/qualification/follow-up system → `booking-engine-builder`

## What it asks for

Reuse the shared intake first — do not re-ask for anything already filled in:
- `contractor-profile.md` — team & capacity (who answers the phone, estimators, crews, **roles the owner still personally performs**), tools, sales rules.
- `MY-NUMBERS.md` — who answers the phone today.

Then ask ONLY for what is still missing, one short plain-English question at a time. What this
skill needs:
1. **Roles the owner still personally performs** — quoting, pricing, scheduling, dispatch, answering, collections, the books.
2. **Repeat work** — the results that happen every week and could belong to someone.
3. **The team** — who exists, and who *could* own each role (names or seats). If there's no one to hand a role to, that stays `(unknown)` — don't invent a person.
4. **Tools** — CRM, ad platform, payment processor, and who touches each today.
5. **Current handoffs** — where work passes between people now, and where it breaks.

**Unknowns stay unknown.** If the owner can't name a future owner or a backup for a role, mark it
`(unknown)` and do not invent a team member. If there is no one to hand a role to, the map says so
and the plan's first move becomes "name a first operator." A confident ownership map built on
imagined people is a failure — surface the gap. When the team or roles are missing entirely, the
output opens with an **INCOMPLETE — MISSING INPUTS** banner.

## What it produces

A single plan the owner keeps — `ops-engine-plan.md` — with these sections:
1. **Your operation today (confirmed back)** — roles the owner performs, repeat work, team, tools, current handoffs, with any `(unknown)` gaps named.
2. **Owner-removal order** — the exit sequence (truck → back office → sales last), your roles slotted into each layer (`references/owner-removal-order.md`).
3. **SOP capture list** — which roles to record first, in exit order, and the record-while-you-do-it method (`references/sop-capture.md`).
4. **Role ownership map** — the table: recurring result · owner · backup · written rule · the one number · exception path (`references/role-ownership-map.md`).
5. **Access plan** — own logins, access by role, and each person placed on the trust ladder (`references/access-and-trust-ladder.md`).
6. **Automation-readiness checklist** — each step scored against the order-is-law rule; what's ready, what's blocked, and the deferral of the database build to `ai-os-architect` (`references/automation-readiness.md`).
7. **The one thing to do first** — the single highest-leverage handoff to start this week.

The scoreboard the owner reads instead of living in every inbox is **the Ops funnel 7 (marketing
scoreboard)**: spend · inquiries · leads · qualified · booked · cost per lead · cost per qualified.
It is labeled as such and is **distinct** from the Blueprint's Monday 7 (business scoreboard), which
belongs to `backlog-planner`. Never blend the two. The *live view* that computes it is built by
`ai-os-architect`.

## How to run it

1. Read `contractor-profile.md` (Team & capacity, Tools, Sales rules) and `MY-NUMBERS.md`. Restate
   the roles the owner performs, the team, and the tools back in plain English and confirm.
2. Ask for any missing inputs from the list above — one short list, plain English. (One-shot run
   with missing team/roles → produce the plan with the **INCOMPLETE — MISSING INPUTS** banner and
   the exact list of what to bring back. Interactive session: ask first, then build.)
3. Write the owner-removal order (`references/owner-removal-order.md`): slot each role the owner
   performs into truck / back office / sales, and state why sales exits last.
4. Write the SOP capture list (`references/sop-capture.md`): the roles to record first, in exit
   order, and the "done when a new person completes it without asking you" bar.
5. Build the role ownership map (`references/role-ownership-map.md`): one owner, one backup, one
   written rule, one number, one exception path per recurring result. Mark every unnamed owner or
   backup `(unknown)` — never invent a person.
6. Write the access plan (`references/access-and-trust-ladder.md`): own logins, access by role,
   trust-ladder placement.
7. Write the automation-readiness checklist (`references/automation-readiness.md`): score each step
   against the order-is-law rule; name what's blocked and by what. Defer the database build to
   `ai-os-architect`.
8. Write `ops-engine-plan.md` with all seven sections, then name the one thing to do first. Stop.
   Take no live action.

## Hard boundaries

- **The order is law: clear owner → written rule → clean data → automation.** This skill **does not
  automate a step until a person owns it and a backup can prove it.** Automating unowned or unclear
  work only makes the confusion faster. Every "ready to automate" verdict names the owner and the
  written rule that earned it.
- **The database build is deferred.** The 5-table schema, the three sync pipes, the scoreboard
  *views*, the RLS/read-only-key lockdown, and the backups are `ai-os-architect`'s job. This skill
  names them as the next step and does not build them.
- **The funnel 7 is labeled.** Always "the Ops funnel 7 (marketing scoreboard)" — never blended with
  the Blueprint's Monday 7 (business scoreboard).
- **No invented people or facts.** Unnamed owners and backups stay `(unknown)`.
- **No live actions.** No access is granted, no login created, no automation switched on, no tool
  connected. Plans and sheets only.
- **Plain English throughout.** An owner reads the plan and acts on it without software terms.
- **One job.** If asked for another job, name the correct skill slug and stop.

## What it will never do

- Never create a login, grant access, or change a permission on any tool or account.
- Never turn on an automation, connect a tool, or build a database, pipe, or view.
- Never send a message, spend money, publish, or change a live account.
- Never delete data.
- Never invent a team member, a backup, an owner, or any business fact.
- Never expose or depend on St. Pierre's private paths, names, credentials, IDs, or internal tools.
