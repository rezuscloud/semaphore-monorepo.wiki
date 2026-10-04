---
title: Secret storages — OpenBao / HashiCorp Vault (KV v2)
type: reference
tags: [secrets, openbao, vault, milestone-7]
see-also:
  - "[[CI-pipeline]]"
  - "[[Source-tree-layout]]"
  - "[[Upstream-sync-mapping]]"
---

# Secret storages — OpenBao / HashiCorp Vault (KV v2)

Landed in PR #14 (issue #13, milestone *OpenBao / HashiCorp Vault secrets
storage (KV v2)*). One KV v2 client serves both storage types — `openbao`
(the primary, integration-tested backend) and `vault` — because OpenBao's
API is compatible with Vault's by design. The SPI is the seam the AWS
Secrets Manager / Azure Key Vault / Devolutions milestones implement.

## What works end-to-end

- Storage CRUD + periodic sync via the REST API and the shipped UI
  (`url`, `mount` (default `secret`), `namespace`, token via
  secret-source: database value / env var / file)
- **Test connection** on create/update: `/v1/sys/health` (standby
  tolerated; sealed and not-initialized are distinct errors) + credential
  check (token `lookup-self`, or AppRole login)
- Reference-only access keys: the database stores `source_storage_id` +
  `source_storage_key`; the payload is fetched at task runtime through
  the existing encryption-service paths (`TaskRunner` deserializes repo
  keys and environment secrets — no runner changes)
- Storage-level sync: one access key per KV document; env-scoped sync:
  one `var.<doc>_<field>` environment key per document field; both
  garbage-collect paths that disappeared upstream

## Contracts

**KV payload for access keys** — the document holds the secret under the
field `value`: plain string for string keys, the JSON encoding of
`SshKey` / `LoginPassword` for structured keys. Type inference on sync:
`private_key` → ssh, `login`/`password` → login_password, else string.

**Field addressing** — `source_storage_key` may be `path` (whole
document, `value` field) or `path#field` (a single field of the
document; used by env-scoped sync).

**Sync naming** — for a sync path `Path` with `Prefix`/`Separator`
(default `_`): a document at `Path/a/b` becomes prefix + `a<sep>b`;
env vars additionally get `_field` appended.

**Auth** — token (any secret-source), or AppRole via the Role ID field
in the storage form (`params.role_id`, credential = secret_id; PR #16).

## Code map

| Piece | File |
| --- | --- |
| SPI + factory + test connection | `internal/services/server/secret_storage_spi.go` |
| KV v2 client | `internal/services/server/secret_storage_kv2.go` |
| Access-key serializer | `internal/services/server/access_key_serializer_vault.go` |
| Sync + storage helpers | `internal/services/server/secret_storage_svc.go` |
| Create/update validation | `services/server/secret_storage_svc.go` |

Tests (all in CI): `internal/services/server/secret_storage_test.go`
(httptest KV v2 fake + real sqlite store — client, serializer, sync, GC,
field addressing), `secret_storage_openbao_integration_test.go`
(`-tags integration_openbao`, live OpenBao 2.7 in the `integrate-openbao`
job), service wiring tests (`services/server/secret_storage_svc_test.go`
— validation, env-sourced credentials, ambient-auth cleanup), controller
tests (`api/projects/secret_storages_test.go`), and the AppRole UI label
spec (`web/tests/unit/components/secretStorageForm.spec.js`, part of the
jest suite activated in CI — see [[CI-pipeline]]).

## Not in scope

Dynamic secret engines / lease management, Vault Agent injection, and
the AWS SM / Azure KV / Devolutions backends (their serializers remain
stubs until their milestones).
