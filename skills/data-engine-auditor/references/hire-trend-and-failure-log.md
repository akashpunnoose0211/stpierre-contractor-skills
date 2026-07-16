# Hire-timing as TREND CONTEXT (deferred) + the failure log

Source: `kits/02-data-engine.md` (the Data Engine), build steps 6 and 7. Two things live here: the
hire-timing math the Data Engine can *observe*, and the failure log. **The hire decision itself is
not made here** — it belongs to the Backlog Planner. This file exists so the auditor reports the
trend honestly and then hands the verdict to the right skill.

---

## Hire-timing trend — report the trend, DEFER the verdict (hard boundary)

The Data Engine kit carries a Hire Math tab that can compute a break-even and a "safe threshold":

```
Gross profit per inspection = Avg ticket × Close rate × Gross margin
Break-even inspections/mo    = Fully-loaded monthly hire cost ÷ Gross profit per inspection
Safe threshold/mo            = 2 × break-even        (covers ramp + real profit)
```
Always use the **trailing 8-week average** booked inspections, never the best week — the best week is
what makes owners over-hire.

**What this skill does with that:** it reports the **6–8-week persistence trend** as *context* —
"booked inspections have sat above capacity for N of the last 8 weeks" — and computes the break-even
math only to show the trend, clearly labeled. It then **defers the hire verdict to the Backlog
Planner by name**, because the actual green-light rule (Demand held 4 straight weeks + Profit +
Capacity) lives there.

> **Why deferred (a known kit tension, resolved for this library):** the Blueprint's green-light rule
> asks for demand held **4 straight weeks**; the Data Engine's hire-timing note says hire when booked
> inspections sit above capacity for **6–8 weeks straight**. Same idea, two windows. To keep one hire
> answer for the contractor, the **Backlog Planner owns the verdict**; the Data Engine Auditor only
> supplies the 6–8-week persistence as trend context. This skill never prints "safe to hire."

Output wording pattern:
> "Hire-timing trend (context only): booked inspections have run above capacity for X of the last 8
> weeks; break-even ≈ N/mo, safe threshold ≈ 2N/mo. **This is trend context, not a verdict — take the
> hire decision to the Backlog Planner**, which checks Demand (held 4 weeks) + Profit + Capacity."

## The failure log

Log every failure in ~30 seconds. Columns:
```
Date · Lead source · What the system did · What the homeowner said · What was missing/wrong ·
Manual action taken · Was the lead saved? · Fix needed
```
Write the **exact** failure, never "bot failed." Vague logs never become system fixes.

Weekly pattern check:
- **One** failure of a kind = service; rescue the lead and move on.
- **Three** similar = a SYSTEM problem — root-cause it (prompt? missing value? area rule? broken
  trigger? bad source?).
- DQ tags are data too: `dq-out-of-area` spiking = targeting drifted; `dq-renter` spiking = copy is
  attracting the wrong crowd.

The failure log turns repeated mistakes into rules so the contractor never pays for the same failure
twice — but it stays a **log and a recommendation**. This skill writes the entries and the pattern
finding; it changes no live workflow.
