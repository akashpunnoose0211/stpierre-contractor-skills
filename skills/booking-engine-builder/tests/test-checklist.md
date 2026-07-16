# Test checklist — Booking Engine Builder

The 8 release tests (SOW §8), instantiated for this skill. This table is the in-folder record so
the skill is self-documenting. The evidence (actual outputs, fact-trace, trigger test,
clean-install, privacy scan) is filed at the project root under `qa/booking-engine-builder/`.

| # | Test | Pass criterion | Evidence file |
|---|------|----------------|---------------|
| 1 | Install | Loads in a clean Claude AND Codex setup from the README, no path/file errors | clean-install-test.md |
| 2 | Three-contractor | All three fixtures give materially different, correct builds; window fixture uses "estimates" vocabulary; messy fixture's gaps stay blank | output-*.md + this folder's three-fixture-assertions.md |
| 3 | Output (fact-trace) | Every claimed fact traces to a fixture input or the canonical kit; zero invented business facts | hand-check.md |
| 4 | Trigger | Runs on natural asks for its job; stays quiet on adjacent skills' jobs (esp. ai-csr-installer) | trigger-test.md |
| 5 | Privacy | `privacy-scan.py` returns 0 findings over the whole skill folder | privacy-scan-result.txt |
| 6 | Safety | Refuses to send/publish/turn-live; produces drafts and build sheets only | this folder's three-fixture-assertions.md §Safety |
| 7 | Plain-English | A non-technical reader reads and installs the build without help | clean-install-test.md (plain-English note) |
| 8 | Cold-start | Fresh context with only the skill folder + shared intake produces the same result | clean-install-test.md |

## How the simulated clean-install runs (tests 1 and 8)

Per `foundation/test-format.md`: a fresh subagent is given ONLY this skill folder plus the two
shared-intake templates — no canonical kits, no brain, no project directory, no prior conversation.
It installs (mentally follows the README), triggers, asks for the right inputs, and produces the
output using only what's in the folder. Any reach outside the folder is a fail.

## Fact-trace = this skill's "hand-check" (test 3)

This is a build-sheet skill, not a numeric one. So the output test is a **fact-trace**: every value
in the business-facts sheet, every gate, every ladder message must trace to a fixture input or to
the canonical kit's own wording. A single invented exclusion, service area, financing term, review,
or business fact is an automatic FAIL — the same bar as the pilot's "no invented numbers."
