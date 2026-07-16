# Backlog Planner — Install & Use

Turn your revenue goal into one page: how many qualified appointments you need each month, whether
it's safe to make your next hire, and a 90-day plan to get there — all from your own numbers, every
calculation shown.

**Install order: 1 of 7.** Part of the **St. Pierre Contractor Skill Library**. Free to install and
use in your own contracting business. No resale — see the library's `LICENSE.md`.

---

## What you need first

- Your `contractor-profile.md` and `MY-NUMBERS.md` filled in (templates are in the library's
  `shared-intake/` folder). Fill these once; every skill in the library reuses them.
- The numbers under **What it asks for** in `SKILL.md`: revenue goal, average ticket, close rate,
  appointments booked, backlog weeks, crew capacity, marketing spend. Unknown numbers are fine —
  leave them blank and the skill produces a clearly-marked partial result. It never guesses.

## Install into Claude Code

Skills live in a `skills/` folder Claude Code reads automatically.

- **Just this project:** copy this folder into `.claude/skills/` inside your project:
  ```
  your-project/.claude/skills/backlog-planner/
  ```
- **Every project (personal):** copy it into your home skills folder:
  ```
  ~/.claude/skills/backlog-planner/
  ```
Keep the folder name exactly `backlog-planner`. Also copy the library's `shared-intake/` folder so
the skill can read your profile and numbers. Start a new Claude Code session and the skill is
available.

## Install into Codex

1. Copy this folder into your Codex skills directory:
   ```
   .agents/skills/backlog-planner/
   ```
2. Copy the library's `shared-intake/` templates alongside your other project files and fill them
   in.
3. Add one pointer line to your `AGENTS.md` so Codex knows the skill exists:
   ```
   - Skill: backlog-planner — turns your numbers into an appointment target, hire verdict, and 90-day plan. See .agents/skills/backlog-planner/SKILL.md
   ```
4. Start a new Codex session. The skill triggers on the phrases in `SKILL.md`.

## Sample first prompt

> "Run my backlog numbers and tell me if it's safe to hire."

Other phrasings that trigger it: "how many appointments do I need to hit my goal?", "what are my
numbers?", "can I afford another crew?", "build my 90-day plan."

The skill reads your profile and numbers, asks for anything missing one question at a time, then
writes `backlog-plan.md`.

## Inputs

| Input | Where it comes from | If unknown |
|-------|---------------------|------------|
| Shared profile | `contractor-profile.md` | fill what you can |
| Revenue goal, ticket, close rate | `MY-NUMBERS.md` | required for the target — if any is missing/contradictory, the skill marks the result incomplete and asks |
| Appointments booked, backlog weeks, crew capacity | `MY-NUMBERS.md` | leave blank → that leg of the verdict is marked unconfirmed |
| Marketing spend + lead sources | `MY-NUMBERS.md` | blank → cost-per-sold-job section is skipped/partial |

## Outputs

- **`backlog-plan.md`** — a single keepable plan with six sections: your numbers, monthly
  appointment target (Next-Hire Number), cost per sold job, hire-or-fix-first verdict, the
  Blueprint's Monday 7 scoreboard, and a 90-day plan naming the one constraint to fix first.

See `examples/sample-output-plan.md` for a full finished plan. All outputs are local files or
on-screen results. **Nothing is sent, spent, published, or connected.**

## Uninstall

- **Claude Code:** delete the `backlog-planner/` folder from `.claude/skills/` or
  `~/.claude/skills/`.
- **Codex:** delete `.agents/skills/backlog-planner/` and remove its pointer line from `AGENTS.md`.

Removing this skill never affects the others — each folder is self-contained (it reads only its own
files plus the shared `contractor-profile.md` / `MY-NUMBERS.md`).
