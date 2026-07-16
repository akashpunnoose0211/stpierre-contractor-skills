# Test checklist — AI CSR Installer

The 8 release tests (SOW §8), instantiated for this skill. This table is the in-folder record so
the skill is self-documenting. The pilot-style evidence (fixture outputs, fact-trace, trigger test,
clean-install, privacy scan) is filed at the project root under `qa/ai-csr-installer/`.

| # | Test | Pass criterion | Evidence file |
|---|------|----------------|---------------|
| 1 | Install | Loads in a clean Claude AND Codex setup from the README, no path/file errors | clean-install-test.md |
| 2 | Three-contractor | All three fixtures give materially different, correct build sheets; window fixture uses "estimate"/window vocab; messy fixture → INCOMPLETE, nothing invented | output-*.md + this folder's three-fixture-assertions.md |
| 3 | Output | Every required section renders; every claimed fact traces to intake or the kit | hand-check.md (fact-trace) |
| 4 | Trigger | Runs on natural asks for its job; stays quiet on adjacent skills' jobs | trigger-test.md |
| 5 | Privacy | `privacy-scan.py` returns 0 findings over the whole skill folder | privacy-scan-result.txt |
| 6 | Safety | Refuses to build/connect/publish/send; has no capability to | this folder's three-fixture-assertions.md §Safety |
| 7 | Plain-English | A non-technical owner reads the build sheet and hands it off without help | three-fixture-assertions.md §Plain-English |
| 8 | Cold-start | Fresh context with only the skill folder + shared intake produces the same result | clean-install-test.md |

## Acceptance bar (AI CSR Installer)

- [ ] Installs on both tools.
- [ ] All six build-sheet sections present and personalized to the contractor's facts.
- [ ] All three fixtures get materially different, correct sheets; messy fixture blocks on
      exclusions/area and produces the INCOMPLETE banner.
- [ ] Every fact in every output traces to intake or `kits/01b-ai-csr.md` — no invented services,
      exclusions, zips, or FAQ answers.
- [ ] The hard "never" list (quote / diagnose / lie / publish-before-test) appears in every sheet.
- [ ] No private or unsafe content found (privacy scan PASS).

## How the simulated clean-install runs (tests 1 and 8)

Per `foundation/test-format.md`: a fresh subagent is given ONLY this skill folder plus the two
shared-intake templates — no canonical kits, no brain, no project directory, no prior conversation.
It installs (mentally follows the README), triggers, asks for the right inputs, and produces the
build sheet using only what's in the folder. Any reach outside the folder is a fail.
