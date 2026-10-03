---
title: Log
type: reference
created: 2026-10-03
updated: 2026-10-03
sources: []
tags: [reference, log]
---

# Log

Append-only activity record. Entries start with `## [YYYY-MM-DD] kind | title`
so `grep "^## \[" log.md | tail` gives the recent timeline.

## [2026-10-03] onboard | wiki created

- `rezuscloud/semaphore-monorepo.wiki` initialized with a placeholder `Home.md`.

## [2026-10-03] phase | Phase 0 documented — one open-source tree

- Milestone "Phase 0" closed on the fork: issues #1–#5 via PRs #6–#10, all 9/9
  CI jobs green on the self-hosted ARC runners per PR.
- Pages created: [[Phase-0]], [[Source-tree-layout]], [[CI-pipeline]],
  [[Upstream-sync-mapping]], this [[index]] and [[log]]; `Home.md` rewritten as
  the landing page.
- Key facts recorded: the `pro/` → `internal/` and `pro_interfaces/` →
  `internal/interfaces/` sync mapping; the removal of the subscription layer,
  build-type machinery and the per-user edition flag (migration `v2.19.100`);
  the naming-guard patterns and their justified exclusions; the
  `pendingFeatureTests` scaffolding that feature milestones delete.
- Placement note: single-repo implementation detail lives here (layer 1). The
  org llm-wiki keeps only the cross-repo distribution summary (fork-maintenance
  trigger chain, webhook, image) and links here.
