# The six-workflow build sheet

Source: `kits/01b-ai-csr.md`, build steps 8–13. Six small automations sit around the one agent.
Build them last (they reference the fields, tags, pipeline, and agent) and **keep every one in
draft until the nine-lead test passes.**

---

## WF 1 — New-Lead Tracking (catch the first message, filter the junk)

- **Trigger:** customer replied AND contact does NOT have tag `fb lead`.
- **Steps:** (1) add `fb lead`; (2) an AI step classifies the first message — real inquiry vs
  accidental tap / sticker / spam; (3) if real: save First Message + UTM source/campaign/medium/
  content + FBCID to the contact fields (do NOT add `qualified` here); (4) if junk: end quietly, no
  tag, no follow-up.
- **Done when:** a junk message gets no tags; a real one logs First Message + attribution.

Why: ad traffic sends accidental taps. Without this filter, your lead numbers lie.

## WF 2 — Qualified → Tracking Event

- **Trigger:** tag `qualified` added.
- **Steps:** (1, optional) fire your ad-platform conversion event with **your own** pixel/dataset
  credentials — tells the algorithm which clicks became qualified leads; (2) create an opportunity
  in "Conversation Outcomes," stage = Pending.
- **Done when:** `qualified` creates a Pending opportunity (and fires the pixel event, if connected).

Leave the pixel step off at first if you just want intake working.

## WF 3 — Auto Transfer (the big one)

- **Trigger:** the agent completes a validated handoff (phone + zip + area all confirmed).
- **Steps:** (0) stop the bot for this contact; (1–5) the five extraction AI steps
  (`agent-prompts.md`); (6) write each result to the contact fields; (7) add `ready for transfer`;
  (8) run the **ready-to-transfer QA gate as the LAST step** — YES → tag `transferred`, move
  opportunity to Transferred, notify the team; NO → tag `needs review`, move to Needs Review.
- **Done when:** a validated handoff fills all fields, passes QA, lands as Transferred, team
  notified. A lead with any missing / junk field routes to Needs Review, never to the estimator.

The clean-transfer standard: the estimator opens the app and dials from a one-line brief — name,
phone, zip (in area), project, notes, any scheduling preference — never scrolling a 40-message
thread.

## WF 4 — Manual Transfer

- **Trigger:** internal "Lead Transfer" form submitted (create this form; the team fills it when
  they qualify a lead by hand or rescue one).
- **Steps:** add `transferred` → log the transfer → notify the estimator with the full brief.
- **Done when:** a manual form submission notifies the estimator with the same clean record a
  bot-qualified lead gets. (Otherwise your reporting splits in two.)

## WF 5 — AI Disqualify

- **Trigger:** the agent ends a conversation as out-of-area / bad fit.
- **Steps:** deactivate the bot for this contact → add `ai dq` (plus an optional `dq-*` tag) → move
  the opportunity to Out of Area / Out of Scope.
- **Done when:** a bot DQ lands in the right pipeline stage with the bot off. DQ'd leads never touch
  the estimator's calendar — and they teach you what your ads attract.

## WF 6 — Speed-to-Lead Cascade (form/booking leads with a phone number)

- **Trigger:** new form or booking-page lead. (DM leads get the AI CSR instead.)
- **Sequence:** instant text at **0 sec** → call task within **5 min** (same number) → text at
  **+5 min** (with the booking link) → second call at **+1 hr** → text at **+1 day** → final text at
  **+3 days**. Every branch cancels on tag `booked`.
- **Done when:** a test form lead gets the instant text and a 5-minute call task, and booking
  cancels all branches.

## The go-live gate (build step 15)

Only after the nine-lead test passes (`nine-lead-qa-and-rescue.md`): flip all six workflows from
draft to publish, delete test contacts so they don't pollute reporting, confirm exactly ONE primary
agent is live, and name the daily owner of the Needs Review queue.
