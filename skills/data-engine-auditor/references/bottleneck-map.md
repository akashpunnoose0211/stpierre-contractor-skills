# The bottleneck map — where the leak is vs what it means

Source: `kits/02-data-engine.md` (the Data Engine), "The bottleneck map." The ledger shows WHERE the
funnel leaks; this table says WHAT the leak means. The one rule: **never solve a booking problem
with more creative.**

---

## The map

| Ledger shows | The real problem |
|---|---|
| High spend, low clicks/inquiries | Creative or hook |
| High clicks, low leads | Offer or message path |
| High leads, low qualified | Targeting, copy promise, or the bot |
| High qualified, low booked | Speed-to-lead, handoff, or the calendar |
| Booked, low show rate | Confirmation + reminder sequence |
| Shows, low close | Sales process or offer — NOT marketing |
| High booked, low job value | Qualification thresholds or job mix |

## How to use it in the audit

1. Walk the funnel stage by stage and find the biggest **drop-off** relative to the stage before it.
2. Translate that drop with the table above into the *real* problem — name the mechanism, not "the
   ad."
3. **Rank leaks by money at stake**, not by which percentage looks worst. A 50% qualified→booked
   leak on the highest-spend channel is worth more than a 20% show-rate dip on a tiny one. Put dollars
   on it: "this leak is costing roughly N sold jobs × your average ticket per week."
4. Cross-check with the contractor's profile: a qualified→booked leak next to a 25-minute
   speed-to-lead and a 12% missed-call rate is a **response-time** problem, not a creative problem —
   say so, and point the fix at the booking/CSR system (`booking-engine-builder` / `ai-csr-installer`),
   not at new ad copy.

## The trap to avoid

The most expensive mistake in the whole audit is **"fix the ad" for a booking or sales leak.** If
qualified leads aren't getting booked, no new creative helps — the leak is speed-to-lead, the
handoff, or the calendar. If shows aren't closing, that's the sales conversation or the offer, not
marketing at all. Read the map before recommending a single creative change.
