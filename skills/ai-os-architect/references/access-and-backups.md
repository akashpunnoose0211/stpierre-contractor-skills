# Access rules and the backup plan

Source: `kits/05-ai-os.md`, build steps 8 and 9. Set the access model before a second person touches
the brain, and turn on backups day one. This skill writes the plan; nobody's real accounts or
credentials are created or touched here.

---

## The access rule in one line

**Everyone shares the same memory; nobody shares logins.** Access flows through the team's code
workspace, never shared passwords.

- Every team member gets their **own** accounts: AI tool, GitHub, database role.
- **Access by role, not "trust me":** the office manager gets CRM + brain; the ads person gets ads +
  brain read; nobody gets the payment processor "just in case."
- **Service tokens are for automations, not humans.**
- Work through **tickets, not chats:** every builder task gets a one-page shape — outcome, access
  needed, steps, definition of done, rollback. Every session ends with a written handoff into the
  brain.

## The 5-rung trust ladder (promotion earned by shipped work, never by vibes)

| Level | Name | Can do |
|---|---|---|
| 0 | Observer | read the docs and sample data |
| 1 | Sandbox | build against test data and fake contacts |
| 2 | Draft | create drafts / disabled workflows in live tools |
| 3 | Scoped | reversible live changes, one surface at a time |
| 4 | Lead | reviews others' work |

Promotion is earned by shipped work with **zero safety breaks** — not by tenure or vibes. New
builders and VAs start at 0 and climb.

**The skill's job here:** place each person the contractor names at a starting trust level and note
what that level can and cannot do. If team access is "whoever's around" / no named roles, mark it
`(unknown — no named roles)` and name "assign roles and one owner" as a prerequisite — do not invent
a hierarchy.

## The backup plan (day one, not later)

- Turn on the database's **weekly automatic backup** on day one.
- **Credentials live in one vault** — not in prompts, not in the repo, not in screenshots.
- **Name the one owner** of the engine: syncs running, dashboard true, backup fired. A system nobody
  owns rots in a quarter.

**Done when:** backups show as scheduled, no shared passwords exist anywhere, every builder has a
named trust level, and one person's name is the engine owner in the README.

## Reversible-writes rule (carried into the repo README)

Every automated write to a live system is **reversible and logged**: what changed, before/after, how
to roll back. And **test on yourself** — nothing messages a real customer until a fake-lead run
passes end to end on the builder first. (These are two of the four repo-README rules — see
`repo-and-handoff-map.md`.)

## The access mistakes to design against

Shared logins (shared brain, never shared identity) · promoting builders on vibes · shipping the
master key into a webpage · nobody owning the engine · credentials in prompts or the repo.
