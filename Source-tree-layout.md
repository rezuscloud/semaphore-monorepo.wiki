---
title: Source tree layout
type: concept
created: 2026-10-03
updated: 2026-10-03
sources:
  - "rezuscloud/semaphore-monorepo PR #9 (one Go module)"
tags: [concept, layout, golang, internal, architecture]
---

# Source tree layout

One Go module — `github.com/semaphoreui/semaphore`, declared once in the root
`go.mod`. No second module, no `go.work`, no `replace` directives. The tree
below is the single source of truth for where code lives.

## The map

```text
go.mod                  # the ONLY module file
api/                    # HTTP controllers, router, middleware (root module)
  projects/             #   project-scoped handlers
  runners/              #   global runner handlers
cli/                    # the semaphore CLI (server/runner/setup/migrate)
  cmd/
db/                     # entity models, Store interface, migrations list
  sql/                  #   SQL implementations + migrations/*.sql (embedded)
db_lib/                 # store-agnostic helpers
services/               # domain services (project, tasks, runners, schedules, server)
pkg/                    # shared libs (jwt, ssh, debuglog, …)
util/                   # config, version, helpers
hook_helpers/  test/    # support trees
internal/               # the folded add-on tree (was `pro/`) — see below
  api/                  #   feature controllers (workflows, runners, terraform, roles, auth)
    projects/
  db/                   #   feature models + SQL (workflow, ansible_task, terraform_inventory)
    factory/
    sql/
  interfaces/           # the contracts (was `pro_interfaces/`; package `interfaces`)
  pkg/
    features/           #   feature availability (GetFeatures)
    stage_parsers/
  services/
    server/             #   workflow svc, secret storage, log write, key serializers
    ha/                 #   node registry / cluster inspector placeholders
    tasks/              #   task-state store factory
      docker/           #     Docker executor (stub → milestone)
      k8s/              #     Kubernetes executor (stub → milestone)
deployment/docker/      # server + runner + job Dockerfiles (no build-type args)
```

## Conventions that came out of the fold

- **Imports** point at `internal/...` like any other in-module package.
- **Aliases**: where a file needs BOTH the root package and its `internal`
  counterpart (same package name), the `internal` one is aliased with a `feat`
  prefix — `featServer`, `featProjects`, `featFactory`, `featHA`, `featTasks`.
  Everything else uses the plain package qualifier; the old `proApi` /
  `proFactory`-style aliases are gone.
- **Interfaces live in `internal/interfaces`** (package `interfaces`). They are
  the seams the feature milestones implement: workflow controller/service,
  HA (`NodeRegistry`, `OrphanCleaner`, `ClusterInspector`), project runners,
  terraform inventory, log write, secret storage, feature flags.
- **Stubs are honest.** Every placeholder comment says the capability is not
  implemented yet and lands with its feature milestone — never that it requires
  another edition. The [[CI-pipeline|naming guard]] enforces the vocabulary.
- **Fresh scaffolding stays**: frontend feature computeds (`featureEnabled`,
  `isPortal`) return `false` with their template branches intact; the dredd
  hooks keep not-yet-implemented API tests in a `pendingFeatureTests` skip
  list. A feature milestone deletes its own skip entries.

## Where a feature milestone lands

| Milestone (open) | Touches |
|---|---|
| Workflows (template chains) | `internal/api/projects`, `internal/db/sql/workflow.go`, `internal/services/server/workflow_svc.go`, `internal/interfaces/workflow_*` |
| Docker / Kubernetes execution | `internal/services/tasks/{docker,k8s}`, `services/runners/executor_factory.go` |
| High availability | `internal/services/ha`, `internal/interfaces/ha.go`, wiring in `cli/cmd/root.go` |
| Secret-storage backends (Vault, AWS SM, Azure KV, Devolutions) | `internal/services/server/secret_storage_svc.go`, `access_key_serializer_*.go`, `api/projects/secret_storages.go` |
| Terraform/OpenTofu HTTP backend | `internal/api/terraform.go`, `internal/db/sql/terraform_inventory.go` |
| Project runners | `internal/api/projects/runners.go`, `internal/interfaces/project_runner_ctl.go` |
| Roles / task permissions / IdP mapping | `internal/api/roles.go`, `api/users.go`, auth handlers |

Landing a milestone deletes the corresponding entries from
`.dredd/hooks/main.go` `pendingFeatureTests` and flips the feature's UI gate —
see [[Phase-0]] for the scaffolding rules.

## See Also

- [[Phase-0]] — why the tree looks like this
- [[Upstream-sync-mapping]] — how upstream changes map onto these paths
- [[CI-pipeline]] — how the tree is proven
