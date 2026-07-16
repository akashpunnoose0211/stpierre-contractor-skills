# The five-table data plan

Source: `kits/05-ai-os.md`, build step 1. The brain starts as ONE Postgres database (hosted on
Supabase) with five tables. Don't over-design — five tables are enough to start, and the schema
grows as real data arrives. This file is the plan; the skill never runs the SQL.

---

## The rule these five tables serve

- **Data lives in ONE place.** Tools keep their own working copies; the database is the source of
  truth. Swap any tool later — the brain stays.
- **The AI is the interface, not another silo.**

## The five tables (and what each answers)

| Table | One row per | Answers |
|---|---|---|
| `contacts` | every person who ever inquires | who came in, from which ad, where they are in the pipeline |
| `conversations` | what was said, per channel | "why did this lead go cold?" |
| `ad_results` | one ad, one day | spend finally lives with the leads it produced |
| `bookings` | every inspection/estimate on the calendar | did they show, who ran it, what happened |
| `jobs` | signed work | where revenue joins the funnel |

## The starter schema (plan — a builder runs this, not this skill)

```sql
CREATE TABLE contacts (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  crm_id text UNIQUE,          -- this contact's ID in your CRM
  name text, phone text, email text, zip text,
  source text,                 -- ad, referral, search...
  utm_campaign text, utm_content text,
  tags text[],                 -- qualified, DQ reason, booked...
  stage text,                  -- current pipeline stage
  created_at timestamptz DEFAULT now(),
  updated_at timestamptz DEFAULT now()
);

CREATE TABLE conversations (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  contact_id bigint REFERENCES contacts(id),
  channel text,                -- sms, chat, email, phone
  transcript text,
  started_at timestamptz
);

CREATE TABLE ad_results (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  day date, campaign text, adset text, ad text,
  creative text,               -- which video / photo ran
  spend numeric(10,2), impressions integer, clicks integer,
  inquiries integer, leads integer, qualified integer, booked integer
);

CREATE TABLE bookings (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  contact_id bigint REFERENCES contacts(id),
  booked_for timestamptz, showed boolean,
  estimator text,
  outcome text                 -- sold, quoted, no-show, rescheduled
);

CREATE TABLE jobs (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  contact_id bigint REFERENCES contacts(id),
  sold_at date, contract_value numeric(12,2),
  service_line text,           -- adapt to the contractor's lines
  crew text,
  status text                  -- sold, scheduled, in-progress, complete
);
```

**Done when (the builder's test):** the SQL runs with "Success. No rows returned" and all 5 tables
show in Supabase's Table Editor.

## Adapt to the contractor's tools (what the skill fills in)

- **`contacts.crm_id`** maps to the contactID in *their* CRM (GoHighLevel by default). If the CRM is
  "none," this table has no upstream source yet — mark it `(unknown — no CRM to sync)` and name
  "get a CRM" as the first prerequisite. Do not invent a sync against a tool that doesn't exist.
- **`jobs.service_line`** is filled with the contractor's actual lines (foundation / waterproofing /
  crawl space; or windows / patio doors / entry doors; or pumping / installs / drain-field).
- **`ad_results`** columns stay the same whatever the ad platform; the *recipe* that fills them
  changes (see `three-sync-recipes.md`).
- If a source tool is missing (no ads platform, no webhook-capable payment tool), the corresponding
  table still exists in the plan but its recipe is a labeled gap — never a fabricated connection.

## The one design mistake to avoid

Over-designing the schema. Five tables are enough; the system grows the schema as real data
arrives. And **data first, automations last** — most failed "AI transformations" wire automations to
scattered, dirty data before anything is centralized.
