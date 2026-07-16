# The ledger, spend-first ranking, and honest attribution

Source: `kits/02-data-engine.md` (the Data Engine), build steps 1–3 and "Read attribution honestly."
This file defines the ledger layout, the spend-first ranking rule, and the unattributed-bucket rule
that keeps this skill from ever inventing a channel split.

---

## The ledger layout (one row per creative per week)

The ledger is one row per creative per week, so you know WHICH video/ad produced the sold jobs.
Columns:

```
Week · Campaign · Creative · Spend · Inquiries · Leads · Qualified · Booked · Showed · Sold ·
Revenue · CPI · CPL · CPQL · CPBI · Show% · Close% · ROAS · Cost per SOLD job
```

Rename everything so a human can read it later (kit's naming convention):
- Campaign: `[Market] - [Niche] - [Offer] - [Month Year]`
- Ad set: `[Market] - [Audience] - [Budget] - [Version]`
- Ad: `[Problem] - [Creative Type] - [Version]`

The 60-second test: pick any sold job from last month and name the exact ad that created it in under
60 seconds. If you can't, the plumbing is broken — fix tracking before trusting any channel
comparison.

## Rank paid channels by SPEND FIRST (hard boundary)

The channel comparison table is ordered by **spend, highest first**. The biggest bets get read
first, every week — a cheap channel with tiny spend never sits above the channel eating most of the
budget. Within that spend-first order, the **decision column is cost per sold job**; CPBI is shown
but labeled an operational intermediate (see `references/funnel-and-formulas.md`).

Rationale: the fastest way to waste money is to celebrate a cheap-but-tiny channel while the
highest-spend channel quietly bleeds. Spend-first ordering puts the money that matters at the top.

## Never invent attribution — the unattributed bucket (hard boundary)

Read attribution honestly. **Last touch** tells you what closed the loop, not that it worked alone —
a homeowner may see the truck, a neighbor's yard sign, three Reels, and a mailer before calling the
Google Business number. Record the final source and any known assisted touches. Keep one
**permanent first-source field** in the CRM; never overwrite the first source when a later touch
arrives.

**The rule this skill never breaks:** a lead whose source is missing, blank, or unreadable goes in
the **unattributed** bucket. It is:
- counted in totals (so nothing disappears),
- **never** assigned to a channel by guess, by lead-mix ratio, or by "it was probably Meta."

An honest "6 leads unattributed — fix source tagging" is worth more than a fabricated split that
sends next month's budget to the wrong channel. If the unattributed bucket is large, that *is* the
finding: the tracking is broken, and that's the first fix — surface it, don't paper over it.

A lead-source **percentage mix** ("Meta 40% / referrals 20%") is share of *leads*, not spend and not
sold jobs. It cannot produce a per-channel cost per sold job. If sold-jobs-by-channel isn't in the
export, report what you can attribute, park the rest in the unattributed bucket, and say the
per-channel cost per sold job is `(unknown — needs sold jobs tagged by source)`.

## Diversification note (context)

Scale one profitable channel in one concentrated geography until frequency rises, lead quality
falls, or the cost per sold job degrades — then add the next channel. Don't dilute budget across a
huge map. (This is context for the Friday calls, not a spend instruction this skill executes.)
