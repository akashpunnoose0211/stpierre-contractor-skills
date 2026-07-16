# Booking Engine Builder — Install & Use

Turn your services, exclusions, service area, calendar, and contact rules into the complete path
from a homeowner's first message to a qualified inspection on your calendar: a business-facts sheet,
a qualification flow, the exact follow-up ladder, a post-quote sequence, a 60-second rescue play,
and a nine-lead test — every piece a build sheet or a draft **you** install.

**Install order: 2 of 7.** Part of the **St. Pierre Contractor Skill Library**. Free to install and
use in your own contracting business. No resale — see the library's `LICENSE.md`.

---

## What you need first

- Your `contractor-profile.md` and `MY-NUMBERS.md` filled in (templates are in the library's
  `shared-intake/` folder). Fill these once; every skill in the library reuses them.
- The inputs under **What it asks for** in `SKILL.md`: services, **exclusions**, service area, a
  real calendar to connect, your estimator's phone line, and your CRM choice. Unknown items are
  fine — leave them blank and the skill produces a clearly-marked partial result. It never guesses.
- Exclusions, service area, a real calendar, and a contact line are load-bearing: without them the
  skill returns an INCOMPLETE build and tells you exactly what to bring back.

## Install into Claude Code

Skills live in a `skills/` folder Claude Code reads automatically.

- **Just this project:** copy this folder into `.claude/skills/` inside your project:
  ```
  your-project/.claude/skills/booking-engine-builder/
  ```
- **Every project (personal):** copy it into your home skills folder:
  ```
  ~/.claude/skills/booking-engine-builder/
  ```
Keep the folder name exactly `booking-engine-builder`. Also copy the library's `shared-intake/`
folder so the skill can read your profile and numbers. Start a new Claude Code session and the skill
is available.

## Install into Codex

1. Copy this folder into your Codex skills directory:
   ```
   .agents/skills/booking-engine-builder/
   ```
2. Copy the library's `shared-intake/` templates alongside your other project files and fill them in.
3. Add one pointer line to your `AGENTS.md` so Codex knows the skill exists:
   ```
   - Skill: booking-engine-builder — builds your inquiry-to-calendar path (facts sheet, qualification flow, follow-up ladder, post-quote rail, rescue, 9-lead test). See .agents/skills/booking-engine-builder/SKILL.md
   ```
4. Start a new Codex session. The skill triggers on the phrases in `SKILL.md`.

## Sample first prompt

> "Help me build a booking and follow-up system for my inspections."

Other phrasings that trigger it: "set up my follow-up sequence," "my leads go cold — build my
intake," "how should I follow up on a quote?", "set up speed-to-lead."

The skill reads your profile, asks for anything missing one question at a time, then writes
`booking-engine-build.md`.

## Inputs

| Input | Where it comes from | If unknown |
|-------|---------------------|------------|
| Services + symptoms | `contractor-profile.md` | required for the facts sheet |
| **Exclusions** + renter/owner rule | `contractor-profile.md` | **load-bearing** — blank → INCOMPLETE build, skill asks |
| Service area (zips/radius) | `contractor-profile.md` | load-bearing — vague → area gate can't run, skill asks |
| Estimator's phone line, channels, CRM | `contractor-profile.md` / `MY-NUMBERS.md` | blank → cascade/CRM sections marked partial |
| A real calendar to connect | you connect it | not connected → listed as a required build step |
| Financing terms | `contractor-profile.md` | only used if you actually offer them; never invented |

## Outputs

- **`booking-engine-build.md`** — a single keepable build with eight sections: your business facts,
  qualification flow, follow-up ladder, speed-to-lead cascade, post-quote sequence, 60-second rescue
  play, nine-lead test + go-live checklist, and standards + companion note.

See `examples/sample-booking-engine-build.md` for a full finished build. **Every message is a draft
you install — nothing is sent, published, or turned live by the skill.**

## Companion skill

This skill builds the **human-operable booking path** (Chapter 1 Part A). The AI receptionist's own
settings — its wait time, message ceiling, agent prompts, extraction prompts, and FAQ brain
(Chapter 1 Part B) — are built by **`ai-csr-installer`**. Build this booking path first; add the bot
layer with that skill.

## Uninstall

- **Claude Code:** delete the `booking-engine-builder/` folder from `.claude/skills/` or
  `~/.claude/skills/`.
- **Codex:** delete `.agents/skills/booking-engine-builder/` and remove its pointer line from `AGENTS.md`.

Removing this skill never affects the others — each folder is self-contained (it reads only its own
files plus the shared `contractor-profile.md` / `MY-NUMBERS.md`).
