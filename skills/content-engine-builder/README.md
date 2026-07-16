# Content Engine Builder — Install & Use

Turn one upcoming job into a month of proof: a symptom bank and fear map in your homeowners' words,
a shot list for one afternoon of filming, five trust-video scripts, a drafted symptom-first ad, an
organic posting plan, and the fake-lead checklist to run before you spend a dollar. Drafts only —
nothing is published or spent.

**Install order: 5 of 7.** Part of the **St. Pierre Contractor Skill Library**. Free to install and
use in your own contracting business. No resale — see the library's `LICENSE.md`.

---

## What you need first

- Your `contractor-profile.md` and `MY-NUMBERS.md` filled in (templates are in the library's
  `shared-intake/` folder). Fill these once; every skill in the library reuses them.
- The inputs under **What it asks for** in `SKILL.md`: your one niche, your one market, your
  profitable services, the homeowner symptoms you fix, the proof assets you have, and one upcoming
  real job you can film. If you can't name a single niche, a single market, or a real upcoming job,
  that's fine — the skill produces a clearly-marked partial plan and tells you what to bring back.
  It never invents a market, a symptom, or a review.

## Install into Claude Code

Skills live in a `skills/` folder Claude Code reads automatically.

- **Just this project:** copy this folder into `.claude/skills/` inside your project:
  ```
  your-project/.claude/skills/content-engine-builder/
  ```
- **Every project (personal):** copy it into your home skills folder:
  ```
  ~/.claude/skills/content-engine-builder/
  ```
Keep the folder name exactly `content-engine-builder`. Also copy the library's `shared-intake/`
folder so the skill can read your profile and numbers. Start a new Claude Code session and the skill
is available.

## Install into Codex

1. Copy this folder into your Codex skills directory:
   ```
   .agents/skills/content-engine-builder/
   ```
2. Copy the library's `shared-intake/` templates alongside your other project files and fill them in.
3. Add one pointer line to your `AGENTS.md` so Codex knows the skill exists:
   ```
   - Skill: content-engine-builder — turns one job into a month of proof: symptom bank, shot list, trust videos, a drafted ad, and an organic plan. See .agents/skills/content-engine-builder/SKILL.md
   ```
4. Start a new Codex session. The skill triggers on the phrases in `SKILL.md`.

## Sample first prompt

> "Build my content engine — give me a month of content and a shot list for my next job."

Other phrasings that trigger it: "what should I post this month?", "write my symptom-first Facebook
ad", "make me five trust videos", "plan my next jobsite shoot."

The skill reads your profile and numbers, asks for anything missing one question at a time, then
writes `content-plan.md`.

## Inputs

| Input | Where it comes from | If unknown |
|-------|---------------------|------------|
| Shared profile | `contractor-profile.md` | fill what you can |
| Niche, market, services, symptoms | `contractor-profile.md` / `MY-NUMBERS.md` or you provide | if niche or market can't be pinned to ONE, the skill marks the plan incomplete and asks |
| Proof assets (a review, past photos/footage) | you provide | none yet → the plan tells you what to capture first |
| One upcoming job to film | you provide | blank → the shot list can't be built; marked incomplete |

## Outputs

- **`content-plan.md`** — a single keepable plan with seven sections: your one-sentence target, a
  niche-specific symptom bank + fear map, a monthly shot list (four-shot minimum, all three
  buckets), five trust-video scripts, a drafted symptom-first ad, an organic posting plan, and the
  fake-lead checklist.

All outputs are local files or on-screen drafts. **Nothing is published, spent, wired, or
connected** — you (or your operator) own every live click.

## Uninstall

- **Claude Code:** delete the `content-engine-builder/` folder from `.claude/skills/` or
  `~/.claude/skills/`.
- **Codex:** delete `.agents/skills/content-engine-builder/` and remove its pointer line from
  `AGENTS.md`.

Removing this skill never affects the others — each folder is self-contained (it reads only its own
files plus the shared `contractor-profile.md` / `MY-NUMBERS.md`).
