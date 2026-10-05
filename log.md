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

## [2026-10-04] phase | CI lint tier + release-path proof (and the cluster incident)

- Issue #11 / PR #12: gofmt gate + go vet (post-build; api embeds public/*),
  new image job proving the release Dockerfile per PR. The image job caught a
  real regression on its first run: PR #7 had dropped ARG TARGETARCH from the
  server Dockerfile (tool downloads 404). Fixed in the same PR.
- golangci-lint deliberately not adopted (upstream ships no config); eslint
  already gates the frontend build.
- Incident: all org amd64 ARC runners rejected at admission (minDomains=1 with
  ScheduleAnyway — invalid per K8s API) from k8s-iac !? ba4854a; queued CI
  ~12h. Hotfixed in k8s-iac MR !29 (minDomains=null for amd64), applied, CI
  unblocked. Wiki untouched — cluster infra is not this repo's scope.

## [2026-10-04] feature | OpenBao/Vault KV v2 secret storage (PR #14, issue #13)

- Milestone 7 delivered in one PR: SecretStorageClient SPI, KV v2 client
  (token + AppRole, namespace, health), real vault serializer (reference-only
  keys, `value`-field payload contract, `path#field` addressing), real
  SyncSecrets (storage-level + env-scoped, GC), storage list endpoint
  un-deadened, create/update test-connection.
- CI: new `integrate-openbao` job (OpenBao 2.3 dev container); 11/11 green,
  integration test ran live and passed first try.
- Details: [[Secret-storages]].

## [2026-10-04] feature | AppRole role_id UI field (PR #16, issue #15)

- SecretStorageForm: optional Role ID for vault/openbao; when set the
  credential relabels to AppRole Secret ID (backend from PR #14). 11/11
  CI green. Milestone 7 follow-up closed.

## [2026-10-04] test | full coverage for the secret-storage feature (PR #18, issue #17)

- Mandate: every layer tested, patterns consistent, running in CI.
- New: service create/update validation wiring (8 tests), controller
  contract (7 tests), AppRole UI label spec; frontend jest suite activated
  in the CI build job via `task test` (was dormant upstream; Socket.spec
  fixed to current API, never-compiling YesNoDialog example dropped).
- CI proof: 11/11 green, "31 passing" (frontend) inside the Run tests step.

## [2026-10-04] ci | live test now against OpenBao 2.7 (PR #20, issue #19)

- integrate-openbao service image bumped 2.3 → 2.7 (2.7.1, 2026-10-01).
  Full live suite passed first run against 2.7; 2.6/2.7 changed nothing
  on our client surface (KV v2, sys/health, lookup-self, approle).

## [2026-10-04] release | upstream release machinery replicated; v2.19.14-rezus.1 cut (PR #22, issue #21)

- release.yml now mirrors upstream community_release.yml: GoReleaser job
  (full platform matrix, deb/rpm, checksums, GitHub Release — auto-published)
  + images job (server AND runner on ghcr). Deviations documented in-file:
  ghcr, amd64-only images, no variant images, no GPG signing (no key yet).
- First tag ever: v2.19.14-rezus.1 — both jobs green; GitHub release live
  with 23 assets (incl. deb/rpm per arch); ghcr semaphore +
  semaphore-runner both tagged 2.19.14-rezus.1 + latest. This release
  carries Phase 0 + OpenBao/Vault secret storage + AppRole UI.
- k8s-config fork def updated (MR !287): dockerfiles server+runner,
  binaries documented.

## [2026-10-04] feature | SSO via OIDC proven against Authentik (PR #24, issue #23; milestone 6 closed)

- Upstream 2.19 ships the whole OIDC machinery; the work was proving +
  hardening: 6 unit tests over a fake OIDC IdP (RSA-signed tokens) and a
  live TestAuthentikEndToEnd against auth.rezus.cloud (headless
  authorization-code flow via the Authentik flow-executor API).
- New CI job integrate-authentik (12th), secrets-wired; verified PASS in
  CI logs (11.60s). Frontend build step required (api embeds public/*).
- Hard-won interop findings documented in SSO-OIDC.md: Authentik API
  provider creation pitfalls (grant_types / property_mappings /
  signing_key), flow-plan binding to the raw query string, Django CSRF
  Referer requirement, browser-mode continuation seal.
- Milestone 6 closed (1/1 issues).

## [2026-10-05] feature | Role mapping from IdP groups (PR #26, issue #25; milestone 15 closed)

- The fork's first real feature patch: group claims on the verified ID
  token map to Semaphore privileges (global admin + project roles, any
  slug) and are reconciled at every login — provenance via the new
  project__user.external column; manual memberships always win;
  userinfo path skips rather than demotes; EventUser audit per transition.
- Engine IdP-agnostic by design (LDAP milestone can reuse); migration
  v2.19.101; dialect-aware upsert (MySQL ON DUPLICATE KEY vs ON CONFLICT).
- Tests: 9 engine unit tests, mutation-probed flow test, live Authentik
  grant+revoke phases (group added → admin+guest; removed → demote+revoke)
  — CI 12/12 green. One authentik-side transient observed (groups claim
  briefly missing after a property_mappings PATCH) — healed on rerun.
- Authentik note: no managed groups mapping — custom scope mapping with
  `user.groups` expression (ak_groups deprecated) + scope in the request.
