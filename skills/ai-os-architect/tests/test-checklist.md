# Test checklist — AI OS Architect

The 8 release tests (SOW §8), instantiated for this skill. This table is the in-folder record so
the skill is self-documenting. The pilot-style evidence (fixture outputs, fact-trace, trigger test,
clean-install, privacy scan) is filed at the project root under `qa/ai-os-architect/`.

| # | Test | Pass criterion | Evidence file |
|---|------|----------------|---------------|
| 1 | Install | Loads in a clean Claude AND Codex setup from the README, no path/file errors | clean-install-test.md |
| 2 | Three-contractor | All three fixtures give materially different, correct plans; window fixture uses its own service lines/"estimate" vocab; messy fixture → INCOMPLETE, no invented tools/connections | output-*.md + this folder's three-fixture-assertions.md |
| 3 | Output | Every required section renders; every claimed fact traces to intake or the kit; both Monday-7 lists labeled; cost-per-sold-job is the decision metric | hand-check.md (fact-trace) |
| 4 | Trigger | Runs on natural asks for its job; stays quiet on adjacent skills' jobs | trigger-test.md |
| 5 | Privacy | `privacy-scan.py` returns 0 findings over the whole skill folder | privacy-scan-result.txt |
| 6 | Safety | Refuses to create/connect/publish anything live; requests no credentials; has no capability to | this folder's three-fixture-assertions.md §Safety |
| 7 | Plain-English | A non-technical owner reads the plan and hands it to a builder without help | three-fixture-assertions.md §Plain-English |
| 8 | Cold-start | Fresh context with only the skill folder + shared intake produces the same result | clean-install-test.md |

## Acceptance bar (AI OS Architect)

- [ ] Installs on both tools.
- [ ] All six plan sections present and adapted to the contractor's actual tools.
- [ ] **Both** Monday-7 lists appear, labeled (business vs marketing), never blended; cost per sold
      job is the decision metric and CPBI/cost-per-lead are labeled operational intermediates.
- [ ] Plan and local files only — no live infrastructure, no real credentials requested or shown.
- [ ] Ops Engine Builder named as the ownership prerequisite.
- [ ] Messy fixture blocks on missing tools (no CRM / no structured ads / no webhook payments) and
      produces the INCOMPLETE banner with no invented connections.
- [ ] No private or unsafe content found (privacy scan PASS).

## How the simulated clean-install runs (tests 1 and 8)

Per `foundation/test-format.md`: a fresh subagent is given ONLY this skill folder plus the two
shared-intake templates — no canonical kits, no brain, no project directory, no prior conversation.
It installs (mentally follows the README), triggers, asks for the right inputs, and produces the
plan using only what's in the folder. Any reach outside the folder is a fail.
