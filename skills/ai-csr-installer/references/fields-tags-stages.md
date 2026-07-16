# Fields, tags, and stages — the data skeleton the workflows key off

Source: `kits/01b-ai-csr.md`, build steps 1–4. Build these BEFORE the agent and workflows —
everything downstream references them. Order: fields → custom values → tags → pipeline → agent →
workflows. Workflows go last because they reference everything else.

---

## 1 · Contact custom fields (~18)

Create these in Settings → Custom Fields. `name` / `phone` / `email` already exist — don't
duplicate them.

| Field | Type | What lands here |
|---|---|---|
| First Message | Text | Lead's first inbound message, verbatim |
| Full Convo | Large text | Whole conversation, for the estimator brief |
| Notes | Large text | Plain-English project summary |
| Location | Text | City / area as the homeowner stated it |
| Project Type | Text | Extracted service type |
| Project | Single option | Options = the contractor's 4 project types |
| UTM Source / Campaign / Medium / Content | Text ×4 | Which ad produced this lead |
| FBCID | Text | Ad click ID for conversion tracking |
| Revenue | Money | Optional: closed job value |

**Done when:** all ~18 fields exist and none duplicate the standard fields.

## 2 · Custom values (the business facts)

The prompts read these; you never edit the prompts. Fill every one from the contractor's profile —
see `agent-prompts.md` for the full list. **Done when every value is filled — zero placeholders.**

## 3 · Tags (lowercase, spelled exactly — the automations key off them)

Nine core tags:

`fb lead` (first inbound, starts tracking) · `qualified` (passed all gates) · `ready for transfer`
· `transferred` · `needs review` · `ai dq` (bot disqualified) · `stop bot` (kill switch: human took
over) · `booked` · `"quote"` (asked for pricing).

Optional, for cleaner reporting: `dq-out-of-area` · `dq-not-owner` · `dq-renter` ·
`dq-service-mismatch`.

**Critical rule:** `qualified` is added AFTER the gates pass, never at first contact. Tagging
`qualified` on the first message inflates your numbers and mis-trains the ad account.

**Done when:** all 9 core tags exist, lowercase, spelled exactly.

## 4 · The "Conversation Outcomes" pipeline (7 stages)

One pipeline, seven stages — every conversation ends somewhere visible, no lead ever evaporates:

**Pending · Needs Review · Transferred · Out of Scope · Out of Area · Not Interested · Ghosted.**

**Done when:** the pipeline exists with all 7 stages.

## 5 · The calendar (optional but recommended)

Create an "[Estimate / Inspection]" calendar with the estimator's **true** availability — only
offer times you honor, because fake availability kills trust. This lets a validated handoff end in a
booked slot instead of "our estimator will reach out."

> **Vocabulary note:** use the word the trade uses. Foundation / waterproofing / septic book a free
> **inspection**; window / door replacement books a free **estimate** or in-home consultation. The
> skill matches the contractor's niche — it does not force "inspection" onto a replacement trade.

## The build-order rule (why this file comes first)

Fields → custom values → tags → pipeline → agent → workflows. If you build workflows before the
fields and tags exist, they reference things that aren't there and silently fail. The data skeleton
is boring and it is the foundation — get it exact.
