# The access plan — own logins, access by role, the trust ladder

Source: `kits/04-ops-engine.md` (the Ops Engine), section "Build step 11 (Set team access by role)"
and the "Shared logins and master keys" mistake. This file is how the skill builds the **access
plan** output. It is a *plan* — this skill grants no access, creates no login, and issues no token.

---

## The two rules

1. **Shared brain, never shared identity.** Everyone reads from the same system, but **no shared
   logins, ever.** Each person gets their own account for the AI tool, the code repo, and the
   database. Shared logins and master keys are a top failure — credentials live in one vault, never
   in prompts or a repo.
2. **Access by role, least privilege.** People get only what their role needs. The ads person gets
   ads + read access to the brain; **nobody gets the payment processor "just in case."** Service
   tokens are for automations, not humans.

## The trust ladder (promote on proof, not vibes)

New builders, VAs, and team members climb a five-rung ladder. You promote someone when they've
*proven* the current rung, not when it feels right.

| Level | Name | What they can touch |
|---|---|---|
| 0 | **Observer** | read docs + sample data |
| 1 | **Sandbox** | test data, fake contacts only |
| 2 | **Draft** | drafts / disabled workflows in live tools |
| 3 | **Scoped** | reversible live changes, one surface at a time |
| 4 | **Lead** | reviews others' work |

## Everything runs through tickets

Work runs through tickets, never chat threads. Each ticket names five things:
- the **outcome**,
- the **access needed**,
- the **steps**,
- the **definition of done**,
- the **rollback**.

## How the skill builds the access plan

For each person in the intake, the plan states:
- their own logins (which tools they need an individual account for),
- their role-scoped access (what their role needs — and explicitly what they do NOT get),
- their trust-ladder level, based on what they've proven.

**Placing people honestly:**
- If the intake shows what a person has proven, place them on the matching rung.
- A brand-new VA or builder starts at **0 Observer** — never higher on a guess.
- If a person's proven level **isn't stated**, place them at 0 Observer with a note ("promote on
  proof"), or mark the level `(unknown)` — never assume a higher level.
- If there is **no team** beyond the owner, the access plan says so: the first move is to name a
  first operator before any access question exists.

## What this file does NOT do

- It does not grant access, create a login, or issue a token — it is a written plan the owner
  executes themselves in each tool.
- It does not place a person above 0 on a guess. Promotion is on proof.
