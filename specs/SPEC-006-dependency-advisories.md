---
id: SPEC-006
title: Clear the dependency advisories that fail CI
status: approved
owner: matthew-bain
calm-nodes: []
calm-relationships: []
model-change: []
---

# SPEC-006 Clear the dependency advisories that fail CI

## Why
CI runs `npm audit --audit-level=high` (SDLC-PREV-007). Advisories published since the last run, one of them critical
(`cross-spawn`), make that step fail on every change, whatever the change contains.

## What
- Update the locked dependency versions with `npm audit fix`, within the ranges `package.json` already allows.
- Only `package-lock.json` changes. The audit threshold, the workflow, the gates and the services stay as they are.

## Acceptance
- `npm audit --audit-level=high` exits 0 after `npm ci`.
- `npm run calm:validate`, `npm test`, `npm run typecheck`, `bash gateway/run-demo.sh` and
  `SPEC=SPEC-006 npm run gates` pass.
