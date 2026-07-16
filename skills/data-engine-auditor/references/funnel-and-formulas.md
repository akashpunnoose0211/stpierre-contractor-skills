# The six funnel stages + the formulas (and which number decides)

Source: `kits/02-data-engine.md` (the Data Engine), sections "The numbers that matter" and build
step 1. This file holds the exact stage definitions, the formula list, and the rule about which
number a funding decision actually rests on. Formulas are shown so a contractor can hand-check every
cell.

---

## The six funnel stages (six, not five)

The INQUIRY→LEAD split is where DM campaigns live or die — keep them separate.

| Stage | Definition |
|---|---|
| INQUIRY | A conversation started (real or accidental) |
| LEAD | Contact info captured (phone or email in hand) |
| QUALIFIED | Passed the gates: right service, right area, real symptom, homeowner, phone + zip captured |
| BOOKED | On the estimator's calendar with a time (a "booked inspection"; in replacement niches, a booked in-home **estimate**) |
| SHOWED | Estimator ran the inspection/estimate |
| SOLD | Signed job + contract value |

## The formulas (per creative per week)

```
CPI  = Spend / Inquiries
CPL  = Spend / Leads
CPQL = Spend / Qualified
CPBI = Spend / Booked          ← the kit's weekly headline (operational intermediate here)
Show% = Showed / Booked
Close% = Sold / Showed
ROAS = Revenue / Spend
Cost per SOLD job = Spend / Sold jobs      ← the DECISION metric
```

Organic channels (referral, GBP) carry little or no ad spend, so their cost-per-X is ~$0 by nature —
expected, not an error. Report their volume and close rate; don't rank them against paid on cost.

## Which number decides (the hard boundary)

- **Cost per SOLD job is the decision metric.** Fund and cut channels by cost per sold job — all-in
  channel cost ÷ sold jobs from that channel.
- **CPBI is an operational intermediate.** It is the Data Engine's weekly headline and a fast pulse,
  but it counts *booked inspections*, not *sold jobs*. Show it, label it "operational," and never
  let a fund/cut call rest on it alone. A channel can have a great CPBI and a terrible cost per sold
  job if those bookings don't close.
- **Judge a week on the whole row, never one cell.** "$12 inquiries" or a cheap CPL means almost
  nothing without the Sold and Revenue columns. The kit's worked benchmark week proves it:

```
$1,050 spend → 90 inquiries ($12 ea) → 42 leads ($25 CPL) → 19 qualified ($55 CPQL)
→ 11 booked ($95 CPBI) → 8 showed (73% show) → 3 sold @ $8,000 = $24,000 revenue (≈23× spend)
```
Judge that week on "90 conversations at $12" alone and you know almost nothing — the sold-job and
revenue columns are what tell you it worked. (Illustrative kit benchmark, not a contractor's numbers.)

## Rounding / display

Show money to whole dollars or cents as the data warrants; show rates to one decimal. Always print
the inputs next to the result (e.g. `CPBI = $2,000 ÷ 4 = $500`) so the contractor can reproduce it.
When a denominator is zero (0 sold, 0 booked), say `n/a` and name why — never divide-by-zero into a
fake number.
