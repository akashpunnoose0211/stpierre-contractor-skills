# Ops Engine Builder — Install & Use

Turn the roles you still personally perform, the repeat work, and your team into an Owner-Exit plan:
the order to remove yourself (truck → back office → sales last), an SOP capture list, a role
ownership map, an access plan with the trust ladder, and an automation-readiness checklist that
refuses to automate a step until a person owns and proves it.

**Install order: 6 of 7.** Part of the **St. Pierre Contractor Skill Library**. Free to install and
use in your own contracting business. No resale — see the library's `LICENSE.md`.

---

## What you need first

- Your `contractor-profile.md` and `MY-NUMBERS.md` filled in (templates are in the library's
  `shared-intake/` folder). Fill these once; every skill in the library reuses them.
- The inputs under **What it asks for** in `SKILL.md`: the roles you still perform, the repeat work,
  your team (and who could own each role), your tools, and where handoffs happen today. Unknown items
  are fine — leave them blank and the skill produces a clearly-marked partial result. It never
  invents a team member.
- If you have no team beyond yourself, that's a valid answer — the skill returns an INCOMPLETE plan
  whose first move is naming a first operator.

## Install into Claude Code

Skills live in a `skills/` folder Claude Code reads automatically.

- **Just this project:** copy this folder into `.claude/skills/` inside your project:
  ```
  your-project/.claude/skills/ops-engine-builder/
  ```
- **Every project (personal):** copy it into your home skills folder:
  ```
  ~/.claude/skills/ops-engine-builder/
  ```
Keep the folder name exactly `ops-engine-builder`. Also copy the library's `shared-intake/` folder so
the skill can read your profile. Start a new Claude Code session and the skill is available.

## Install into Codex

1. Copy this folder into your Codex skills directory:
   ```
   .agents/skills/ops-engine-builder/
   ```
2. Copy the library's `shared-intake/` templates alongside your other project files and fill them in.
3. Add one pointer line to your `AGENTS.md` so Codex knows the skill exists:
   ```
   - Skill: ops-engine-builder — maps your Owner Exit (removal order, SOP capture, role ownership map, access plan, automation-readiness). See .agents/skills/ops-engine-builder/SKILL.md
   ```
4. Start a new Codex session. The skill triggers on the phrases in `SKILL.md`.

## Sample first prompt

> "Map how to get me out of daily operations in the right order."

Other phrasings that trigger it: "the business can't run without me," "who should own what?", "turn
my work into SOPs," "I'm the bottleneck — what do I delegate first?", "are we ready to automate this?"

The skill reads your profile, asks for anything missing one question at a time, then writes
`ops-engine-plan.md`.

## Inputs

| Input | Where it comes from | If unknown |
|-------|---------------------|------------|
| Roles the owner still performs | `contractor-profile.md` (Team & capacity) | required for the removal order |
| Team (who could own each role) | `contractor-profile.md` | **no named owner → stays `(unknown)`; never invented** |
| Repeat work / current handoffs | you describe them | blank → that row of the map is marked partial |
| Tools + who touches each | `contractor-profile.md` (Tools) | blank → access plan marked partial |

## Outputs

- **`ops-engine-plan.md`** — a single keepable plan with seven sections: your operation today,
  owner-removal order, SOP capture list, role ownership map, access plan, automation-readiness
  checklist, and the one thing to do first.

See `examples/sample-ops-engine-plan.md` for a full finished plan. **This skill automates nothing,
grants no access, and builds no database — plans and sheets only.**

## Companion skill

This skill builds the **people-and-process layer** (Chapter 4). The technical build underneath it —
the shared database (the "brain"), the three sync pipes, the schema, the scoreboard *views*, and the
read-only-key / row-level-security lockdown with backups (Chapter 5) — is built by
**`ai-os-architect`**. Name your owners and write your SOPs first; the database stores what owned,
proven work produces.

## Uninstall

- **Claude Code:** delete the `ops-engine-builder/` folder from `.claude/skills/` or
  `~/.claude/skills/`.
- **Codex:** delete `.agents/skills/ops-engine-builder/` and remove its pointer line from `AGENTS.md`.

Removing this skill never affects the others — each folder is self-contained (it reads only its own
files plus the shared `contractor-profile.md` / `MY-NUMBERS.md`).
