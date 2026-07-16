# AI OS Architect — Install & Use

Turn the tools you already use into one plan: the design for a single data brain your team and AI
can use to run the business — five tables, three connection recipes, a self-updating scoreboard, an
access model, a backup plan, and a repo map a new hire could inherit in an hour. It designs the
system on paper. It builds nothing live, connects nothing, and holds no credential.

**Install order: 7 of 7.** Part of the **St. Pierre Contractor Skill Library**. Free to install and
use in your own contracting business. No resale — see the library's `LICENSE.md`.

**Prerequisite: ownership before infrastructure.** Technology can't repair an unowned process. Map
your owner-removal order, SOPs, and role ownership with **Ops Engine Builder (install order 6)**
first — the brain is durable only on top of owned processes. This skill still produces the plan and
names the ownership work as the prerequisite.

---

## What you need first

- Your `contractor-profile.md` and `MY-NUMBERS.md` filled in (templates in the library's
  `shared-intake/` folder) — especially your **CRM, ad platform(s), payment/invoicing tool, team,
  and roles.**
- A sense of the **business questions** you want answered in one sentence ("which ad made us money
  last month?", "is the next hire safe?").
- Unknown tools are fine — leave them blank. If a tool is missing (no CRM, no structured ads, no
  webhook-capable payments), the skill marks that recipe a labeled gap and names the prerequisite.
  It never invents a connection or a credential.

## Install into Claude Code

Skills live in a `skills/` folder Claude Code reads automatically.

- **Just this project:** copy this folder into `.claude/skills/` inside your project:
  ```
  your-project/.claude/skills/ai-os-architect/
  ```
- **Every project (personal):** copy it into your home skills folder:
  ```
  ~/.claude/skills/ai-os-architect/
  ```
Keep the folder name exactly `ai-os-architect`. Also copy the library's `shared-intake/` folder so
the skill can read your profile and numbers. Start a new Claude Code session and the skill is
available.

## Install into Codex

1. Copy this folder into your Codex skills directory:
   ```
   .agents/skills/ai-os-architect/
   ```
2. Copy the library's `shared-intake/` templates alongside your other project files and fill them
   in.
3. Add one pointer line to your `AGENTS.md` so Codex knows the skill exists:
   ```
   - Skill: ai-os-architect — turns your current tools into a plan for one data brain (five-table plan, three sync recipes, scoreboard, access rules, backups, repo map). See .agents/skills/ai-os-architect/SKILL.md
   ```
4. Start a new Codex session. The skill triggers on the phrases in `SKILL.md`.

## Sample first prompt

> "Design the data brain and scoreboard plan for my business."

Other phrasings that trigger it: "connect my tools into one place," "plan my central database," "one
dashboard for the whole business," "get all my data in one place."

The skill reads your profile, names the ownership prerequisite, asks for anything missing one
question at a time, then writes `ai-os-plan.md`.

## Inputs

| Input | Where it comes from | If unknown |
|-------|---------------------|------------|
| CRM | `contractor-profile.md` | "none" → Recipe 1 is a labeled gap; skill names "get a CRM" |
| Ad platform(s) | `contractor-profile.md` | no structured ads → Recipe 2 gap; prerequisite named |
| Payment/invoicing tool | `contractor-profile.md` | no webhook tool → Recipe 3 gap; manual interim flagged |
| Reporting today | `MY-NUMBERS.md` | blank → skill asks how the team sees numbers now |
| Team access + roles | `contractor-profile.md` | no named roles → access model marked incomplete |
| Desired questions | you | skill maps each to the table(s) that answer it |

## Outputs

- **`ai-os-plan.md`** — one keepable plan with six sections: five-table data plan, three connection
  recipes, scoreboard plan (both labeled Monday-7 lists, cost-per-sold-job the decision metric),
  access rules, backup plan, and a handoff-ready project map.

See `examples/sample-output-data-plan.md` for a full finished plan. All outputs are local files.
**Nothing is created, connected, sent, spent, or published, and no credential is requested or
stored** — a builder follows the plan, testing each recipe on test data before anything goes live.

## Uninstall

- **Claude Code:** delete the `ai-os-architect/` folder from `.claude/skills/` or
  `~/.claude/skills/`.
- **Codex:** delete `.agents/skills/ai-os-architect/` and remove its pointer line from `AGENTS.md`.

Removing this skill never affects the others — each folder is self-contained (it reads only its own
files plus the shared `contractor-profile.md` / `MY-NUMBERS.md`).
