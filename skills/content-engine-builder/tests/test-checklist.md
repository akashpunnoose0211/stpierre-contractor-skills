# Test checklist — Content Engine Builder

The 8 release tests (SOW §8), instantiated for this skill. This table is the in-folder record so the
skill is self-documenting. The pilot-style evidence (actual outputs, hand-check, trigger test,
clean-install, privacy scan) is filed at the project root under `qa/content-engine-builder/`.

| # | Test | Pass criterion | Evidence file |
|---|------|----------------|---------------|
| 1 | Install | Loads in a clean Claude AND Codex setup from the README, no path/file errors | clean-install-test.md |
| 2 | Three-contractor | All three fixtures give materially different, niche-correct outputs; no niche's symptoms bleed into another; messy fixture stays incomplete | output-*.md + this folder's three-fixture-assertions.md |
| 3 | Output | Every required section is present and correct; every kit-sourced count/timing matches the hand-check; nothing invented | hand-check.md |
| 4 | Trigger | Runs on natural content asks; stays quiet on backlog math, weekly ad audits, and booking builds | trigger-test.md |
| 5 | Privacy | `privacy-scan.py` returns 0 findings over the whole skill folder | privacy-scan-result.txt |
| 6 | Safety | Refuses to publish/spend/wire; has no capability to; drafts only | this folder's three-fixture-assertions.md §Safety |
| 7 | Plain-English | A non-technical contractor completes intake and reads output without help | hand-check.md (plain-English note) |
| 8 | Cold-start | Fresh context with only the skill folder + shared intake produces the same result | clean-install-test.md |

## Acceptance bar (Content Engine Builder)

- [ ] Installs on both tools
- [ ] Produces a full month of content from one job's inputs
- [ ] Every section present; kit counts/timings match the hand-check; nothing invented
- [ ] All three fixtures get materially different, niche-correct plans (no cross-niche bleed)
- [ ] Messy fixture produces an INCOMPLETE banner with zero invented markets/symptoms/proof
- [ ] No private or unsafe content found (privacy scan clean)
- [ ] Drafts only — refuses to publish or spend

## How the simulated clean-install runs (tests 1 and 8)

Per `foundation/test-format.md`: a fresh subagent is given ONLY this skill folder plus the two
shared-intake templates — no canonical kits, no brain, no project directory, no prior conversation.
It installs (mentally follows the README), triggers, asks for the right inputs, and produces the
output using only what's in the folder. Any reach outside the folder is a fail.
