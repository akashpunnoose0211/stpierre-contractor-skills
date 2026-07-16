# AI CSR Build Sheet — Ridgeline Foundation Repair (SAMPLE)

> Produced by the AI CSR Installer skill from `sample-csr-intake.md`. Hand this to a capable office
> manager or tech VA. Build in the order shown; keep every workflow in **draft** until the nine-lead
> test passes. This skill built no bot and connected nothing — the sheet is the deliverable.
>
> _Preloaded option: St. Pierre clients get this AI CSR preloaded in a free GoHighLevel sub-account
> — connect Facebook and it captures leads and answers business questions. The steps below are the
> DIY build._

**Prerequisite (Part A):** the booking flow is built (booking-engine-builder) — stages, calendar,
rescue owner, and stop rules exist. The CSR layer below sits on top of it.

## 1. Bot rules (personalized)

**The bot is Ridgeline's intake assistant, never the closer.** It answers Facebook DM leads in a
casual, two-sentence voice, runs each through **4 gates**, and ends every conversation in exactly
one bucket:

- **4 gates:** service fit (piering · waterproofing · encapsulation · concrete leveling) · area fit
  (25-mi radius, zips 40201–40245) · job fit (real symptom, homeowner requesting) · contact fit
  (10-digit phone or email + 5-digit zip).
- **3 buckets:** **pass** → clean handoff to the estimator · **review** → Needs Review, a human
  decides · **fail** → polite decline, logged.
- **Never:** quotes price · diagnoses a crack · lies about being human ("I'm a real person!") ·
  invents licensing/financing facts · publishes before the nine-lead test passes.
- **Fixed dials:** first reply < 10 sec, 24/7 · 2-second wait · 75-message ceiling · exactly ONE
  primary agent · > 80% complete intake · 0 bad-fit leads on the calendar.

## 2. Intake prompts (custom values filled; prompt bodies unchanged)

| Custom value | Filled |
|---|---|
| `business_name` | Ridgeline Foundation Repair |
| `business_phone` | (555) 010-9090 |
| `niche` | foundation repair & waterproofing |
| `website_url` | example-ridgeline-foundation.test |
| `service_areas` | 25-mile metro radius; zips 40201–40245 |
| `service_area_exclusions` | south of the river |
| `kb_services` | steel piering / underpinning · basement waterproofing · crawl space encapsulation · concrete leveling |
| `kb_problems` | stair-step brick cracks · bowing walls · sticking doors/windows · wet basement after rain · musty crawl space · uneven floors |
| `kb_exclusions` | new construction · mobile/manufactured homes · cosmetic-only patching · DIY/material-only |
| `project_type1..4` | foundation repair · basement waterproofing · crawl space repair · concrete leveling |

The three agent prompts (personality, instructions, goal), the five extraction prompts, and the
QA-gate prompt are pasted verbatim from `references/agent-prompts.md` with these merge tags intact.
**FAQ brain** answers from known facts only: licensed/insured = yes; financing = 0% for 12 months;
everything else defers to the estimator. Cost → never quotes ("that's what the free inspection
figures out"); crack severity → never diagnoses.

## 3. Fields / tags / stages map

- **~18 custom fields:** First Message, Full Convo, Notes, Location, Project Type, Project (options
  = the 4 project types), UTM Source/Campaign/Medium/Content, FBCID, Revenue (+ standard
  name/phone/email).
- **9 tags:** `fb lead` · `qualified` · `ready for transfer` · `transferred` · `needs review` ·
  `ai dq` · `stop bot` · `booked` · `"quote"`. (`qualified` added only AFTER gates pass.)
- **Pipeline "Conversation Outcomes" (7 stages):** Pending · Needs Review · Transferred · Out of
  Scope · Out of Area · Not Interested · Ghosted.
- **Calendar:** "Inspection" — Tue–Sat mornings, real availability only.

## 4. Six-workflow build sheet (all draft)

1. **New-Lead Tracking** — tag `fb lead`, classify real vs junk, log First Message + attribution.
2. **Qualified → Tracking Event** — on `qualified`: (optional) fire the conversion event with
   Ridgeline's own pixel; create a Pending opportunity.
3. **Auto Transfer** — on validated handoff: stop bot → 5 extractions → write fields → `ready for
   transfer` → **QA gate last** → Transferred / Needs Review.
4. **Manual Transfer** — internal Lead Transfer form → `transferred` → notify estimator.
5. **AI Disqualify** — bad fit → stop bot → `ai dq` → Out of Area / Out of Scope.
6. **Speed-to-Lead Cascade** — form leads: 0s text → 5-min call → +5m → +1h → +1d → +3d; cancels on
   `booked`.

## 5. Rescue SOP

Team runs the 60-second rescue when the bot slips: tag `stop bot` → "jumping in here…" → collect
name/phone/zip/project/note/urgency → transfer via WF 4 → log the failure. One named owner clears
Needs Review daily.

## 6. Nine-lead QA pack (go-live gate)

Run all nine from a personal account, using an in-area zip (e.g. 40210) and a real symptom
("stair-step crack in the brick"): perfect fit · out of area · bad service fit · missing phone ·
missing zip · ghost · annoyed homeowner · combined "5551234567 40210" · formatted "(555) 123-4567."
**All nine must behave correctly before any workflow is published.**

Go-live checklist: 9/9 pass · custom values 100% filled · exactly one primary agent · six workflows
published · test contacts deleted · Needs Review owner named.

---
_This build sheet takes no live action. It builds no bot, connects no CRM or Facebook page, sends no
message, and fires no pixel. A person follows it to build the system in draft, then runs the
nine-lead test before going live._
