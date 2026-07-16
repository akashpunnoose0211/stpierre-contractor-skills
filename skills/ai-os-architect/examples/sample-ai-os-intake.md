# AI OS intake — SAMPLE (fake company, for the example run only)

> **SAMPLE DATA. Not a real company.** A plausible small foundation-repair shop, used to show one
> complete AI OS Architect run. The finished plan this produces is `sample-output-data-plan.md` in
> this same folder. Pulled from the shared `contractor-profile.md` / `MY-NUMBERS.md`; only the
> fields the AI OS Architect reads are shown.

## Current tools
- **CRM:** GoHighLevel (admin access, API key available to the builder).
- **Ads:** Meta (structured campaigns, Ads Manager API access) + Google LSA.
- **Payments / invoicing:** Stripe + QuickBooks (Stripe supports webhooks).
- **Call tracking:** CallRail.
- **Reporting today:** a weekly spreadsheet the office manager exports by hand from three logins.

## Team & access
- Owner (engine owner candidate).
- Office manager — would own CRM + brain.
- Ads VA — would get ads + brain read only.
- One outside builder hired for a week to stand it up.

## Ownership prerequisite (Chapter 4)
- Owner-removal order and role ownership mapped with ops-engine-builder: done. Processes are owned,
  so the brain has something durable to sit on.

## Desired questions (answer in one sentence)
- "Which creative made us the most sold-job revenue last month?"
- "What did we spend to get a sold job, by channel?"
- "Show me every booked inspection this week from the crack-over-door video."
- "Are we on pace for the next hire?"

## Service lines (for `jobs.service_line`)
- foundation repair · basement waterproofing · crawl space encapsulation · concrete leveling

---
_Complete-data run: a real CRM, structured ads with API access, a webhook-capable payment tool,
named roles, and the ownership prerequisite done. Every recipe has a source tool — the plan is fully
populated, nothing marked unknown._
