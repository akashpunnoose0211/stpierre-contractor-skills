# The qualification flow — 4 gates, three buckets

Source: `kits/01-booking-engine.md` (the Booking Engine), section "Build step 6 (goal /
qualification logic prompt)," "step 9 (QA gate)," plus the shared "4 gates" and "pass / review /
fail" vocabulary. This file is the **human-readable** qualification logic the skill writes into the
build. The exact bot prompt wording lives in `ai-csr-installer`; here we describe the decision so a
person can read, check, and stand behind it.

---

## The three buckets — every conversation ends in one

Every inquiry resolves to exactly one of:
- **pass** — cleared every gate → handed to the estimator.
- **review** — ambiguous → a human decides (cleared daily; real buyers hide here).
- **fail** — clearly a bad fit → politely closed and logged (never silently dropped).

## The 4 gates — a lead clears all four or it doesn't pass

**1 · Service fit.** Does the request match `kb_services` / `kb_problems`?
- Matches a service or symptom → continue.
- Clearly matches an exclusion (`kb_exclusions`) → polite decline, END. *"thanks for reaching out!
  we actually can't help with [item]. sorry about that!"*
- Not our trade → *"nope, we only help with [niche]. sorry about that!"* END.
- Ambiguous → continue and let the estimator decide.
- **Do NOT collect contact info before ending a bad-fit conversation.**

**Universal exclusions (every company, on top of the contractor's own):**
- New construction → END.
- Mobile / manufactured homes → polite decline, END.
- Renters (unless the property owner is the one requesting) → END.
- DIY / material-purchase-only → END.

**2 · Area fit.** Does the zip fall inside `service_areas`?
- In a serviceable area (or adjacent) → confirmed.
- In an exclusion or clearly outside → *"looks like that area is outside the area we cover. sorry
  about that!"* END.
- Not listed but not clearly outside → ask for the zip; do NOT reject. Once the area decision is
  made, never reverse it unless a human corrects it.

**3 · Job fit.** Is it a real job in a line you take — not spam, not a browser, not a contractor
pitch, not an angry message? Not service-related → *"Sorry about that!"* then STOP; resume only if
they clearly request service.

**4 · Contact fit.** Send ONE message, asking only for what's missing:
- No location + no phone → *"what's the best phone number and zip code so I can have our estimator
  reach out?"*
- Location, no phone → *"just send me your phone number and I'll get you set up with a fast
  estimate."*
- Phone, no location → *"thanks! send me your zip so I can verify we service your area."*
- Never re-request info already given. Answer a question briefly, then ask for what's missing.

## Validation

- **Phone:** strip non-digits and a leading 1 from 11-digit numbers. Valid = exactly 10 digits.
  Invalid → *"can you double check that number?"* Still invalid after 2 tries → stop asking, flag
  for review. Phone refused → offer email instead and proceed with email.
- **Zip:** valid = exactly 5 digits. Invalid → *"can you double check that zip? doesn't look
  right."*

## Handoff — only when ALL are true

- [ ] Phone = 10 digits (or email if phone refused)
- [ ] Zip = 5 digits
- [ ] Service area verified

Then: *"awesome, thanks! our estimator from [business_name] will reach out soon to schedule your
estimate! lmk if you have any other questions in the meantime!"*

## The QA gate — the last check before a handoff counts

A conversation that kept going is not the same as a clean lead. Before a lead is marked
`transferred`, it must pass every check — otherwise it goes to `needs review`:

- [ ] Conversation is not empty; at least 2 distinct customer messages.
- [ ] Zip is exactly 5 digits; phone is exactly 10 digits (or email present because phone was refused).
- [ ] No field contains placeholder text ("please provide," "not provided," "no phone," "cannot extract").
- [ ] Project type is not blank.
- [ ] Notes are not blank, not one generic word, and contain only what the customer actually said.

A clean handoff on the estimator's side reads like this (draft — the skill fills the fields it has,
never invents them):
```
NEW QUALIFIED LEAD — [COMPANY]
Name: [name] · Phone: [10 digits] · Zip: [5 digits] (in area)
Project: [project type]
Notes: [one plain sentence, only what the customer said]
Prefers: [scheduling note, if any]
```

## Price and severity questions — never quote, never diagnose

Two answers carry into every gate:
- "How much does it cost?" → never quote. *"depends what's going on — that's what the free
  inspection figures out. what's your zip and best number?"* Tag `"quote"`.
- "Is this serious?" → never diagnose. *"hard to say without eyes on it — want me to set up a free
  look?"*

The rule everywhere: answer from known facts or defer to the estimator. There is no third option —
every made-up answer is a refund conversation waiting to happen.
