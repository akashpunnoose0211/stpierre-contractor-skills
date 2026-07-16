# The automation-readiness checklist — the order is law

Source: `kits/04-ops-engine.md` (the Ops Engine), section "Before you start" (the order rule),
"Build step 12 (Only NOW build automations)," the "Weekly rhythm," and the "Automating first" /
"Automating unowned work" mistakes. This file is how the skill builds the **automation-readiness
checklist** output — and it is the skill's hard boundary.

---

## The order is law

```
clear owner  →  written rule  →  clean data  →  automation
```

**Never automate a step before one human owns it and success is measurable.** Automating confusion
just makes the confusion faster. Most failed "AI transformations" wire automations to data nobody
cleaned and work nobody owns. So a step is **ready to automate only when every earlier gate is
already true.**

## The readiness gate (score every step against this)

A step is **READY** only when ALL four are true:
- [ ] **Clear owner** — one named person owns the recurring result (and a backup can run it).
- [ ] **Written rule** — the SOP exists, and a new person completed it without asking (the
  `sop-capture.md` bar).
- [ ] **Clean data** — the data the step depends on is flowing and verified.
- [ ] **Reversible + logged** — the automated write can be undone and is logged; anything
  customer-facing passes a **fake-lead run on you first**.

If any box is unchecked, the step is **BLOCKED** — and the checklist names *which* gate is missing
and who/what would clear it. It never recommends automating a blocked step.

## The database build is deferred (to ai-os-architect)

"Clean data" depends on a shared database and the pipes that feed it — the 5-table schema, the three
sync pipes (CRM every 15 min, ads daily to-the-cent, payments by webhook), the scoreboard *views*,
and the RLS / read-only-key lockdown with backups. **That entire technical build belongs to
`ai-os-architect` (Chapter 5), not this skill.** The automation-readiness checklist therefore:
- names "clean data" as a gate,
- points to `ai-os-architect` as the skill that builds the database and pipes that satisfy it,
- and does **not** build any schema, pipe, view, key, or backup itself.

## The scoreboard (labeled)

Once owners are named and data is clean, the owner reads **the Ops funnel 7 (marketing scoreboard)**:
spend · inquiries · leads · qualified · booked · cost per lead · cost per qualified. It is distinct
from the Blueprint's Monday 7 (business scoreboard), which belongs to `backlog-planner` — never
blend them. The live view is built by `ai-os-architect`.

## Weekly rhythm (what "running" looks like)

- **Monday:** read the funnel 7 and the exception list.
- **Daily:** ask the system, don't dig — once the database exists.
- **Friday:** review keep / fix / rotate / pause per creative (the Data Engine's job) from the
  ledger.
- **Every session ends with a written handoff** saved for the next person.

## Common mistakes (the guardrails)

- **Automating first** — feed and own the work before you automate it.
- **Automating unowned work** — one human owns the step first; automation on unclear ownership makes
  the confusion faster.
- **Writing the SOP after the handoff** — document while you still do the role; test it on a new
  person before you let go.
- **Pulling the owner out of sales too early** — sales exits last, only when repeatable.
- **Shared logins and master keys** — own accounts; credentials in one vault (see
  `access-and-trust-ladder.md`).
- **No named owner** — an OS nobody owns rots in a quarter.

## What this file does NOT do

- It does not automate anything, connect a tool, or build a database — it scores readiness and names
  what's blocking each step.
- It does not mark a step READY on a guess. Every READY verdict names the owner and the written rule
  that earned it.
