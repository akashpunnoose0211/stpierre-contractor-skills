# The follow-up ladders — exact clock times, useful every touch

Source: `kits/01-booking-engine.md` (the Booking Engine), sections "The default follow-up ladder,"
"The speed-to-lead cascade (WF 6)," and "The post-quote rail." This file holds the **exact clock
times** the skill keeps unchanged and the one rule that governs every message: **never send "just
checking in."** Every touch carries something useful — a confirmation, a buying aid, proof, or a
clear close.

The skill personalizes the *content* of each touch (the symptom words, the calling line, the
financing offer if the contractor actually offers one) but never changes the *timing*. All messages
are **drafts the contractor installs** — nothing here is sent by the skill.

---

## The default follow-up ladder (conversation leads)

| Clock | Touch |
|---|---|
| 0:00 | Immediate scripted reply |
| 0:05 | Call attempt or voicemail drop |
| 1:00 | Short message: confirm the symptom + easiest next step |
| 3:00 | Email with proof, service-area fit, and booking link |
| 24:00 | Message with one useful answer / objection handled |
| 48:00 | Call attempt |
| Weeks 1–8 | One useful nurture touch each week |

**Personalize each line with the contractor's own facts:**
- The 1:00 "confirm the symptom" uses their symptom language (foundation: "the crack / wet
  basement"; windows: "the drafty windows / foggy seals"; adapt to the trade).
- The 3:00 email's "proof" is a similar local job in their trade — a draft placeholder, never an
  invented review or result.
- If — and only if — the contractor actually offers financing, a buying-aid touch may mention it in
  their real terms. Never invent a financing term.

**Stop the ladder immediately when:** the lead replies · books · opts out / DNDs · fails the
service or area gate · a human places the contact on manual hold. Never let the ladder talk over a
live conversation.

## The speed-to-lead cascade (form / booking leads that arrive with a phone number)

Same principle, one rule that cannot bend: **call from the same number the 0-second text promised.**

```
0 SEC    Text: "Hey [First Name], it's [Your Name] with [Company] — got your request
         about the [symptom / project]. I'm going to call you in the next couple minutes
         from [business_phone] so it's not a random number. If now's bad, just text me a
         better time."
5 MIN    Call — FROM THE SAME NUMBER. No answer? it continues on its own:
+5 MIN   Text: "Just tried you! Easiest way to lock your free [inspection/estimate]:
         [booking link]"
+1 HR    Second call.
+1 DAY   Text: "Still want me to take a look at [the symptom]? I've got [day] morning or
         [day] afternoon open."
+3 DAYS  Text: "Closing out your request — want me to hold a spot or should I let it go?"
STOP the moment they book — every branch cancels on the "booked" tag.
```

- `[symptom / project]`, `[inspection/estimate]` — fill from the trade. Foundation and waterproofing
  use "inspection"; window/door replacement uses "estimate" on the openings being quoted.
- `[business_phone]` is the estimator's real calling line, verbatim from the facts sheet.

## The post-quote rail (a SEPARATE sequence — starts the moment a quote is sent)

This is not the lead ladder. It begins when a quote goes out and runs on its own clock:

| Clock | Touch |
|---|---|
| Immediately | Confirm the quote arrived; ask for a quick thumbs-up |
| 48 hours | Offer financing or another buying aid (only real terms) |
| Day 5 | Send a photo of a similar local job or a before/after |
| Days 6–9 | Respectful close-out message |

**Stop the rail when:** the lead replies · makes a decision · books · opts out / DNDs · a human
places the contact on manual hold. Never send "just following up" — every touch carries a
confirmation, a buying aid, proof, or a clean close.

## Speed is a chain

A 10-second first reply followed by a seven-day quote delay is still a slow system. The chain is:
first reply → qualified intake → appointment → quote → job start → payment. The ladders protect the
front of the chain; the post-quote rail protects the back. Both matter.

## What sends automatically vs. what a human handles

Only the exact scripted funnel messages ever send on their own. Anything off-script, corrective,
ambiguous, or objection-specific routes to a human (see the 60-second rescue in
`rescue-and-tests.md`). In this free skill, **nothing sends at all** — every message above is a
draft the contractor installs and turns live themselves.
