# Blueprint math — the Next-Hire Number chain

Source: `kits/00-backlog-blueprint.md` (the Blueprint), section "The numbers that matter."
This file holds the exact formula chain, the rounding rule, and one worked example. The example
uses made-up round numbers to teach the method — **it is illustrative, not any real contractor's
figures.**

---

## The formula chain

```
Jobs needed / month        = Monthly revenue goal ÷ Average ticket
Qualified inspections / mo = Jobs needed ÷ Close rate        ← this is the Next-Hire Number
```

- **Jobs needed** = how many sold jobs it takes to hit the monthly goal.
- **Qualified inspections / month** = how many qualified appointments must be booked to sell that
  many jobs at your real close rate. The Blueprint calls this the **Next-Hire Number** — it is
  also your monthly appointment target.

**Backlog rule:** keep **3–6 weeks** of sold work on the board. Under 3 = feast/famine risk and
idle crews; over 6 = lead times too long, capacity is the bottleneck.

## Rounding rule (so a contractor can reproduce it exactly)

1. **Jobs needed** — divide, then **round up** to a whole job. You can't sell a fraction of a job
   and you must cover the goal, so a remainder always rounds up.
2. **Next-Hire Number** — divide jobs needed by the close rate, then **round up** to a whole
   inspection. You can't book a fraction of an appointment.

This is the Blueprint's own published method. Check it against the Blueprint's worked example
below: it reproduces the Blueprint's numbers exactly.

## Worked example (ILLUSTRATIVE — not a real contractor)

```
Monthly revenue goal:  $250,000
Average ticket:        $15,000
Close rate:            35%

Jobs needed  = $250,000 ÷ $15,000 = 16.67  → round up → 17 jobs/month
Next-Hire #  = 17 ÷ 0.35          = 48.57  → round up → 49 qualified inspections/month
```

So this illustrative contractor needs **49 qualified inspections booked every month** to keep an
estimator busy enough to safely hire the next one. (These are teaching numbers — your plan uses
your own.)

## Deriving current sold jobs and revenue run-rate (when current revenue isn't given)

If the intake has appointments booked and a close rate but not current monthly revenue, you can
estimate where the business is **today** (label it as an estimate, not a measured number):

```
Current sold jobs / mo  ≈ Qualified inspections booked × Close rate
Current revenue run-rate ≈ Current sold jobs × Average ticket
Gap to goal              = Monthly revenue goal − Current revenue run-rate
```

Caveat to state in the plan: this assumes booked inspections actually run (show rate is a
separate Monday number — if it isn't tracked, say so). Never present the estimate as a fact.

## Marketing-spend health (Blueprint rule 6)

Compare monthly marketing spend to the revenue goal:

- **8–12% of revenue** to *maintain* current volume
- **10–18%** to *grow*
- **18–25%** to *expand* (new territory / step-change)

Report where the contractor's spend % lands against these bands. It is a health check, not a
target to force.

## What this file does NOT do

- It does not invent a number when an input is missing. If goal, ticket, or close rate is unknown
  or contradictory, the chain cannot run — say so and name the missing input.
- It does not judge channels by cost per lead. Channel quality is judged by **cost per sold job**
  (`channel-benchmarks.md`).
