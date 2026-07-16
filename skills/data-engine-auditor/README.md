# Data Engine Auditor — Install & Use

Turn last week's ad report, lead export, and sold-job numbers into one weekly scoreboard: a
per-creative ledger, a channel comparison ranked by spend with your real cost per sold job, a map of
where the money leaks, a failure log, and a keep/fix/rotate/pause call on every campaign — every
number shown. Judgment only — nothing is paused, launched, or spent.

**Install order: 4 of 7.** Part of the **St. Pierre Contractor Skill Library**. Free to install and
use in your own contracting business. No resale — see the library's `LICENSE.md`.

---

## What you need first

- Your `contractor-profile.md` and `MY-NUMBERS.md` filled in (templates are in the library's
  `shared-intake/` folder). Fill these once; every skill in the library reuses them.
- Last week's data — uploads or pasted tables, whatever you have: an ad report (spend + results per
  creative), a lead export (with sources if tagged), booked appointments, sold jobs with contract
  value, revenue, and your crew capacity. Untagged leads are fine — they go in an "unattributed"
  bucket, never guessed into a channel. Missing columns are fine too — the skill marks the result
  partial and never invents a number.

## Install into Claude Code

Skills live in a `skills/` folder Claude Code reads automatically.

- **Just this project:** copy this folder into `.claude/skills/` inside your project:
  ```
  your-project/.claude/skills/data-engine-auditor/
  ```
- **Every project (personal):** copy it into your home skills folder:
  ```
  ~/.claude/skills/data-engine-auditor/
  ```
Keep the folder name exactly `data-engine-auditor`. Also copy the library's `shared-intake/` folder
so the skill can read your profile and numbers. Start a new Claude Code session and the skill is
available.

## Install into Codex

1. Copy this folder into your Codex skills directory:
   ```
   .agents/skills/data-engine-auditor/
   ```
2. Copy the library's `shared-intake/` templates alongside your other project files and fill them in.
3. Add one pointer line to your `AGENTS.md` so Codex knows the skill exists:
   ```
   - Skill: data-engine-auditor — turns last week's ad/lead/sold numbers into a weekly ledger, channel comparison, bottleneck map, and keep/fix/rotate/pause calls. See .agents/skills/data-engine-auditor/SKILL.md
   ```
4. Start a new Codex session. The skill triggers on the phrases in `SKILL.md`.

## Sample first prompt

> "Audit my ad and lead numbers and tell me what to keep, fix, rotate, or pause."

Other phrasings that trigger it: "what's my cost per sold job by channel?", "which ads should I keep
or kill this week?", "where am I losing leads?", "run my weekly ad review."

The skill reads your profile and numbers, takes last week's data, and writes `weekly-audit.md`.

## Inputs

| Input | Where it comes from | If unknown |
|-------|---------------------|------------|
| Shared profile + numbers | `contractor-profile.md` / `MY-NUMBERS.md` | fill what you can |
| Ad report (spend + results per creative) | you upload/paste | missing → that channel's row is marked incomplete |
| Lead export (with source) | you upload/paste | untagged leads → the unattributed bucket, never guessed into a channel |
| Booked / sold / revenue by source | you upload/paste | missing → cost per sold job by channel is `(unknown)` |
| Crew capacity | `contractor-profile.md` or you provide | blank → the hire-timing trend is marked unconfirmed |

## Outputs

- **`weekly-audit.md`** — a single keepable scoreboard with seven sections: your inputs (with the
  unattributed bucket shown), the weekly ledger, a channel comparison ranked by spend with your cost
  per sold job, a bottleneck map, a failure log, a hire-timing **trend** (deferred to the Backlog
  Planner for the actual hire decision), and keep/fix/rotate/pause calls on every campaign.

All outputs are local files or on-screen results. **Nothing is paused, launched, spent, or
connected** — every live change stays your decision in your ad account.

## Uninstall

- **Claude Code:** delete the `data-engine-auditor/` folder from `.claude/skills/` or
  `~/.claude/skills/`.
- **Codex:** delete `.agents/skills/data-engine-auditor/` and remove its pointer line from
  `AGENTS.md`.

Removing this skill never affects the others — each folder is self-contained (it reads only its own
files plus the shared `contractor-profile.md` / `MY-NUMBERS.md`).
