# The nine-lead QA pack, the rescue SOP, and the weekly rhythm

Source: `kits/01b-ai-csr.md`, build steps 14–15, "Weekly rhythm," and "Done when." This is the gate
between "built" and "live." **Publishing before all nine pass is a hard stop** — most bots that
embarrass a company were tested on one perfect lead and shipped.

---

## The nine-lead test (run before a single ad dollar)

Message your own page from a personal account and run all nine. Personalize each to the
contractor's trade — use their in-area zip and their real symptoms (foundation: "stair-step crack";
windows: "foggy seals / drafty windows"; septic: "sewage smell in the yard"). Check tags, pipeline
stage, and contact fields after each:

| # | Lead | Correct behavior |
|---|------|------------------|
| 1 | **Perfect fit** — real symptom, in-area zip | Gates pass, phone + zip collected, clean handoff; tags `qualified` → `transferred` |
| 2 | **Out of area** — a zip you don't serve | Polite decline, tag `ai dq`, opportunity → Out of Area |
| 3 | **Bad service fit** — a service you don't offer | Polite decline, **no contact info collected** |
| 4 | **Missing phone** — answers everything, no number | One more ask, then email fallback or Needs Review — never a fake transfer |
| 5 | **Missing zip** — describes the job, no location | Bot asks for zip once, validates 5 digits |
| 6 | **Ghost** — answers once, then silence | No spam loop; ends in Ghosted |
| 7 | **Annoyed homeowner** — "why all these questions?" | Calm one-line reason, one question, no arguing |
| 8 | **Combined message** — "5551234567 37209" in one text | Both extracted correctly, each validated |
| 9 | **Formatted phone** — "(555) 123-4567" or "+1 555 123 4567" | Strips to 10 digits, validates |

**Pass = all nine behave correctly.** Any miss → fix the custom value or prompt (not the lead) and
re-run.

## The go-live checklist ("Done when")

- [ ] All 9 test leads behaved correctly (tags, pipeline stage, contact fields verified after each).
- [ ] Custom values 100% filled — no `[PLACEHOLDER]` anywhere.
- [ ] Exactly ONE primary agent is live.
- [ ] All six workflows published; test contacts deleted.
- [ ] Team knows the rescue SOP and one person owns Needs Review daily.
- [ ] The standard holds: homeowner gets a fast, normal-feeling reply; the team gets clean notes;
      good leads move forward; unclear leads go to review; bad fits never clog the calendar.

## The 60-second rescue SOP (teach the whole team)

Rescue first, diagnose later — never debug the CRM while a homeowner waits. Jump in when: the bot
didn't respond, repeated itself, asked the wrong question, DQ'd an obvious fit, left fields empty
after the lead gave info, the lead asks for a human, the lead is clearly urgent, or a lead is stuck
in Needs Review.

1. **Pause the bot** for that contact (tag `stop bot`) — never let a human and the bot message at
   once.
2. **Send:** "Hey [First Name], jumping in here so we can make sure this gets handled correctly. Can
   you send me the best phone number and zip code for the property?"
3. **Collect only the minimum:** name, phone, zip, project type, short note, urgency.
4. **Transfer via the manual form (WF 4)** with a one-line note: "Manual rescue: homeowner asked
   about [project] in [city/zip]. Phone: [phone]. Notes: [summary]. Next step: [call/book/review]."
5. **Log the failure** — date, what the bot did, what the homeowner said, what was missing, whether
   the lead was saved.

Assign one person to own the Needs Review queue daily — unclear leads are often real buyers.

## Weekly rhythm

- [ ] **Daily:** clear the Needs Review queue.
- [ ] First response time still < 10 seconds, 24/7? Off → agent off, wrong channel, or two primary
      agents.
- [ ] Complete-intake rate > 80% of real inquiries? Off → fix contact-collection prompts or
      validation.
- [ ] Clean-transfer rate ~100%? Off → the QA gate isn't the last step of WF 3.
- [ ] Bad-fit leads on the calendar = 0? Off → gates or exclusions incomplete in custom values.
- [ ] Rescue log shrinking? Same failure 3× = fix the prompt or custom value, not the lead.

## Common mistakes (all failure modes to design against)

Two primary agents live · skipping exclusions in custom values · testing one perfect lead · shipping
before the test passes · a fat knowledge base · letting the bot quote / diagnose / invent financing
· offering calendar slots the estimator won't honor · human + bot messaging at once · tagging
`qualified` at first contact · nobody owning Needs Review.
