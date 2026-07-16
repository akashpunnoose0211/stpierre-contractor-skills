# The business-facts sheet — the values your intake reads

Source: `kits/01-booking-engine.md` (the Booking Engine), sections "Before you start,"
"Build step 1 (custom values)," "step 2 (contact fields)," "step 3 (tags)," and "step 4
(pipeline)." This file is how the skill builds the **business-facts sheet** output — the one part
of the whole system that is unique to the company. Fill it once and the same qualification logic
works for any contractor.

---

## Why this sheet exists

The bot prompts, the workflows, and the rescue play all read from a small set of company facts. If
those facts are right, one system works for any company. If the exclusions are wrong or blank, a
polished system will still embarrass the company on the first bad-fit lead. **The exclusions are
the most important line on the sheet — the #1 way an intake embarrasses a company is not knowing
what it doesn't do.**

## The ~20 custom values (the facts the intake reads)

Fill every value from the contractor's intake. Leave **zero placeholders** on anything that gates a
lead.

```
business_name              the company name as homeowners know it
business_phone             the line the estimator actually calls from
niche                      the one-line trade (e.g. "foundation repair")
website_url                the site (or "none yet")
service_areas              cities, zips, or radius — specific enough to gate on
service_area_exclusions    any no-go areas
kb_services                what you actually sell (best margin first)
kb_problems                the symptoms a homeowner would describe
kb_exclusions              the jobs you do NOT take
project_type1–4            your top 4 project types
```

- `service_areas` / `service_area_exclusions` — pull straight from the profile's Service area
  section. If it's vague ("the whole county"), it is **not specific enough to gate** — mark it
  `(unknown — needs zips or a radius)` and ask.
- `kb_services` / `kb_problems` — use the contractor's own service and symptom words. Do not import
  another trade's language. A window company's `kb_problems` are drafty sashes and foggy seals, not
  foundation cracks.
- `kb_exclusions` — pull from the profile's Exclusions section. If it's blank or "we don't turn
  much down," that is a gap to surface, not a value to invent.

## The ~18 contact fields (where a lead's details land)

Name, phone, and email already exist. Add these so the estimator gets a clean brief, not a
40-message thread:

| Field | What lands here |
|---|---|
| First Message | the first inbound message, verbatim |
| Full Convo | the whole conversation, for the estimator brief |
| Notes | a plain-English project summary (only what the customer said) |
| Location | city / area as they said it |
| Project Type | the extracted service type |
| Project | single-select: your 4 project types |
| UTM ×4 + click ID | which ad produced this lead |
| Revenue | optional: closed job value |

## The 9 tags (exact, lowercase)

```
fb lead              first inbound (starts tracking)
qualified            passed all gates
ready for transfer   clean handoff staged
transferred          delivered to the estimator
needs review         a human decides
ai dq                disqualified (bad fit / out of area)
stop bot             kill-switch: a human took over
booked               inspection on the calendar
"quote"              asked for pricing (FAQ path)
```
Optional disqualify-reason tags: `dq-out-of-area` · `dq-not-owner` · `dq-renter` ·
`dq-service-mismatch`. These teach you what your ads are attracting.

## The pipeline — no lead evaporates

One "Conversation Outcomes" pipeline, 7 stages: **Pending · Needs Review · Transferred · Out of
Scope · Out of Area · Not Interested · Ghosted.** Every lead lands in exactly one stage; none just
disappears.

## What this sheet does NOT do

- It does not invent a fact. A blank exclusion, a vague service area, or a missing phone line stays
  blank and is named — never filled with a guess.
- It is not the bot's prompts. The three agent prompts, the extraction prompts, and the FAQ brain
  read these values but live in `ai-csr-installer` (Chapter 1 Part B).
