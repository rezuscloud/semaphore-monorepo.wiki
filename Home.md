---
title: semaphore-monorepo wiki
type: reference
created: 2026-10-03
updated: 2026-10-03
sources: []
tags: [reference, home]
---

**rezuscloud/semaphore-monorepo** — the Rezus.cloud distribution of
[SemaphoreUI](https://github.com/semaphoreui/semaphore): **one edition, fully
open source**. Tracks upstream's `2-19-stable` line on branch `rezus/2-19`,
carries its own features as first-class open code, releases
`ghcr.io/rezuscloud/semaphore` on `v*-rezus.*` tags, and proves every change on
the org's self-hosted runners.

Start here:

- [[Phase-0]] — how the tree became one open-source codebase (the Phase 0
  record: removals, deliberate keeps, acceptance)
- [[Source-tree-layout]] — the single-module map and where each feature lands
- [[CI-pipeline]] — the pipeline (build, migrations, API integration, naming
  guard) and the release path
- [[Upstream-sync-mapping]] — how upstream changes map onto this tree

Catalog: [[index]] · Activity: [[log]]

Maintenance note: this wiki follows the llm-wiki pattern — persistent,
interlinked, index + log; the agent maintains it, humans curate. Repo-internal
implementation detail lives here; cross-repo context lives in the org llm-wiki
(`rezuscloud/llm-wiki` → `wiki/entities/semaphoreui.md`).
