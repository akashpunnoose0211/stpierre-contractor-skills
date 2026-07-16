# AI CSR Installer — Install & Use

Turn your business facts into one build sheet: the rules, prompts, fields, tags, pipeline, six
workflows, rescue play, and nine-lead test to stand up an AI receptionist in your CRM — one that
answers Facebook leads in seconds, qualifies through 4 gates, and never quotes, diagnoses, or
pretends to be human. Nothing is built, connected, or published for you — the sheet is yours to run.

**Install order: 3 of 7.** Part of the **St. Pierre Contractor Skill Library**. Free to install and
use in your own contracting business. No resale — see the library's `LICENSE.md`.

**This is Part B.** The AI receptionist sits *inside* a booking system. Build (or at least define)
your booking flow with **Booking Engine Builder (install order 2)** first — this skill assumes those
stages, calendar, rescue owner, and stop rules exist and adds the conversational layer on top.

> **Done-for-you option:** St. Pierre clients get this AI CSR preloaded in a free GoHighLevel
> sub-account — connect Facebook and it captures leads and answers business questions. This skill
> produces the DIY build sheet.

---

## What you need first

- Your `contractor-profile.md` filled in (template in the library's `shared-intake/` folder) —
  especially **services, exclusions, service area, and your top 4 project types.**
- A **CRM with admin access** (GoHighLevel by default; any CRM works — the prompts, gates, and
  tests transfer) and your **Facebook page** ready to connect.
- Your **common questions** (cost, "is this serious?", licensed/insured, financing, areas) so the
  FAQ brain answers or defers correctly.
- Unknown facts are fine — leave them blank. But **exclusions and a specific service area are hard
  gates**: without them the skill produces a clearly-marked INCOMPLETE sheet and asks. It never
  guesses a service, exclusion, or zip.

## Install into Claude Code

Skills live in a `skills/` folder Claude Code reads automatically.

- **Just this project:** copy this folder into `.claude/skills/` inside your project:
  ```
  your-project/.claude/skills/ai-csr-installer/
  ```
- **Every project (personal):** copy it into your home skills folder:
  ```
  ~/.claude/skills/ai-csr-installer/
  ```
Keep the folder name exactly `ai-csr-installer`. Also copy the library's `shared-intake/` folder so
the skill can read your profile. Start a new Claude Code session and the skill is available.

## Install into Codex

1. Copy this folder into your Codex skills directory:
   ```
   .agents/skills/ai-csr-installer/
   ```
2. Copy the library's `shared-intake/` templates alongside your other project files and fill them
   in.
3. Add one pointer line to your `AGENTS.md` so Codex knows the skill exists:
   ```
   - Skill: ai-csr-installer — turns your business facts into a complete AI receptionist build sheet (rules, prompts, fields/tags/stages, six workflows, rescue SOP, nine-lead test). See .agents/skills/ai-csr-installer/SKILL.md
   ```
4. Start a new Codex session. The skill triggers on the phrases in `SKILL.md`.

## Sample first prompt

> "Set up the AI receptionist rules and build sheet for my CRM."

Other phrasings that trigger it: "build my AI CSR," "bot to reply to my Facebook messages," "qualify
my leads automatically," "automate my lead replies."

The skill reads your profile, confirms your booking flow exists, asks for anything missing one
question at a time, then writes `ai-csr-build-sheet.md`.

## Inputs

| Input | Where it comes from | If unknown |
|-------|---------------------|------------|
| Services + symptoms | `contractor-profile.md` | required for the FAQ brain — skill asks |
| **Exclusions** | `contractor-profile.md` | **hard gate** — blank → sheet marked INCOMPLETE |
| **Service area** (zips/radius) | `contractor-profile.md` | **hard gate** — not gateable → INCOMPLETE |
| Top 4 project types | `contractor-profile.md` | skill asks you to pick 4 |
| Calendar availability | you | optional — without it, handoffs end in "we'll reach out" |
| Common questions | you | skill asks; unknown facts default to "defer to estimator" |
| CRM | `contractor-profile.md` | "none" → no platform to build in; skill names the prerequisite |

## Outputs

- **`ai-csr-build-sheet.md`** — one keepable build sheet with six sections: bot rules, intake
  prompts (custom values filled), fields/tags/stages map, six-workflow build sheet, rescue SOP, and
  the nine-lead QA pack that gates go-live.

See `examples/sample-output-build-sheet.md` for a full finished sheet. All outputs are local files.
**Nothing is built, connected, sent, spent, or published** — you (or a VA) follow the sheet, then run
the nine-lead test before going live.

## Uninstall

- **Claude Code:** delete the `ai-csr-installer/` folder from `.claude/skills/` or
  `~/.claude/skills/`.
- **Codex:** delete `.agents/skills/ai-csr-installer/` and remove its pointer line from `AGENTS.md`.

Removing this skill never affects the others — each folder is self-contained (it reads only its own
files plus the shared `contractor-profile.md` / `MY-NUMBERS.md`).
