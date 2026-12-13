---
title: Kritika
type: entity
kind: software
aliases: [Kritika / Review]
created: 2026-12-06
updated: 2026-12-13
tags: [home-cluster, ai, ci, renovate]
---

# Kritika

## Summary

A pull request review service (home-operations/kritika) in the `kritika-system` namespace. It publishes the `Kritika / Review` commit status that gates [[renovate]] pull requests in the [[home-cluster]] ([[home-cluster-ai-operations]]).

## Facts

- A GitHub App receives pull request webhooks. A ChatGPT-backed reviewer uses a repository index to post a summary and inline findings ([[home-cluster-ai-operations]]).
- Config excludes forks and selects the repository's Renovate bot PRs for a confidence gate. Automatic fixes and PR approvals are off ([[home-cluster-ai-operations]]).
- A completed review must score at least 4/5 for in-repo Renovate PRs. It can carry a score forward for an unchanged patch and can report success for skipped reviews, including reviews capped by plan limits ([[home-cluster-upgrade-procedures]]).
- The rollout plan is to require `Kritika / Review` beside `CI Success` in the main branch ruleset, before removing the Codex wait job ([[home-cluster-upgrade-procedures]]).
- Retry: check the commit status and the Kritika dashboard, comment `@pongobot review` (`@bortybot review` until `f9e812c`), then check the status again ([[home-cluster-upgrade-procedures]]).
- Runs as `kritika` (both gateways, gateway-only ingress and `kube-apiserver` policy) with a `kritika-database` CNPG Kustomization ([[home-cluster-app-inventory]]). The database is one PostgreSQL instance on Ceph with no R2 backup in its configuration ([[home-cluster-storage]]).

> [!question] Unverified
> The page names the "Codex wait job" and says the rule applies "once Kritika is publishing statuses". The sources do not say whether the ruleset change has been made.

## Related

- [[renovate-risk-review]], [[in-cluster-ai-stack]], [[cloudnative-pg]].
