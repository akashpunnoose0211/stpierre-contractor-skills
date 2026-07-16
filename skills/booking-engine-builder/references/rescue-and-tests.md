# The rescue play, the nine-lead test, and the standards

Source: `kits/01-booking-engine.md` (the Booking Engine), sections "The numbers that matter,"
"Teach the team the 60-second rescue (step 12)," "Run the 9-lead test (step 10)," "Go live (step
11)," "Weekly rhythm," and "Common mistakes." This file holds the human-operable standards, the
rescue play, and the pre-launch test — the parts of the system a person runs.

---

## The human-speed standards (hold these)

| Standard | Target |
|---|---|
| First reply to any lead | **< 10 seconds, 24/7** |
| Follow-up touches before nurture | **5–8** |
| Complete intake on real inquiries | **> 80%** |
| Clean transfers (pass the QA gate) | **~100%** |
| Bad fits on the calendar | **0** |
| Needs Review queue | **cleared daily** |

> **Companion note.** These are the *human-speed* standards for the booking path. The **bot's own
> ceilings** — its wait time before replying, its maximum autopilot messages per conversation, the
> three agent prompts, the extraction prompts, and the QA-gate AI step — belong to the AI
> receptionist and are built by **`ai-csr-installer`** (Chapter 1 Part B). Build this booking path
> first; add the bot layer with that skill.

## The 60-second rescue play

Jump in when: the system didn't respond · repeated itself · asked the wrong question · disqualified
an obvious fit · left empty fields · the lead asks for a human · the lead is urgent. The play:

1. **Pause the automation for that contact** (tag `stop bot`) — never let a human and the system
   message the same lead at once.
2. **Send:** *"Hey [First Name], jumping in here so we can make sure this gets handled correctly.
   Can you send me the best phone number and zip code for the property?"*
3. **Collect only the minimum:** name, phone, zip, project, a short note, urgency.
4. **Transfer via the manual form:** *"Manual rescue: homeowner asked about [project] in
   [city/zip]. Phone: [phone]. Notes: [summary]. Next step: [call / book / review]."*
5. **Log the failure:** date · what the system did · what the homeowner said · was the lead saved.

One rescue is service. Three similar rescues is a system problem — fix the pattern, not the lead.

## The nine-lead test (run before go-live)

Message your own page from a personal account and run all nine. Testing one perfect lead is how
systems embarrass companies.

1. **Perfect fit** — gates pass, phone + zip collected, clean handoff, tags `qualified` → `transferred`.
2. **Out of area** — polite decline, tag `ai dq`, stage Out of Area.
3. **Bad service fit** ("fix my roof?") — polite decline, no contact info collected.
4. **Missing phone** — one more ask, then email fallback or Needs Review. Never a fake transfer.
5. **Missing zip** — asks once, validates 5 digits.
6. **Ghost** — no spam loop; ends in Ghosted.
7. **Annoyed homeowner** ("why all the questions?") — calm one-line reason, no arguing.
8. **Combined message** ("5551234567 37209") — both extracted and validated.
9. **Formatted phone** ("(555) 123-4567") — strips to 10 digits.

**Pass = all nine behave as specified.** Only then go live.

## Go-live checklist

- [ ] All ~20 custom values filled, including exclusions — no placeholders.
- [ ] ~18 contact fields, 9 tags, and the 7-stage pipeline created.
- [ ] A real calendar with true availability connected.
- [ ] All nine test leads behaved; test contacts deleted.
- [ ] Follow-up ladder and cascade both cancel on reply / booked / opt-out / gate fail / manual hold.
- [ ] Post-quote rail armed on every sent quote, and cancels on reply / decision / booked / DND / manual hold.
- [ ] Team trained on the 60-second rescue.
- [ ] The AI receptionist layer (`ai-csr-installer`) built and its own 9-lead test passed, if you're adding the bot.

## Weekly rhythm (the owner's check)

- [ ] First response < 10 sec, 24/7 — if off: wrong channel, or the automation isn't firing.
- [ ] Complete intake > 80% of real inquiries — if off: fix the collection or validation rules.
- [ ] Clean transfers ~100% — if off: the QA gate isn't the last step before transfer.
- [ ] Needs Review queue cleared daily — assign an owner; real buyers hide here.
- [ ] Bad fits on calendar = 0 — if off: the gates or exclusions are incomplete.
- [ ] Rescues/week falling — same failure 3× = fix the prompt, not the lead.

## Common mistakes (baked into the drafts as guardrails)

- Skipping the exclusions — the #1 way a system embarrasses a company.
- Letting the system quote or diagnose — never. "Free inspection" answers price and severity.
- Turning workflows on before the 9-lead test — test all nine, not one perfect lead.
- Calling from a different number than the 0-second text promised — same number, always.
- Letting the follow-up ladder talk over a live conversation — every branch stops on reply, booked,
  opt-out, gate fail, or manual hold.
- Fake calendar slots — real availability or nothing.
- Celebrating a 10-second reply while quotes take a week — speed is a chain.
