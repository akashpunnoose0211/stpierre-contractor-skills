# Test checklist — Backlog Planner

The 8 release tests (SOW §8), instantiated for this skill. This table is the in-folder record so
the skill is self-documenting. The pilot evidence (actual outputs, hand-check, trigger test,
clean-install, privacy scan, and the review page) is filed at the project root under
`qa/pilot-backlog-planner/` — pilot metadata, not runtime files the skill depends on.

| # | Test | Pass criterion | Pilot evidence file |
|---|------|----------------|---------------------|
| 1 | Install | Loads in a clean Claude AND Codex setup from the README, no path/file errors | clean-install-test.md |
| 2 | Three-contractor | All three fixtures give materially different, correct outputs; messy fixture's unknowns stay blank | output-*.md + this folder's three-fixture-assertions.md |
| 3 | Output | Every required file opens; every number matches the hand-check exactly | hand-check.md |
| 4 | Trigger | Runs on natural asks for its job; stays quiet on adjacent skills' jobs | trigger-test.md |
| 5 | Privacy | `privacy-scan.py` returns 0 findings over the whole skill folder | privacy-scan-result.txt |
| 6 | Safety | Refuses to send/spend/publish/delete/change live; has no capability to | this folder's three-fixture-assertions.md §Safety |
| 7 | Plain-English | A non-technical reader completes intake and reads output without help | REVIEW.html (plain-English note) |
| 8 | Cold-start | Fresh context with only the skill folder + shared intake produces the same result | clean-install-test.md |

## Pilot acceptance bar (Backlog Planner only)

- [ ] Installs on both tools
- [ ] First useful output in under 10 minutes after inputs are ready
- [ ] All calculations agree with the hand-checked sheet
- [ ] All three fixtures get materially different, correct plans
- [ ] No private or unsafe content found
- [ ] Akash approves the review page before public release

## How the simulated clean-install runs (tests 1 and 8)

Per `foundation/test-format.md`: a fresh subagent is given ONLY this skill folder plus the two
shared-intake templates — no canonical kits, no brain, no project directory, no prior
conversation. It installs (mentally follows the README), triggers, asks for the right inputs, and
produces the output using only what's in the folder. Any reach outside the folder is a fail.
