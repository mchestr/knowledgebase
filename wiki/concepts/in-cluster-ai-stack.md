---
title: In-cluster AI stack
type: concept
aliases: [ai namespace]
created: 2026-10-18
updated: 2026-12-06
tags: [home-cluster, ai]
---

# In-cluster AI stack

## Definition

The AI services in the `ai` namespace of the [[home-cluster]], plus the review services around them. At `21c1bc5` they use hosted models (ChatGPT sign-in and the OpenAI API), not local GPUs ([[home-cluster-readme]], [[home-cluster-ai-operations]]).

## Details

| Service | Role | Gateway |
| --- | --- | --- |
| [[codex-remote-control]] | Codex server for remote cluster repair from the ChatGPT app | none |
| [[hermes]] (+ `signal-cli`) | Alert triage and a Signal text channel | `envoy-internal` |
| [[memini]] | Agent memory; OpenAI API for embeddings and chat | `envoy-internal` |
| [[kritika]] (`kritika-system`) | Pull request review and the `Kritika / Review` check | both gateways |

Sources: [[home-cluster-agents-md]], [[home-cluster-app-inventory]].

Skills live in `.agents/skills/` (`add-app`, `renovate-review`, `home-assistant-config`, `ceph-nvme-recovery`, `volsync-restore`). The `ops` agent is `.codex/agents/ops.toml`. Hosted Codex review checks pull requests against the Code Review Rules in `AGENTS.md` ([[renovate-risk-review]], [[home-cluster-ai-operations]]).

> [!note] Replaced services
> Up to `f836cbc` the stack was [[litellm]] (OpenRouter), text-embeddings (TEI), [[memini]] and [[claude-code-remote-control]]. Commit `21c1bc5` removed all but memini ([[home-cluster-app-inventory]]).

## Evidence

- [[home-cluster-readme]], [[home-cluster-agents-md]], [[home-cluster-ai-operations]], [[home-cluster-codex-readme]].

## Related

- [[security-posture]], [[gitops]].
