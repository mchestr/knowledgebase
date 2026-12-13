---
title: Overview
type: overview
created: 2026-10-18
updated: 2026-12-13
tags: []
---

# Overview

The knowledge base has one subject so far: the [[home-cluster]], a three-node Kubernetes cluster at home. The sources are its README, its operations docs, `AGENTS.md`, its component READMEs, its Claude agent files, and a generated app inventory ([[app-inventory]]), up to commit `f9e812c`, plus short FAQ, storage and reference pages ([[home-cluster-faq]]). CI uses flate instead of flux-local. LiteLLM and text-embeddings are gone and [[kritika]] gates Renovate PRs. The in-cluster agent was Codex at `21c1bc5` and is Claude Code again at `f9e812c`.

## Main themes

- **GitOps for everything that can be in Git.** [[flux]] applies the repository. [[renovate]] and [[tuppr]] turn upgrades into merged PRs. See [[gitops]].
- **Two trust zones for apps.** `envoy-internal` with [[authelia]] for LAN apps, `envoy-external` through the [[cloudflare-tunnel]] for apps with their own login. See [[internal-vs-external-gateway]].
- **Layered backups.** Git, 1Password, [[volsync]] to R2, and [[cloudnative-pg]] to R2 and the NAS. Postgres is the only state that needs manual recovery. See [[backup-strategy]].
- **Safe automation gates.** tuppr waits for Ceph health and idle backups. Helm rolls back on failed probes. Renovate merges only low-risk updates.
- **AI as an operator.** Hosted Codex review and the [[kritika]] check gate each PR ([[renovate-risk-review]]). An in-cluster Claude Code server can fix the cluster from claude.ai/code or the Claude app ([[claude-code-remote-control]]; [[codex-remote-control]] held the role at `21c1bc5`), and [[hermes]] is a chat agent with a Webapp and Signal. See [[in-cluster-ai-stack]] and [[home-cluster-ai-operations]].
- **Security posture.** Gateway choice plus a NetworkPolicy for each external app. Coverage is not complete. See [[security-posture]].
- **Design questions.** [[home-cluster-faq]] answers why the cluster uses VictoriaLogs, Fluent Bit, two gateways and `RetryOnFailure`.
- **Runbooks.** [[triage-runbook]], [[node-failure-runbook]], [[complete-cluster-loss-runbook]], [[app-deployment-pattern]].

## Open questions

- When will the CNPG Clusters move from `barmanObjectStore` to the Barman Cloud Plugin? See [[cloudnative-pg]].
- Two external apps (`plex`, `flux-instance`) have no NetworkPolicy, and `home-assistant` lacks the `kube-apiserver` rule. Are these planned? See [[security-posture]].
- Does the `Kritika / Review` check already sit in the main branch ruleset, and will the Codex wait job go? See [[kritika]]. Is `@pongobot` the Kritika bot account? The docs changed the retry comment without saying why.
- Does the auto-mode classifier approve MCP writes, or do they always ask? The Claude Code README names only the read tools. See [[claude-code-remote-control]].
- Does the Hermes alert-triage webhook still exist? The `f9e812c` docs no longer describe it. See [[hermes]].
- Does the `kritika` database need an R2 backup? See [[backup-strategy]].
- Do Autobrr, Grafana, Immich, Paperless and Windmill have group-limited `authorization_policies` yet? See [[lldap]]. The inventory no longer lists `windmill`.
- Why were `jellyfin`, `jellyplex-watched` and `windmill` removed, and what is the new `silo` app? See [[app-inventory]].
