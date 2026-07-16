# The three connection recipes — as plans, never credentials

Source: `kits/05-ai-os.md`, build steps 2–4. Three sync jobs feed the brain: CRM, ads, payments.
This skill writes each as a **plan** — trigger, field map, and a verify step — for a builder to
implement. **It requests no credentials, generates no tokens, and connects nothing.** The contractor
supplies keys to their own builder, into a vault, never into this plan.

---

## The rule that keeps every recipe safe: the watermark

Every recipe stores "last successful sync" and asks only for what changed since. A failed run picks
up from the same watermark next time — nothing is lost, and syncs stay cheap. Re-pulling everything
every run is slow, expensive, and breaks.

## Recipe 1 — CRM → `contacts` (the highest-value pipe)

- **Trigger:** every 15 minutes.
- **Steps (plan):** (1) fetch what changed since the watermark from the CRM's "contacts updated
  since" endpoint; (2) map fields; (3) upsert into `contacts` on `crm_id` (insert-or-update — never
  a duplicate); (4) log meaningful tag changes (qualified, DQ, booked) as events. *The starter
  schema has no events table — the plan adds a small `contact_events` (contact_id, tag, happened_at)
  before wiring this.*
- **Field map:**

  | CRM field | Brain column |
  |---|---|
  | Contact ID | `crm_id` |
  | Full name | `name` |
  | Phone / email | `phone` / `email` |
  | ZIP | `zip` |
  | Lead source | `source` |
  | Campaign / creative UTMs | `utm_campaign` / `utm_content` |
  | Tags | `tags` |
  | Pipeline stage | `stage` |

- **Verify step (the builder runs it):** change one test contact in the CRM, wait one 15-minute
  cycle, watch its row update in the brain.
- **If CRM = "none":** this recipe has no source. Mark it `(unknown — no CRM)`; the prerequisite is
  "get a CRM" (or the preloaded GoHighLevel sub-account). Do not design a sync against a spreadsheet.

## Recipe 2 — Ads → `ad_results` (spend meets outcomes)

- **Trigger:** daily at 6am.
- **Steps (plan):** one call to the ads API for yesterday's spend, impressions, clicks, and results,
  broken down per campaign / ad set / ad / creative; insert one row per ad per day into `ad_results`.
- **Verify step:** yesterday's spend in the table matches Ads Manager **to the cent.** If it
  doesn't, the date range or timezone is off — fix that before building anything on top.
- **If no structured ad campaigns** (e.g. occasional boosts only): mark `(unknown — no structured
  ads)`; there is nothing per-creative to pull yet. Name "run structured campaigns" as the
  prerequisite; don't fabricate ad rows.

## Recipe 3 — Payments → `jobs` (revenue joins the funnel)

- **Trigger:** a webhook on every payment / invoice event. No webhooks on the processor? A daily
  pull works too.
- **Field map:** customer → `contact_id` · invoice/contract amount → `contract_value` · what was
  sold → `service_line` · date → `sold_at`. Upsert into `jobs`.
- **Verify step:** one test invoice appears as a job row with the right dollar amount attached to the
  right contact.
- **If payments = checks / Venmo / no webhook-capable tool:** mark `(unknown — no webhook-capable
  processor)`; the prerequisite is an invoicing tool that supports webhooks or a daily API pull. A
  daily manual entry is the interim, flagged as manual.

## Credentials — where they live (and where they never live)

- Keys and tokens live in **one vault** — never in prompts, never in the repo, never in
  screenshots, and never in this plan.
- **Access flows through the team's code workspace, never shared passwords.** Service tokens are for
  automations, not humans.
- This skill never asks for a key. The plan tells the builder *that* a CRM/ads/payments credential
  is needed and where it goes — never *what it is.*

## The recipe mistakes to design against

Automations before centralized data · skipping the per-recipe verify step · no watermark ·
timezone/date-range drift in the ads pull · shipping the master database key into a webpage (a key
in a page is public — read-only role + row-level security, always).
