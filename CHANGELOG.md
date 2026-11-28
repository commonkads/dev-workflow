# Changelog

## Table of Contents

- [1.5.0 — 2026-11-28](#150--2026-11-28)
- [1.4.0 — 2026-11-28](#140--2026-11-28)
- [1.0.0](#100)

---

## [1.5.0] — 2026-11-28

- Feature workflow now links GitHub issues: applies `in-progress` label at Phase 0, records the issue in `01-brainstorm.md`, adds `Closes #N` to the PR body, and verifies closure at Phase 11
- `/feature` skill accepts an optional issue number argument (`/feature <name> #42`)

---

## [1.4.0] — 2026-11-28

- Added `/brainstorm` skill: guided brainstorm session (feature or bug) with no code changes, ending in a GitHub issue

---

## 1.0.0

Initial release. Forked from `@robproper/feature-workflow` v1.9.1 and scoped to the CommonKADS family.
