---
title: Upstream sync mapping
type: guide
created: 2026-10-03
updated: 2026-10-03
sources:
  - "rezuscloud/semaphore-monorepo PRs #9, #10 (layout fold + naming guard)"
tags: [guide, upstream-sync, fork-maintenance, migrations, naming-guard]
---

# Upstream sync mapping

This distribution tracks upstream `semaphoreui/semaphore` on the `2-19-stable`
line (branch-per-major: `rezus/2-19`). Upstream still carries the edition
machinery this distribution removed, so every sync applies these mappings.
This page is the contract for the fork-maintenance resolver **and** for any
agent resolving a sync conflict by hand.

## Path mapping (Phase 0, PR #9)

| Upstream | Here | Notes |
|---|---|---|
| `pro/<path>` | `internal/<path>` | whole-tree rename; file contents also differ (comment rewrites) |
| `pro_interfaces/<file>` | `internal/interfaces/<file>` | package clause renamed `pro_interfaces` → `interfaces`; import path + every `pro_interfaces.` qualifier rewritten |
| `pro/go.mod`, `pro/go.sum` | deleted | single module; root `go.mod` has no `require`/`replace` for the add-on |

Rules when upstream moves:

- **Upstream edits a file under `pro/`** → apply the edit to the renamed file
  under `internal/` (git rename detection does most of this; expect
  rename+content conflicts on files with rewritten comments — resolve keeping
  both the upstream change and the neutral wording).
- **Upstream adds new files under `pro/` or `pro_interfaces/`** → mirror the
  placement (`internal/`, `internal/interfaces/`), rewrite their imports the
  same way (`semaphore/pro/...` → `semaphore/internal/...`,
  `pro_interfaces` → `internal/interfaces` + qualifier `interfaces`), drop the
  `proApi`/`proFactory`/… aliases in favor of package qualifiers; where a file
  imports both the root and the `internal` variant of one package, alias the
  internal one `featServer` / `featProjects` / `featFactory` / `featHA` /
  `featTasks`.
- **Upstream deletes a file** → delete the renamed counterpart.
- If upstream references the private module (`pro_impl`, `go work`,
  `APP_BUILD_TYPE`) in build files (workflows, Taskfile, Dockerfiles): our
  variants of those files are the authority — keep ours, absorb only genuinely
  new upstream build targets that make sense without the edition split.

## Behavioral deltas the resolver must preserve

These exist here and must NOT be reintroduced by a sync (the
[[CI-pipeline|naming guard]] fails the build if they are):

- No subscription/licensing layer: no `/subscription` routes, no
  `subscription` config section, no `ErrInvalidSubscription`, no upgrade UI.
- No per-user edition flag: `db.User` has no `Pro` field; SQL user queries
  carry no `pro` column.
- No build-type machinery in `Taskfile.yml` or either Dockerfile.
- Feature computeds stay neutral (`featureEnabled`, `isPortal` returning
  `false`); no `VUE_APP_BUILD_TYPE` probes.
- Comments in the folded tree describe milestone-based availability, not
  another edition.

## Migrations

- `db/sql/migrations/*.sql` are **immutable history** — never edit an applied
  file, including `v2.12.4.sql` (which added the `pro` column upstream) and
  `v2.15.1.sqlite.sql`.
- Distribution-owned migrations are versioned **past upstream's 2-19
  numbering**: `v2.19.100.sql` (drop the `pro` column) is the first. Continue
  at `2.19.101`, `2.19.102`, … so upstream's next `2.19.15`…`2.19.99` can
  never collide with a distribution migration filename.
- Every new migration needs its `{Version: "…"}` entry appended to
  `commonScripts` in `db/Migration.go` and must run on all four dialects
  (mysql/mariadb/postgres/sqlite) — the CI migrate jobs prove it.

## The gate

A sync PR is valid only when the full [[CI-pipeline]] is green — including the
naming guard and the fork-maintenance validation gate (`go build ./cli`).
Systemic conflict noise (e.g. upstream renaming files under `pro/` en masse)
gets flagged back to the fork-maintenance def rather than absorbed silently.

## See Also

- [[Source-tree-layout]] — the target paths and import conventions
- [[CI-pipeline]] — the gate every sync passes
- [[Phase-0]] — the change that created this mapping

## Fork divergence: OIDC role mapping (v2.19.101)

Upstream has **no** IdP group → role mapping. The fork adds it as a
minimal-churn feature patch (issue #25, PR #26):

| File | Change | Re-sync risk |
|---|---|---|
| `util/RoleMapping.go` | new file (config types) | none |
| `util/OdbcProvider.go` | +2 additive fields | trivial (struct literal) |
| `api/login_oidc_roles.go` | new file (engine) | none |
| `api/login.go` | `claimResult.groups/groupsKnown`, groups extraction in `parseClaims`, ~6-line hook in `oidcRedirect` | small hunks; merge by hand |
| `db/ProjectUser.go` | `External bool` field | trivial |
| `db/sql/project_user_roles.go` | new file (SqlDb methods, dialect-aware upsert) | none |
| `db/Store.go` | 3 interface methods | small |
| `db/Migration.go` | register `2.19.101` | one line |
| `db/sql/migrations/v2.19.101.sql` | `project__user.external` column | none |

Semantics live in `SSO-OIDC.md`; engine tests in
`api/login_oidc_roles_test.go` + live phases in
`api/login_authentik_integration_test.go`.
