# The repo layout and handoff-ready project map

Source: `kits/05-ai-os.md`, build steps 6 and 7. The engine ships as a folder a new hire can
inherit. This skill writes the map; a builder creates the private repo.

---

## The repo layout (plan)

A private GitHub repo, laid out so a new team member could connect their AI coding tool and inherit
the entire OS — prompts, docs, dashboards, context — in about an hour:

```
/your-os-repo
│
├── README.md      ← the rulebook (the 4 rules below); first thing a new hire reads
├── /sql           ← the schema + the views (schema and scoreboard steps)
├── /recipes       ← each sync job documented: trigger, steps, field map, how to verify
├── /prompts       ← the starter prompts + the ones you keep reusing
├── /dashboards    ← the scoreboard pages
└── /docs          ← decisions + failure-log exports
```

## The four-rule README (the rulebook every new hire reads)

1. **Source of truth** — the database settles arguments; tools keep working copies.
2. **Reversible writes** — every automated write to a live system is reversible and logged: what
   changed, before/after, how to roll back.
3. **Test on yourself** — nothing messages a real customer until a fake-lead run passes end to end
   on you first.
4. **One owner** — one named person owns the engine: syncs running, dashboard true. A system nobody
   owns rots in a quarter.

**Done when:** a new team member could connect their AI coding tool to the repo and inherit the
entire OS in an hour.

## The payoff — asking the brain questions (build step 7)

Once the brain is filling, any seat-holder answers a business question in ~60 seconds instead of a
20-minute spreadsheet session. Plan for questions like:

- Which creative produced the cheapest **qualified** inquiries in the last 30 days, and which
  produced the most **sold-job revenue**?
- Show every booked inspection/estimate this week that came from a specific video.
- Are we on pace against the hire threshold — trailing 8-week booked average vs capacity? *(Note:
  the trailing-8-week signal is trend context; the actual hire verdict belongs to `backlog-planner`
  via the Blueprint's green-light rule — the plan defers the hire call there, it doesn't make it.)*
- Draft the Friday keep / fix / rotate / pause review from the ledger, one sentence per creative.

**The skill's job here:** take the contractor's **desired questions** from intake and show which
table(s) each one reads from, so the plan proves the schema actually answers what they care about.
If a desired question needs data no table holds yet, name the gap — don't imply the brain can answer
it.

## Build order and the mistakes to design against

Data first, automations last. Build order across the whole plan: schema → CRM sync → ads sync →
payments sync → scoreboard → repo → questions → access → backups. Mistakes to avoid: automations
before centralized data · treating a chatbot as the system (a model that can't see your CRM, spend,
bookings, and money is a toy — the gap is the connection to your data) · over-designing the schema ·
skipping the per-recipe verify step · shipping the master key into a page · shared logins · nobody
owning it.
