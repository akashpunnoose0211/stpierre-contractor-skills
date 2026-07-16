# Release Checklist — St. Pierre Contractor Skill Library · v1.0.0

Run this before tagging any release. Nothing goes public until every box is checked and Akash has
approved (SOW §11–12: no public repository, no live kit-page changes, no publishing before the
pilot passes and Akash approves).

**Status 2026-07-15:** all pre-release gates **DONE**; the four public/live steps are **STAGED,
awaiting Akash approval**. Exact paste-ready commands are at the bottom.

## Pre-release gates (every skill in the release) — DONE

- [x] All 8 tests pass and are recorded in each skill's `tests/` (see `foundation/test-format.md`).
- [x] Clean-install simulation passed on **both** Claude and Codex (fresh-context subagent, folder only).
- [x] Three-fixture test passed: foundation/waterproofing, window replacement, messy septic —
      materially different, correct; unknowns stay blank on the messy one.
- [x] Output numbers match the hand-check sheet exactly.
- [x] Trigger test: fires on natural phrasing, silent on unrelated requests.
- [x] **Privacy scan clean:** `python3 foundation/privacy-scan.py repos/stpierre-contractor-skills`
      returns `PASS — … 0 findings`. (Evidence: `qa/final-proof/privacy-scan-final.txt`.)
- [x] Safety test: skill cannot send/spend/publish/delete/change-live even when asked.
- [x] Plain-English test: a non-technical reader completed intake and understood the output.
- [x] Every skill `README.md` present with both-tool install, sample prompt, inputs, outputs, uninstall.
- [x] No St. Pierre internal paths/names/credentials/IDs (privacy scan + human read).

## Versioning — DONE (local)

- [x] `CHANGELOG.md` updated: `[1.0.0] — 2026-07-15`, with what shipped.
- [x] Version is `1.0.0` (first release; MINOR/PATCH rules recorded for future).
- [x] README install links pinned to the `v1.0.0` tag URL placeholders.
- [x] Rollback line recorded in the changelog (previous tag: none — first release).
- [ ] 🔒 Tag the release (`git tag -a v1.0.0`) — **Akash-gated**, command below (local tag is safe;
      the *push* is the gated part).

## Install-link integrity (kit pages — a separate, later step, STAGED)

- [x] Fragments drafted for all 7 kit pages: `staging/kit-page-install-actions/` + `APPLY-PLAN.md`.
- [x] Each "Save this as a skill" link points to the correct skill at tag `v1.0.0`.
- [x] Each kit page keeps its original guide + Markdown download (fragment is additive).
- [ ] 🔒 Old and new install links both tested before the kit page changes (SOW §10) — run at apply time.
- [ ] 🔒 Apply the fragments to the live kit pages — **Akash-gated** (final visual review), per `APPLY-PLAN.md`.

## Rollback steps (if a release breaks)

1. **Skill problem:** re-point the kit-page install link to the previous tested tag. No files deleted.
2. **Information leak:** stop the release link immediately; remove the exposed file from the active
   version; document the risk once; ship the smallest safe repair.
3. **Kit-page problem:** restore `index.html.bak-preinstall-20260715` and redeploy the last good build.
4. Record before/after/verification/reversal in the Activity Ledger (SOW §14).

---

## 🔒 Hard gates — do NOT run without explicit Akash approval

Each step is ready to paste. Run them **in order**. Nothing below has been executed.

### Gate A — create the public GitHub org + repo _(blocked until pilot approved)_
```
# Released 2026-07-15 under akashpunnoose0211 (no org existed; a later transfer to an org auto-redirects).
# then create the public repo:
gh repo create akashpunnoose0211/stpierre-contractor-skills \
  --public \
  --description "Seven free, installable AI skills that turn St. Pierre's contractor growth kits into tools for Claude and Codex." \
  --disable-wiki
```

### Gate B — initialize the local repo and push _(blocked until Gate A + rollback exists)_
```
# From the repository root — the stpierre-contractor-skills/ folder being released:
cd path/to/stpierre-contractor-skills
git init
git add .
git commit -m "St. Pierre Contractor Skill Library v1.0.0 (seven free skills)"
git branch -M main
git remote add origin https://github.com/akashpunnoose0211/stpierre-contractor-skills.git
git push -u origin main
```

### Gate C — tag v1.0.0 and push the tag _(the install links resolve to this tag)_
```
# From the repository root (same folder as Gate B):
cd path/to/stpierre-contractor-skills
git tag -a v1.0.0 -m "Contractor Skill Library v1.0.0 — seven free skills, book install order"
git push origin v1.0.0
# Verify the tag resolves before touching kit pages:
#   https://github.com/akashpunnoose0211/stpierre-contractor-skills/tree/v1.0.0/skills/backlog-planner
```

### Gate D — apply the kit-page install actions _(blocked until final visual review)_
```
# Follow staging/kit-page-install-actions/APPLY-PLAN.md exactly:
#   1. cp each kits/<page>/index.html to index.html.bak-preinstall-20260715   (rollback point)
#   2. insert <page>--install-action.html after the "One file. No gate" caption <p>
#   3. verify (guide + .md download untouched; link resolves to v1.0.0), then redeploy the kits site
```

_Pre-release gates green · v1.0.0 staged local · Gates A–D await Akash (SOW §11–12)._
