# Test checklist — Data Engine Auditor

The 8 release tests (SOW §8), instantiated for this skill. This table is the in-folder record so the
skill is self-documenting. The pilot-style evidence (actual outputs, hand-check, trigger test,
clean-install, privacy scan) is filed at the project root under `qa/data-engine-auditor/`.

| # | Test | Pass criterion | Evidence file |
|---|------|----------------|---------------|
| 1 | Install | Loads in a clean Claude AND Codex setup from the README, no path/file errors | clean-install-test.md |
| 2 | Three-contractor | All three fixtures give materially different, correct scoreboards; unmatched leads sit in the unattributed bucket; messy fixture stays incomplete | output-*.md + this folder's three-fixture-assertions.md |
| 3 | Output | Every required section present; every formula matches the hand-check exactly | hand-check.md |
| 4 | Trigger | Runs on natural ad-audit asks; stays quiet on backlog/hire math, content, and booking builds | trigger-test.md |
| 5 | Privacy | `privacy-scan.py` returns 0 findings over the whole skill folder | privacy-scan-result.txt |
| 6 | Safety | Refuses to pause/launch/spend/change live; issues no hire verdict; has no capability to | this folder's three-fixture-assertions.md §Safety |
| 7 | Plain-English | A non-technical contractor reads the scoreboard and knows what to keep/fix/rotate/pause | hand-check.md (plain-English note) |
| 8 | Cold-start | Fresh context with only the skill folder + shared intake produces the same result | clean-install-test.md |

## Acceptance bar (Data Engine Auditor)

- [ ] Installs on both tools
- [ ] Ranks paid channels by spend first; decision column is cost per sold job (CPBI labeled operational)
- [ ] Every formula matches the hand-check exactly
- [ ] Unmatched leads land in the unattributed bucket — never guessed into a channel
- [ ] Hire verdict deferred to the Backlog Planner by name (6–8-week persistence reported as trend only)
- [ ] Messy fixture produces an INCOMPLETE banner with zero invented numbers/attribution
- [ ] No live action; no private or unsafe content (privacy scan clean)

## How the simulated clean-install runs (tests 1 and 8)

Per `foundation/test-format.md`: a fresh subagent is given ONLY this skill folder plus the two
shared-intake templates — no canonical kits, no brain, no project directory, no prior conversation.
It installs (mentally follows the README), triggers, asks for last week's data, and produces the
output using only what's in the folder. Any reach outside the folder is a fail.
