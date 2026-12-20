---
title: In-cluster AI stack
type: concept
aliases: [ai namespace]
created: 2026-10-18
updated: 2026-12-20
tags: [home-cluster, ai]
---

# In-cluster AI stack

## Definition

The AI services in the `ai` namespace of the [[home-cluster]], plus the review services around them. At `f1ff372` they use hosted models (ChatGPT sign-in and the OpenAI API), not local GPUs ([[home-cluster-readme]], [[home-cluster-ai-operations]]).

## Details

| Service | Role | Gateway |
| --- | --- | --- |
| [[claude-code-remote-control]] | Claude Code server for remote cluster repair from claude.ai/code or the Claude app | none |
| [[hermes]] (+ `signal-cli`) | Removed at `f1ff372`. Chat agent with the Hermes Webapp and a Signal text channel | `envoy-internal` |
| [[memini]] | Agent memory; OpenAI API for embeddings and chat | `envoy-internal` |
| [[kritika]] (`kritika-system`) | Pull request review and the `Kritika / Review` check | both gateways |

Sources: [[home-cluster-agents-md]], [[home-cluster-app-inventory]], [[home-cluster-faq]].

Skills live in `.agents/skills/` (`add-app`, `renovate-review`, `home-assistant-config`, `ceph-nvme-recovery`, `volsync-restore`). The `ops` agent is `.claude/agents/ops.md` ([[home-cluster-ops-agent]]). Claude reads the skills through `.claude/skills`. Until `f9e812c` hosted Codex review checked pull requests against the Code Review Rules in `AGENTS.md`. At `f1ff372` [[kritika]] reviews with `.kritika.yaml`, and the `renovate-review` skill follows the Code Review Rules when Claude reviews an update ([[renovate-risk-review]], [[home-cluster-ai-operations]], [[home-cluster-readme]]).

> [!note] Codex interlude
> Commit `21c1bc5` replaced the in-cluster Claude Code server with [[codex-remote-control]]. Commit `f9e812c` restored Claude Code and removed Codex ([[home-cluster-faq]]). Hosted Codex pull request review stayed at `f9e812c` and is gone from the docs at `f1ff372`. [[kritika]] and [[memini]] (and [[hermes]] until `f9e812c`) use ChatGPT sign-ins or the OpenAI API, not the in-cluster agent.

> [!note] Replaced services
> Up to `f836cbc` the stack was [[litellm]] (OpenRouter), text-embeddings (TEI), [[memini]] and [[claude-code-remote-control]]. Commit `21c1bc5` removed all but memini ([[home-cluster-app-inventory]]).

## Evidence

- [[home-cluster-readme]], [[home-cluster-agents-md]], [[home-cluster-ai-operations]], [[home-cluster-claude-code-readme]], [[home-cluster-codex-readme]].

## Related

- [[security-posture]], [[gitops]].
