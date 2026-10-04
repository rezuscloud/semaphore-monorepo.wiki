---
title: CI pipeline and release
type: reference
created: 2026-10-03
updated: 2026-10-03
sources:
  - "rezuscloud/semaphore-monorepo PRs #6, #7, #10"
tags: [reference, ci, github-actions, self-hosted, release, naming-guard]
---

# CI pipeline and release

Two workflows, both running on the org's **self-hosted ARC runners** (ephemeral
pods on the rezus.cloud cluster, dind container mode, labels
`self-hosted`, `Linux`, `X64`):

## `.github/workflows/dev.yml` — CI

**Triggers:** push to `rezus/2-19`, every pull request, `workflow_dispatch`.

**Job graph:**

```text
build ──► image ──────────► (release-proof: server Dockerfile builds)
     ├─► migrate-mysql ──► integrate-mysql
     ├─► migrate-mariadb ─► integrate-mariadb
     ├─► migrate-postgres ► integrate-postgres
     ├─► migrate-sqlite ──► integrate-sqlite
     └─► (after build, parallel) integrate-openbao — live KV v2 test
         vs a disposable openbao service; integrate-authentik — live SSO
         test vs the real auth.rezus.cloud (fe build + secrets-wired)
```

- **build** — runs the [[CI-pipeline|naming guard]] first (fail-fast), then:
  Go 1.26.4 setup + **lint tier** (strict `gofmt -l` gate; `go vet ./...` and
  the dredd hooks package run *after* the build step because `api` embeds
  `public/*`, which only exists once the frontend is built), Node 24 +
  `task deps` (`go mod vendor` + `npm install`), `task build` (frontend →
  `api/public`, backend → `bin/semaphore`; eslint gates the frontend build —
  lint errors fail it), a nondeterminism check (`git diff --exit-code`
  excluding lockfiles and `go.mod`/`go.sum`), `task test` (`go test ./...`),
  and the dredd hook build (artifacts: `semaphore`, `dredd-hooks`).
  `task test` also runs the frontend jest suite (`test:fe`, activated in
  PR #18 — it was dormant upstream) in the same step.
- **image** — buildx build of `deployment/docker/server/Dockerfile`, push
  disabled: proves the release Dockerfile on every PR. It earned its keep on
  the first run — it caught a dropped `ARG TARGETARCH` (PR #7 residue) that
  made the OpenTofu download 404. The push itself stays in `release.yml`.
- **migrate-*** — downloads the `semaphore` artifact and runs
  `semaphore migrate` against a service container per dialect
  (mysql 8.4 / mariadb 10.11 / postgres 12.22 / sqlite).
- **integrate-*** — fresh `semaphore setup` against the same dialects, then the
  dredd API suite (`task dredd:goodman|deps|test`) with the compiled hooks.
  Tests for not-yet-implemented features (workflows, project runners) are
  skipped via `pendingFeatureTests` in `.dredd/hooks/main.go` — the milestone
  that lands a feature deletes its entries.

## The naming guard

First step of `build` — the tree must carry no edition vocabulary:

1. Machinery patterns (any hit fails): `pro_impl`, `pro_interfaces`,
   `semaphorepro`, `APP_BUILD_TYPE`, `VUE_APP_BUILD_TYPE`, `pro_selfhosted`,
   `pro_portal`.
2. Whole-word edition names, case-insensitive: `\b(pro|enterprise)s?\b`.

Documented, justified exclusions only: `web/public` (vendored swagger-ui
bundles), `web/package-lock.json` (third-party manifest), `web/src/lang`
(`pro` is an ordinary word in cs/pl/uk prose), `db/sql/migrations` (immutable
history), the guard's own source file, and the literal `Vault Enterprise`
(HashiCorp product name). New code must pass both pattern sets — no new
exclusions without a written justification in the step.

## `.github/workflows/release.yml` — release

Tag-triggered (`v*-rezus.*`, machine-cut by the fork-maintenance engine after
every validated upstream sync) + `workflow_dispatch`. Builds
`deployment/docker/server/Dockerfile` — no build-type arguments, no extra
credentials — and pushes `ghcr.io/rezuscloud/semaphore:<version>` + `:latest`
(linux/amd64). The image version is the tag minus the `v`, e.g.
`v2.19.14-rezus.1` → `2.19.14-rezus.1`.

## Local mirror before every push

The fast tier is a local mirror: `gofmt -l` clean, `go vet ./...` + the hooks
package, frontend build (`npm run build` in `web/` — required before `go test`
because `api` embeds `public/*`), `go build ./...`, `go test ./...`, and the
hooks build (a dot-dir, invisible to `./...`). CI re-runs all of it on a clean
runner.

## See Also

- [[Phase-0]] — why the pipeline exists in this shape
- [[Upstream-sync-mapping]] — the validation gate syncs must pass
- [[Source-tree-layout]] — what the pipeline builds
