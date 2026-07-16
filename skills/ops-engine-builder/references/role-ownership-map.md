# The role ownership map — one owner, one rule, one number, one exception path

Source: `kits/04-ops-engine.md` (the Ops Engine), the opening rule ("Give every recurring result one
owner, one written rule, one number, and one place to handle exceptions"), "The installed vision,"
and the "No named owner" mistake ("An OS nobody owns rots in a quarter"). This file is how the skill
builds the **role ownership map** output.

---

## The rule

Every recurring result gets **five things**:
1. **One accountable owner** — a named person (or seat), not "the team."
2. **One backup** — someone who can run it when the owner is out.
3. **One written rule** — the SOP that defines how it's done (see `sop-capture.md`).
4. **One number** — the single measure that says it's working.
5. **One exception path** — the one visible place exceptions go (not scattered across inboxes).

If any of the five is missing, the result isn't owned yet — and an unowned result cannot be
automated (see `automation-readiness.md`).

## The map (the output table)

The skill builds a row per recurring result:

| Recurring result | Owner | Backup | Written rule | The one number | Exception path |
|---|---|---|---|---|---|
| _e.g._ Scheduling | [named] | [named] | SOP status | appointments set / week | daily exception list |
| Invoicing / collections | [named] | [named] | SOP status | % invoiced on time | … |
| Quoting / follow-up | owner (exits last) | [named] | SOP status | close rate | … |

**Filling owners and backups honestly:**
- Use only people named in the intake. If a role has a clear owner, name them.
- If **no one is named** to own or back up a role, the cell is **`(unknown)`** — never invent a
  person to fill it. An owner with no named backup is common early on; write the owner and mark the
  backup `(unknown — name one)`.
- If the **owner is still the business owner** (they haven't handed it off), write "owner (exits per
  the removal order)" so the map shows what's still on the owner's plate.

## The scoreboard the owner reads

Instead of living in every inbox, the owner reads one weekly scoreboard: **the Ops funnel 7
(marketing scoreboard)** — spend · inquiries · leads · qualified · booked · cost per lead · cost per
qualified — plus a short exception list.

> **Label this exactly "the Ops funnel 7 (marketing scoreboard)."** There is a *second, different*
> 7-number list — the Blueprint's **Monday 7 (business scoreboard)**: qualified inspections booked ·
> inspections completed · sold jobs + close rate · average ticket · weeks of backlog · crew capacity
> · cost per sold job. That one belongs to `backlog-planner`. **Never blend the two into one
> unlabeled list.** The Ops Engine Builder uses only the funnel 7 above.

The *live view* that computes the funnel 7 (the `monday_numbers` view over the shared database) is
built by `ai-os-architect`, not here. This skill names the seven numbers and who reads them; the
database that produces them is the deferred technical build.

## What this file does NOT do

- It does not invent people. Unnamed owners and backups stay `(unknown)`.
- It does not build the scoreboard view — it labels the seven numbers and defers the view to
  `ai-os-architect`.
