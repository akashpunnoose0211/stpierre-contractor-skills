# The scoreboard plan — two views, two Monday-7 lists, one decision metric

Source: `kits/05-ai-os.md`, build step 5 (the two views) and the Blueprint / Data-Engine scoreboard
definitions. The brain's payoff is a self-updating scoreboard nobody fills in by hand. This skill
plans it — a builder creates the views.

---

## The two views (plans — a builder runs the SQL)

A view is a saved query that behaves like a live table: define it once, it recomputes every time
anyone opens it.

- **`weekly_funnel`** — per creative, per week: spend, inquiries, leads, qualified, booked, and the
  cost-per math (cost_per_lead, cost_per_qualified, cost_per_booked_inspection), with divide-by-zero
  guards. This is the per-creative ledger the Data Engine Auditor reads weekly.
- **`monday_numbers`** — the weekly roll-up: spend, inquiries, leads, qualified, booked, cost/lead,
  cost/qualified. This week on top, last week under it.

**Done when (the builder's test):** both views open and fill with real numbers the moment the syncs
run — nobody "updates the report."

## The two Monday-7 lists — present BOTH, labeled (do not blend)

Two different "7 Monday numbers" lists exist across the kits. They overlap only partially. **The
plan presents both by name and never merges them into one unlabeled list.**

**A · The Blueprint's Monday 7 (business scoreboard)** — the owner's strategic read (source:
`kits/00-backlog-blueprint.md`):
1. Qualified inspections/estimates booked
2. Inspections/estimates completed (show rate)
3. Sold jobs + close rate
4. Average ticket vs last 4 weeks
5. Weeks of sold backlog
6. Crew capacity vs sold work
7. **Cost per sold job, by channel**

**B · The funnel 7 (marketing scoreboard)** — the `monday_numbers` view, the weekly operating read
(source: `kits/04-ops-engine.md` / `kits/05-ai-os.md`):
1. Spend
2. Inquiries
3. Leads
4. Qualified
5. Booked
6. Cost/lead
7. Cost/qualified

The plan builds view **B** directly (it's the SQL). It names view **A** as the business scoreboard
the owner reads alongside it — sourced from `bookings` + `jobs` once those tables fill — and labels
which is which. A contractor reading both should never think they are the same seven numbers.

## The one decision metric: cost per SOLD job

- **Cost per sold job** (all-in channel cost ÷ sold jobs from that channel) is the metric that
  decides which channel to fund. It is the headline of the business scoreboard (list A #7).
- **Cost per booked inspection (CPBI)** — `cost_per_booked_inspection` in `weekly_funnel` — and
  cost/lead, cost/qualified are **operational intermediates**: useful weekly, but **not** how you
  decide where the money goes. The plan labels them as intermediates so no one reads CPBI as the
  channel-funding metric.

> Both are valid at different cadences — the Blueprint's cost-per-sold-job is strategic/channel
> choice; the funnel's cost-per-booked is weekly operating. Keep the terms distinct and labeled.
> (This tension is flagged to Akash in the build report as a candidate copy fix in the source book —
> the skill does not silently pick a side.)

## Two ways the team sees it

1. **Zero-build:** Supabase's Table Editor lists views next to tables; the team opens `weekly_funnel`
   Monday morning. Fine for the first few months.
2. **Hosted page:** a simple page that reads the view through a **read-only key** with row-level
   security on — so the crew sees the scoreboard at a URL without touching the database. A key
   embedded in a page is public by definition: read-only role only, never the master key.
