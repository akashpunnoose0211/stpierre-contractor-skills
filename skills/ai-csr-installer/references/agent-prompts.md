# The prompts — personalize the custom values, never the prompt text

Source: `kits/01b-ai-csr.md`, build steps 6, 7, 10, and 12. The prompts below are the kit's exact
wording. **You never edit the prompt bodies.** Personalization happens in the custom-values table —
the prompts read those merge tags (`{{custom_values.x}}`) at run time. Fill every value from the
contractor's facts; leave the prompt text alone so it stays tested and safe.

---

## How personalization works (the rule that keeps this safe)

The bot's behavior lives in the **custom values**, not the prompt text. To make the bot say the
right services, exclusions, and areas, you fill the values below — you do NOT rewrite the prompts.
This is why the prompts are safe to reuse across every contractor and every trade.

Fill these from `contractor-profile.md`. Leave zero placeholders — a `[PLACEHOLDER]` left in is the
top way a bot embarrasses a company:

| Custom value | Fill from | Note |
|---|---|---|
| `business_name` | Company name | Exactly as homeowners know it |
| `business_phone` | The line the estimator calls from | — |
| `niche` | Primary niche | e.g. "foundation repair" |
| `website_url` | Website | Or leave blank if none |
| `service_areas` | Service area | Cities, zips, or radius — specific enough to gate |
| `service_area_exclusions` | No-go areas | Or blank |
| `kb_services` | Services sold | The margin-first list |
| `kb_problems` | Symptoms fixed | What a homeowner would describe |
| `kb_exclusions` | Jobs refused | **Never leave blank — the #1 embarrassment risk** |
| `project_type1`–`project_type4` | Top 4 project types | The 4 tags leads sort into |

## The three agent prompts (paste verbatim, merge tags intact)

**Prompt 1 — Agent personality** (identity + voice): establishes the bot as the page admin, not the
contractor; two-sentence casual style; the emoji/exclamation rules; "never fabricate business
details"; the attachment and scheduling-preference handlers.

**Prompt 2 — Agent instructions** (business facts): `business_name`, `business_phone`,
`website_url` — the three merge tags the bot references when identifying itself.

**Prompt 3 — Agent goal** (the qualification logic): the full gate logic — interested-lead opener,
not-service-related stop, SERVICE FIT (against `kb_services` / `kb_problems` / `kb_exclusions`),
UNIVERSAL EXCLUSIONS (new construction / mobile homes / renters / DIY all END), AREA FIT (against
`service_areas` / `service_area_exclusions`), CONTACT COLLECTION (one message, only what's missing),
VALIDATION (phone = 10 digits, zip = 5 digits, email fallback if phone refused), HANDOFF (only when
phone + zip + area all true), after-handoff deferral, and the company-confusion line.

> Copy the exact bodies of these three prompts from `kits/01b-ai-csr.md` build step 6 when you write
> the build sheet. They are reproduced there in full. This reference names their structure so the
> skill knows what each prompt does and never rewrites the logic.

## The FAQ brain (build step 7)

Load only facts that change routing or calm a nervous homeowner — never the whole website (a fat KB
makes the bot ramble). Personalize each standard behavior from the contractor's **common
questions**:

- "How much does it cost?" → never quotes; defers to the free [estimate]; tag `"quote"`.
- "Is [this symptom] serious?" → never diagnoses; offers the free look.
- "Licensed / insured?" / "How long in business?" → answers ONLY if the fact is in the KB; else
  defers.
- "Do you do [service]?" → answers from `kb_services` / `kb_exclusions`.
- "Do you serve [town]?" → answers from `service_areas`; unknown town → asks for zip, never guesses.
- "Is this a bot?" → "I'm a real person!" then back to intake.
- "What financing do you offer?" → only what's in the KB, or defers. Never invents terms.

## The five extraction prompts (build step 10, verbatim)

One AI step each, run at handoff to fill the estimator's brief: **EXTRACT PHONE** (strip to 10
digits, E.164), **EXTRACT ZIP** (5 digits, never override a stated zip), **EXTRACT PROJECT TYPE**
(from the customer's words; never "Other"/blank), **EXTRACT NOTES** (only what the customer said;
no contact info), and **EXTRACT CITY/LOCATION** (as the homeowner stated it). Copy the exact bodies
from the kit's build step 10.

## The ready-to-transfer QA gate (build step 12, verbatim)

The last AI step of Auto Transfer. Returns **YES** only if all are true: conversation not empty; ≥2
distinct customer messages; zip exactly 5 digits; phone exactly 10 digits (or email if refused); no
field contains AI placeholder text ("I'm sorry," "please provide," "not provided," "no phone," "no
location," "cannot extract," "no project"); project type not blank; notes not blank, not a single
generic word, only what the customer actually said. **Any failure → NO, name the failed condition,
route to Needs Review.** Copy the exact body from the kit's build step 12.
