---
title: home-cluster docs — AI Operations
type: source
source: raw/2026-12-06-home-cluster-ai-operations-21c1bc5.md
author: Mike Chester
url: https://github.com/mchestr/home-cluster/blob/21c1bc5a1cf2f2bafb8fa783a8c86474bdd48fe8/docs/src/notes/ai-operations.md
commit: 21c1bc5
created: 2026-12-06
updated: 2026-12-06
tags: [home-cluster, ai, codex, runbook]
---

# home-cluster docs — AI Operations

## Summary

New docs page that describes how the owner uses AI on the [[home-cluster]]: the in-cluster [[codex-remote-control]] pod, repository skills, how fixes are documented, the review and approval gates, Hermes alert triage with a Signal channel, and [[kritika]].

## Key points

- The owner hands an alert to Codex from the ChatGPT app on a phone. Codex inspects Kubernetes and Flux, compares with manifests and past incidents, and prepares a pull request for Git-managed fixes. Live fixes follow approval rules.
- Sign-in uses the owner's ChatGPT subscription (`codex login --device-auth`, restart, pair). [[memini]] uses a separate OpenAI API key through [[external-secrets]].
- Skills live in `.agents/skills/`: `add-app`, `renovate-review`, `home-assistant-config`, `ceph-nvme-recovery`, `volsync-restore`. The `ops` agent is `.codex/agents/ops.toml`.
- Documenting fixes: Codex starts at the knowledge base index, reads matching incidents and procedures, and offers to record a new fix. The `kb-ingest` skill turns the record into an issue or SOP.
- Four gates: hosted Codex review against the Code Review Rules in [[home-cluster-agents-md]]; the [[kritika]] confidence check (4/5) on in-repo Renovate PRs; Flate and Flux Diff plus Renovate package rules; approval rules for live cluster actions. See [[renovate-risk-review]].
- [[hermes]]: Alertmanager sends firing alert groups to a Hermes receiver. A queue creates one-shot triage jobs. Reports are titled "Alertmanager triage". A Signal daemon gives Hermes a text channel.
- The page has stop and rollback steps for Hermes webhook delivery, and enrolment steps for Signal (port-forward to loopback, QR link or SMS registration).

## Data and quotes

> "Each model run uses the existing ChatGPT sign-in and has an empty tool allowlist."

Phone numbers and account IDs for Signal go in the `hermes` 1Password item, not in the wiki.

## Connections

- [[codex-remote-control]], [[hermes]], [[kritika]], [[in-cluster-ai-stack]], [[renovate-risk-review]], [[memini]].

## Open questions

- The page does not say which Hermes version or model the triage uses beyond the ChatGPT sign-in.
