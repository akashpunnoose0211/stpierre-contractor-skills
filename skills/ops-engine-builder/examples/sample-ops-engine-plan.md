# Ops Engine Plan — Cornerstone Waterproofing (SAMPLE)

> Produced by the Ops Engine Builder skill from `sample-intake.md`. This is a plan and a set of
> sheets — it automates nothing, grants no access, and builds no database. The order is law: clear
> owner → written rule → clean data → automation.

## 1. Your operation today (confirmed back)

- **Owner still personally performs:** all pricing decisions, final scheduling sign-off, collections
  on overdue invoices, coaching the estimators.
- **Team:** office manager Priya (booking); 2 estimators (inspections + quoting); 3 install crews
  (~$35K/week each); a part-time ads contractor.
- **Tools:** GoHighLevel (Priya + estimators), Meta (ads contractor), QuickBooks (owner only), GBP.
- **Where it breaks:** every quote waits on the owner's pricing sign-off (the bottleneck);
  invoicing + collections sit entirely with the owner (slow); nobody owns the ad scoreboard.

## 2. Owner-removal order

You're **off the truck already** (estimators run inspections), so field work is done. Your active
front is the **back office**, and **sales exits last**.

| Layer | Your roles here | Exit timing |
|---|---|---|
| Truck (field) | — already exited | ✅ done |
| Back office | final scheduling sign-off · invoicing + collections | **Next** — hand to one accountable operator |
| Sales | all pricing decisions · estimator coaching | **Last** — once pricing rules and coaching are written and repeatable |

Why this order: scheduling sign-off and collections are teachable back-office work Priya (or a hire)
can own now. Pricing and coaching are the highest-trust sales work — they exit last, only when the
pricing rules are written down and an estimator can quote to them without you.

## 3. SOP capture list (record while you still do it)

Capture in exit order. Done-when bar: a new person completes the work from the SOP alone, without
asking you.

| Priority | Role → SOP | Layer | Done when |
|---|---|---|---|
| 1 | Collections / overdue-invoice follow-up | Back office | a new operator chases overdue invoices from the SOP without asking you |
| 2 | Scheduling sign-off (what makes a schedule "approved") | Back office | Priya approves a week's schedule to the written rule without your sign-off |
| 3 | Pricing rules (how a quote is priced) | Sales | an estimator prices a standard quote to the book without your sign-off |
| 4 | Estimator coaching cadence | Sales | a lead estimator runs the weekly coaching from the SOP |

Record your screen doing each, narrate the decisions and exceptions, have AI draft the SOP + an
exceptions list, then test it on someone else before you hand it off.

## 4. Role ownership map

Every recurring result gets one owner, one backup, one written rule, one number, one exception path.
Unnamed owners/backups stay `(unknown)` — no invented people.

| Recurring result | Owner | Backup | Written rule | The one number | Exception path |
|---|---|---|---|---|---|
| Booking / confirming inspections | Priya | (unknown — name one) | to capture | inspections booked / week | daily exception list |
| Inspections + quoting | 2 estimators | each other | to capture | quotes sent / week | estimator flags to owner |
| Pricing sign-off | owner (exits last) | (unknown — name one) | **priority-3 SOP** | close rate | owner, until rule is written |
| Scheduling sign-off | owner → Priya (next) | (unknown — name one) | **priority-2 SOP** | crews scheduled vs. capacity | daily exception list |
| Invoicing + collections | owner (exits next) | (unknown — name one) | **priority-1 SOP** | % invoiced on time | daily exception list |
| Ad scoreboard | **(unknown — unowned)** | — | — | the Ops funnel 7 | — |

Flag: the **ad scoreboard is unowned** — the contractor reports numbers but no one on the team owns
reading and acting on them. "An OS nobody owns rots in a quarter." Name an owner for the funnel 7
before automating anything on the ads side.

## 5. Access plan

Own logins, never shared identity. Access by role, least privilege. Promote on proof.

| Person | Own logins | Role-scoped access | Trust ladder |
|---|---|---|---|
| Priya | GoHighLevel, (QuickBooks read once collections hands off) | booking + back office; **not** the payment processor "just in case" | 3 Scoped (proven on booking) |
| Estimators | GoHighLevel | their own pipelines; quoting | 2 Draft → 3 Scoped as pricing hands off |
| Ads contractor | Meta, brain read (once the database exists) | ads + read; **not** payments | 2 Draft |
| Owner | all | all, shrinking as roles hand off | 4 Lead |

All work runs through tickets (outcome · access needed · steps · definition of done · rollback),
not chat threads. No shared logins anywhere.

## 6. Automation-readiness checklist

The order is law: clear owner → written rule → clean data → automation.

| Step to eventually automate | Owner? | Written rule? | Clean data? | Verdict |
|---|---|---|---|---|
| Overdue-invoice reminders | owner (handing off) | priority-1 SOP not yet written | needs the database | **BLOCKED** — write the SOP + name the operator first |
| Schedule confirmations | Priya (proven) | priority-2 SOP pending | needs the database | **BLOCKED** — SOP + clean data |
| Ad-scoreboard refresh | **unowned** | — | needs the database | **BLOCKED** — name an owner first |

Nothing is ready to automate yet — every step is missing an owner, a written rule, or clean data.
**"Clean data" depends on the shared database, the sync pipes, the scoreboard views, and the
RLS/read-only-key lockdown — that entire build is `ai-os-architect`'s job (Chapter 5), not this
skill's.** Get owners named and SOPs written first; the database comes next; automation comes last.

## 7. The one thing to do first

**Hand off collections.** It's pure back-office work sitting entirely on you, it's the slowest
handoff you named, and it's the cleanest first win: capture the priority-1 SOP this week while you do
one collections cycle, name Priya (or a hire) as the operator, and test it on them. That single move
gets the most owner-time back for the least risk.

---
_This plan takes no live action. It automates nothing, grants no access, and builds no database.
Re-run it as roles hand off and the map fills in._
