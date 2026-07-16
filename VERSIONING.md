# Versioning

This library is versioned with local tags at release time — no remotes, no pushes (SOW §11).

Repository initialization was intentionally deferred during the Phase 1 build: these folders sit
inside the parent workspace repo, and this environment enforces a single-committer rule (only the
nightly hygiene job commits). At release, a builder initializes a standalone local repo here and
tags the version, then records the previous good tag in `CHANGELOG.md` for rollback.

- Semantic versioning: PATCH = fix, MINOR = new skill/feature, MINOR/MAJOR = intake/output change.
- Roll back a broken release by pointing the install link at the previous tag (`release-checklist.md`).
- Never add a public remote or push before Akash approves the public release.

See `.gitignore` for excluded paths and `release-checklist.md` for the full gated release flow.
