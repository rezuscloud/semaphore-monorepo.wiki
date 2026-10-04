---
title: Index
type: reference
created: 2026-10-03
updated: 2026-10-03
sources: []
tags: [reference, index]
---

# Index

Catalog of every page in this wiki. One line each — read here first, drill in
second. Maintained on every write; the activity record lives in [[log]].

## Concepts — how the distribution works

- [[Phase-0]] — the one-open-source-tree record: what Phase 0 removed
  (edition module, build-type split, licensing layer, per-user edition flag),
  what it deliberately kept, and the acceptance that proved it.
- [[Source-tree-layout]] — the single Go module map: root packages, the folded
  `internal/` tree, `internal/interfaces` contracts, the `feat*` alias rule,
  and where each open feature milestone lands.
- [[Upstream-sync-mapping]] — the contract for mapping upstream changes onto
  this tree: `pro/<path>` → `internal/<path>`, behavioral deltas a sync must
  never reintroduce, immutable migrations, distribution-owned migration
  numbering (`v2.19.100+`).

## Reference

- [[CI-pipeline]]
- [[SSO-OIDC]] — single sign-on against OIDC (Authentik at auth.rezus.cloud): config, authorization-code flow, provisioning rules, the headless flow-executor recipe, test coverage (incl. the live CI job).
- [[Secret-storages]] — the two workflows: CI on self-hosted ARC runners (build,
  4×DB migrations, dredd API integration, naming guard) and the tag-triggered
  release to `ghcr.io/rezuscloud/semaphore`; plus the local-mirror rule.

## Pointers outside this wiki

- Cross-repo context (fork-maintenance engine, trigger chain, webhook, BSM
  secret): the `Rezus.cloud distribution` section of `semaphoreui` in the
  org llm-wiki (`rezuscloud/llm-wiki`, page `wiki/entities/semaphoreui.md`).
- Feature roadmap: the 18 feature milestones on the fork's issue tracker,
  prerequisites of [[Phase-0]].
