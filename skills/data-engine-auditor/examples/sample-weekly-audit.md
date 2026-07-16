# Weekly Audit — Hometown Crawl Space Pros (SAMPLE)

> Produced by the Data Engine Auditor skill from `sample-ledger-inputs.md`. Every number shows its
> math so you can check it by hand. Keep this file and re-run it every Friday. **No live action:
> nothing here pauses, launches, or spends. You make the changes in your ad account.**

## 1. Your inputs (confirmed back)

One week, crawl-space encapsulation. Average ticket $10,000, close rate ~40%, 2 crews (~$60K/week).
Paid spend this week: $3,900 (Meta $3,000 + Google LSA $900).

**Unattributed bucket: 5 leads** — no readable source. Counted here, **not** assigned to any
channel. If this bucket grows, fix source tagging first — an honest unattributed bucket beats a
guessed split.

## 2. Weekly ledger (one row per creative)

| Creative | Spend | Inq | Leads | Qual | Booked | Showed | Sold | Revenue | CPI | CPL | CPQL | CPBI* | Show% | Close% | ROAS | **$/sold** |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Meta — Musty crawl | $1,800 | 70 | 28 | 14 | 6 | 5 | 2 | $20,000 | $25.71 | $64.29 | $128.57 | $300 | 83.3% | 40.0% | 11.1× | **$900** |
| Meta — Cold floors | $1,200 | 40 | 12 | 4 | 1 | 1 | 0 | $0 | $30 | $100 | $300 | $1,200 | 100% | 0% | 0× | **n/a (0 sold)** |
| Google LSA | $900 | 18 | 12 | 8 | 5 | 4 | 3 | $30,000 | $50 | $75 | $112.50 | $180 | 80% | 75.0% | 33.3× | **$300** |
| Referral (organic) | $0 | — | 7 | 5 | 4 | 4 | 2 | $20,000 | — | — | — | — | 100% | 50.0% | — | n/a (organic) |
| Google Business (organic) | $0 | — | 5 | 3 | 2 | 2 | 1 | $10,000 | — | — | — | — | 100% | 50.0% | — | n/a (organic) |

\*CPBI (cost per booked inspection) is shown as an **operational intermediate**, not the decision
metric. Fund/cut decisions use **$/sold** (cost per sold job).

## 3. Channel comparison — ranked by SPEND FIRST

Highest spend first. Decision column is **cost per sold job**.

| Rank (by spend) | Channel | Spend | Sold | **Cost per SOLD job (decision)** | CPBI (operational) | ROAS |
|---|---|---|---|---|---|---|
| 1 | Meta — Musty crawl | $1,800 | 2 | **$900** | $300 | 11.1× |
| 2 | Meta — Cold floors | $1,200 | 0 | **n/a — $1,200 spent, 0 sold** | $1,200 | 0× |
| 3 | Google LSA | $900 | 3 | **$300** | $180 | 33.3× |
| — | Referral (organic) | $0 | 2 | n/a (no ad spend) | — | — |
| — | Google Business (organic) | $0 | 1 | n/a (no ad spend) | — | — |

Blended **paid** cost per sold job = $3,900 ÷ 5 sold = **$780**. Read: **Google LSA is your best paid
dollar** ($300/sold, 33× ROAS) even though it's ranked third by spend. **Meta — Cold floors burned
$1,200 for zero sold jobs.** The money is ranked by spend, but the decision is made on cost per sold
job.

## 4. Bottleneck map — where the money leaks

Walk the funnel. The biggest paid leak is **qualified → booked on Meta**: 18 qualified across the two
Meta creatives produced just 7 booked = **38.9%**. Per the map, *high qualified, low booked = speed-
to-lead, handoff, or the calendar* — not creative. Your profile shows a ~20-minute speed-to-lead and
~10% missed calls, which fits: qualified homeowners are slipping between "qualified" and "on the
calendar."

Money at stake: recovering that handoff toward, say, 60% would add roughly 4 more booked/week; at
40% close and $10K ticket that's ~1–2 more sold jobs a week — far more than any creative tweak would
buy. **Fix the booking handoff (see booking-engine-builder / ai-csr-installer), not the ad.**

## 5. Failure log (this week)

| Date | Source | What happened | Missing/wrong | Saved? | Fix |
|---|---|---|---|---|---|
| — | Meta — Cold floors | 12 leads, only 4 qualified, 1 booked, 0 sold | Copy promise vs qualification mismatch — cold-floors hook pulling browsers | mostly no | Watch one more week; if the pattern holds it's a ROTATE |
| — | (tracking) | 5 leads with no source tag | first-source field not stamped on some paths | n/a | Fix source tagging so next week's unattributed bucket shrinks |

Pattern check: no single failure hit 3× yet — nothing is a confirmed system problem this week except
the source-tagging gap. Keep logging.

## 6. Hire-timing trend (context only — verdict deferred)

Break-even math (context): gross profit per inspection ≈ $10,000 × 0.40 × [your gross margin]; at a
45% margin that's ≈ $1,800/inspection, so break-even on a ~$7,500/mo hire ≈ 4/mo and a safe threshold
≈ 8/mo (~2/week). The owner reports booked inspections have been **about even with capacity, not over
it**, most of the last 8 weeks — so the 6–8-week persistence signal is **not** present.

**This is trend context, not a verdict. Take the hire decision to the Backlog Planner**, which checks
Demand (held 4 straight weeks) + Profit + Capacity under its green-light rule. This skill does not
issue a hire call.

## 7. Friday calls — keep / fix / rotate / pause

Ranked by spend, one reason each:

1. **Meta — Musty crawl ($1,800):** **KEEP** — $900/sold and 11× ROAS; your best-spending paid
   creative is profitable.
2. **Meta — Cold floors ($1,200):** **ROTATE** (watch one more week) — high spend, low qualified,
   zero sold; lead quality is the problem, not obvious fatigue yet. Refresh the hook/opening shot,
   keep service/market/offer/lead-path unchanged. If it repeats, **PAUSE**.
3. **Google LSA ($900):** **KEEP** — cheapest cost per sold job ($300), highest ROAS; consider
   whether it can absorb more budget as Meta — Cold floors is reworked.
4. **Referral / Google Business (organic):** **KEEP** — closing well at no ad cost; keep feeding the
   trust lookbook (content-engine-builder) and asking for referrals.

Setup fix carried over: stamp the first-source field on every path so next week's unattributed bucket
shrinks below 5.

---
_This scoreboard takes no live action. It pauses nothing, launches nothing, spends nothing, and
changes no account. Re-run it every Friday._
