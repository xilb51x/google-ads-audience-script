# Changelog

## 2026-12-16 16:30 ET — Docs: README refreshed to current state (README v1.0)

- **Why:** James asked Dec 16 for every README/CHANGELOG to be current so another AI can take over the project cold.
- **Files changed:** README.md (rewritten: what it is, file list, how to use, status "Legacy (2019), not maintained"), CHANGELOG.md (this entry)
- **Tests:** docs only, none run
- **Open items:** none recorded; legacy AdWordsApp API may be obsolete (unverified)

## 2026-12-14 ET — CTO-106: CLAUDE.md deploy-when-possible rule + GROK PROMPT handoff

## 2026-12-14 ET — CTO-106: CLAUDE.md now routes deploys to Grok CTO by default

## 2026-12-14 ET — CTO-106: added CLAUDE.md Claude offload/handoff rules

## 2026-12-04 12:31 ET — CTO Assistant 1

- **What changed:** Adopt the change-backup-and-kt standard: add CHANGELOG.md, docs/KNOWLEDGE_TRANSFER.md and README link (docs only)
- **Why:** CTO rollout of change-backup-and-kt across xilb51x repos; repo had no KT doc or CHANGELOG
- **Files touched:** (none)
- **Where it runs:** nothing runs from this repo; no runtime, workflow or code change
- **How to undo:** git revert the squash commit of this PR; no runtime effect
