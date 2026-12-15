---
owner: platform
status: generated
last_verified: 2026-12-15
source_of_truth:
  - ../../scripts/docs_garden.py
related_code:
  - ../../scripts/docs_lint.py
related_tests:
  - ../../kb-server/tests
  - ../../vault-sync/tests
review_cycle_days: 7
---

# Stale Documentation Report

Generated: `2026-12-15`

## Ownership Summary

| Owner | Document Count |
| --- | --- |
| `architecture` | 4 |
| `backend` | 1 |
| `client` | 2 |
| `platform` | 13 |
| `product` | 2 |
| `security` | 1 |
| `sre` | 4 |

## Stale Docs

| File | Owner | Days Over SLA |
| --- | --- | --- |
| `AGENTS.md` | `platform` | 269 |
| `ARCHITECTURE.md` | `architecture` | 262 |
| `docs/CLIENTS.md` | `client` | 262 |
| `docs/DESIGN.md` | `architecture` | 253 |
| `docs/PLANS.md` | `platform` | 269 |
| `docs/PRODUCT_SENSE.md` | `product` | 253 |
| `docs/QUALITY_SCORE.md` | `platform` | 269 |
| `docs/RELIABILITY.md` | `sre` | 262 |
| `docs/SECURITY.md` | `security` | 262 |
| `docs/design-docs/core-beliefs.md` | `architecture` | 253 |
| `docs/design-docs/index.md` | `architecture` | 262 |
| `docs/design-docs/source-map.md` | `platform` | 269 |
| `docs/exec-plans/active/README.md` | `platform` | 239 |
| `docs/exec-plans/completed/README.md` | `platform` | 253 |
| `docs/exec-plans/completed/context-system-rollout.md` | `platform` | 253 |
| `docs/exec-plans/tech-debt-tracker.md` | `platform` | 269 |
| `docs/index.md` | `platform` | 269 |
| `docs/product-specs/index.md` | `product` | 262 |
| `docs/product-specs/kb-server.md` | `backend` | 269 |
| `docs/product-specs/vault-sync.md` | `client` | 269 |
| `docs/runbooks/autonomous-agent-e2e.md` | `platform` | 269 |
| `docs/runbooks/backup-restore.md` | `sre` | 253 |
| `docs/runbooks/deployment.md` | `sre` | 262 |
| `docs/runbooks/incident-response.md` | `sre` | 269 |

## Missing or Invalid Metadata

- none

## Suggested Actions

- refresh stale docs and update `last_verified`
- correct frontmatter schema mismatches
- convert repeated stale docs into tracked debt items
