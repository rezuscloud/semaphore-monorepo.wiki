---
title: One open-source tree — the Phase 0 record
type: concept
created: 2026-10-03
updated: 2026-10-03
sources:
  - "rezuscloud/semaphore-monorepo PRs #6-#10, issues #1-#5 (milestone: Phase 0)"
tags: [concept, phase-0, distribution, open-source, architecture]
---

# One open-source tree — the Phase 0 record

This distribution of SemaphoreUI has **one edition: fully open source**. There
is no pro/enterprise split, no build-type variants, no licensing layer. Phase 0
(milestone "Phase 0", issues #1–#5, PRs #6–#10, all merged 2026-10-03) removed
the edition machinery upstream builds around and replaced it with a single
build, a single source tree, and CI that keeps it that way.

## What changed, end to end

| # | Change | PR | Detail page |
|---|---|---|---|
| 1 | CI on self-hosted runners (build, tests, migrations, API integration) | #6 | [[CI-pipeline]] |
| 2 | One build path — build-type split deleted | #7 | [[Source-tree-layout]], [[CI-pipeline]] |
| 3 | Subscription/licensing enforcement layer removed | #8 | [[Phase-0]] (this page) |
| 4 | One Go module — add-on tree folded into the main module | #9 | [[Source-tree-layout]] |
| 5 | Edition vocabulary swept + naming guard in CI | #10 | [[CI-pipeline]], [[Upstream-sync-mapping]] |

## The removals

- **The separate Go module.** Upstream ships the extended features as a second
  module (`pro/` with its own `go.mod`, wired into the root module via
  `require` + `replace => ./pro`); a private build swapped that module at the
  same import path via `go work` + a token-gated clone. Here the whole tree is
  folded into the root module without the prefix — see [[Source-tree-layout]]
  for the layout and the sync mapping.
- **The build-time split.** `APP_BUILD_TYPE` (empty vs `pro_selfhosted` vs
  `pro_portal`), the `GH_TOKEN`-cloned private module, `go work init`, and the
  four upstream build-type workflows are gone. `task deps` is plain
  `go mod vendor`; the Dockerfiles take no build-type arguments — one build
  path, one image.
- **Subscription/licensing.** The controller, service and both interfaces, the
  `/subscription` routes, the `subscription` config section
  (`key`/`key_file`/`server_url`), the `ErrInvalidSubscription` error mapping,
  the upgrade dialog, six upsell alerts and the i18n keys across all 16
  language files. In this tree the stub layer already denied everything
  (`HasActiveSubscription() = false`), so removal also removed dead denial
  paths.
- **The per-user edition flag.** `db.User.Pro` (column `pro`) is dropped end to
  end: struct field, insert/update columns, the admin gating block, the dead
  `GetProUserCount` store method, the UI checkbox — and the column itself via
  migration `v2.19.100` (see [[Upstream-sync-mapping]] for why the version is
  `2.19.100`).

## Deliberate keeps

- **Feature scaffolding.** The frontend feature computeds were renamed to
  neutral names (`featureEnabled`, `isPortal`) and return `false` — behavior
  identical to the previous open build — with their template branches preserved.
  Feature milestones flip them by implementing the capability, not by flipping
  an edition switch.
- **Stubs as milestones.** Everything under `internal/` that upstream filled
  with a private implementation stays a stub here. Each stub is a milestone on
  the fork (Workflows, HA, project runners, secret-storage backends, Docker/K8s
  executors, …). The dredd hooks keep those API tests in a
  `pendingFeatureTests` skip list; the milestone that lands a feature deletes
  its entries.

## Acceptance (all met)

- Single docker build path (no build-type args) → image builds and pushes.
- CI green on self-hosted runners for build + unit tests + migrations +
  integration on every PR in the set (9/9 jobs each).
- No edition vocabulary in the tracked tree; the [[CI-pipeline|naming guard]]
  keeps it that way from the first build step of every run.
- `go build ./cli` (the fork-maintenance validation gate) stays green, so
  upstream syncs keep passing — conflicts are absorbed per
  [[Upstream-sync-mapping]].

## See Also

- [[Source-tree-layout]] — where everything lives now
- [[CI-pipeline]] — the pipeline that proves the tree
- [[Upstream-sync-mapping]] — how upstream changes map onto this tree
- [[index]] — the full catalog
