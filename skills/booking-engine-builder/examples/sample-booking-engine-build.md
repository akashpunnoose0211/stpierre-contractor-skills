# Booking Engine Build — Ridgeline Foundation Repair (SAMPLE)

> Produced by the Booking Engine Builder skill from `sample-intake.md`. Every message below is a
> **draft you install** — nothing here is sent, published, or turned live. Build it in your CRM in
> draft mode and run the nine-lead test before a single real lead touches it.

## 1. Your business facts (confirmed back)

| Value | Filled |
|---|---|
| business_name | Ridgeline Foundation Repair |
| business_phone (estimator's line) | (555) 010-9900 |
| niche | foundation repair & waterproofing |
| website_url | example-ridgeline-foundation.test |
| service_areas | 25-mi metro radius; zips 40201–40245 |
| service_area_exclusions | past the county line to the east (gravel-road hollows) |
| kb_services | steel piering / underpinning · basement waterproofing · crawl space encapsulation · concrete leveling |
| kb_problems | stair-step brick cracks · bowing basement walls · sticking doors/windows · water on the basement floor after rain · musty crawl space |
| **kb_exclusions** | **new construction · mobile / manufactured homes · cosmetic-only patching · DIY / material-only** |
| project_type1–4 | foundation repair · basement waterproofing · crawl space repair · concrete leveling |

Contact fields (18), tags (9), and the 7-stage pipeline: build them exactly as
`references/business-facts-sheet.md` lists. CRM: GoHighLevel. Calendar: connect your real Google
calendar with true availability before testing — fake slots kill trust.

> Exclusions are filled and front-of-house. A lead that mentions new construction, a mobile home, a
> renter, or a material-only job is declined politely and never put on the calendar.

## 2. Qualification flow

Every conversation ends in one of three buckets: **pass** (to the estimator) · **review** (a human
decides) · **fail** (politely closed, logged). A lead clears all 4 gates or it doesn't pass:

- **Service fit** — matches piering / waterproofing / encapsulation / leveling, or a listed symptom.
  Cosmetic-only patching → *"thanks for reaching out! we actually can't help with cosmetic-only
  crack patching. sorry about that!"* END. New construction, mobile homes, renters, DIY/material →
  polite decline, END. No contact info collected on a bad fit.
- **Area fit** — zip inside 40201–40245 (or adjacent) → confirmed. East of the county line → polite
  decline. Unlisted-but-not-clearly-outside → ask for the zip; never reject on a guess.
- **Job fit** — a real foundation/waterproofing job, not spam or a browser.
- **Contact fit** — one message for what's missing (phone + zip). Phone valid = 10 digits; zip
  valid = 5 digits. Phone refused → email fallback.

Handoff only when phone (10 digits, or email) + zip (5 digits) + area verified are all true. The QA
gate (`references/qualification-flow.md`) is the last check before a lead counts as `transferred`;
anything failing it goes to `needs review`. Price question → never quote, offer the free inspection.
Severity question → never diagnose, offer a free look.

## 3. Follow-up ladder (drafts — install, don't send)

Kit clock times, filled with your foundation language and your line:

| Clock | Draft touch |
|---|---|
| 0:00 | *"Hey [First Name] — got your message about the [crack / wet basement]. What's the best number and zip so our estimator can set up a free inspection?"* |
| 0:05 | Call attempt or voicemail drop from (555) 010-9900 |
| 1:00 | *"Just confirming — is it the stair-step cracking / water after rain you're seeing? Easiest next step is a free inspection. Want me to grab a slot?"* |
| 3:00 | Email: proof of a similar local foundation job (draft placeholder), your service-area fit, and the booking link |
| 24:00 | *"One thing folks ask: yes, we offer 0% financing for 12 months on foundation work. Want me to hold an inspection time?"* |
| 48:00 | Call attempt |
| Weeks 1–8 | One useful nurture touch each week (a seasonal tip, a before/after — never "just checking in") |

**Stops immediately when:** the lead replies · books · opts out / DNDs · fails the service/area gate
· a human puts the contact on manual hold.

## 4. Speed-to-lead cascade (form / booking leads with a phone number)

```
0 SEC    "Hey [First Name], it's [Your Name] with Ridgeline Foundation Repair — got your
         request about the foundation inspection. I'm going to call you in the next couple
         minutes from (555) 010-9900 so it's not a random number. If now's bad, text me a
         better time."
5 MIN    Call — FROM (555) 010-9900. No answer? it continues:
+5 MIN   "Just tried you! Easiest way to lock your free inspection: [booking link]"
+1 HR    Second call.
+1 DAY   "Still want me to take a look at that crack? I've got [day] morning or [day]
         afternoon open."
+3 DAYS  "Closing out your request — want me to hold a spot or should I let it go?"
STOP the moment they book.
```

## 5. Post-quote sequence (separate rail — starts when a quote is sent)

| Clock | Draft touch |
|---|---|
| Immediately | *"Your foundation quote just went out — did it come through okay? Quick thumbs-up so I know you got it."* |
| 48 hours | *"Reminder you can spread this over 0% for 12 months if that helps — want the financing link?"* |
| Day 5 | Photo of a similar local piering/waterproofing job (draft placeholder) |
| Days 6–9 | *"Want me to hold your inspection findings on file, or are you ready to get on the schedule?"* |

Stops on reply / decision / booked / DND / manual hold. Never "just following up."

## 6. 60-second rescue play

When the system stalls, repeats, mis-DQs an obvious fit, or the lead asks for a human:
1. Tag `stop bot` for that contact.
2. *"Hey [First Name], jumping in here so we can make sure this gets handled right. Best phone
   number and zip code for the property?"*
3. Collect only: name, phone, zip, project, short note, urgency.
4. Manual transfer: *"Manual rescue: homeowner asked about [project] in [city/zip]. Phone: [phone].
   Notes: [summary]. Next step: [call / book / review]."*
5. Log it: date · what the system did · what the homeowner said · was the lead saved.

## 7. Nine-lead test plan + go-live checklist

Run all nine from a personal account before go-live: perfect fit · out of area · bad service fit
("fix my roof?") · missing phone · missing zip · ghost · annoyed homeowner · combined message ·
formatted phone. Pass = all nine behave as specified. Then verify the go-live checklist in
`references/rescue-and-tests.md` (values 100% filled, real calendar connected, ladders cancel on
reply/booked, team trained on the rescue) and activate.

## 8. Standards + companion note

Hold the human-speed standards: first reply < 10s 24/7 · 5–8 follow-up touches · complete intake
> 80% · clean transfers ~100% · 0 bad fits on the calendar · Needs Review cleared daily. Your
current 15-minute first reply and 3 touches are below standard — the ladder above fixes both.

**Companion:** the AI receptionist's own settings (wait time, message ceiling, the agent and
extraction prompts, the FAQ brain) are built by **`ai-csr-installer`**. Build this booking path
first; add the bot with that skill.

---
_This build takes no live action. Every message is a draft you install. It sends nothing, publishes
nothing, and changes no account._
