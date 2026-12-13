---
title: Codex Remote Control (in-cluster)
type: entity
kind: software
aliases: [codex, in-cluster Codex]
created: 2026-12-06
updated: 2026-12-13
tags: [home-cluster, ai, codex, security]
---

# Codex Remote Control (in-cluster)

> [!note] Replaced
> Commit `f9e812c` has no `codex` Kustomization and no Codex README. The `claude-code` Kustomization took its place ([[claude-code-remote-control]], [[home-cluster-app-inventory]]). The owner "tried Codex for a while and moved back to Claude Code" ([[home-cluster-faq]]). The facts below describe the cluster at `21c1bc5`.

## Summary

A Codex server in the `ai` namespace of the [[home-cluster]]. The owner pairs it with the ChatGPT app on a phone and uses it to investigate alerts, prepare fixes and check recovery ([[home-cluster-ai-operations]], [[home-cluster-codex-readme]]). It replaced [[claude-code-remote-control]] at commit `21c1bc5` and was itself replaced by it at `f9e812c`.

## Facts

- Reach: `cluster-admin`, Talos credentials, GitHub push access, and MCP servers for Kubernetes, Flux Operator, memini and Home Assistant ([[home-cluster-codex-readme]]).
- Guard: `approval_policy = "on-request"` and `prompt` rules in `.codex/rules/default.rules`. The pod is the sandbox, so a command that no rule matches runs with no prompt ([[home-cluster-codex-readme]]).
- Kubernetes and Flux Operator MCP servers are read-only and every MCP call prompts ([[home-cluster-codex-readme]]).
- Login: the owner's ChatGPT subscription, stored in `~/.codex` on the `codex` PVC, which [[volsync]] backs up ([[home-cluster-codex-readme]], [[home-cluster-app-inventory]]).
- It uses the knowledge base at `~/knowledgebase` and offers to record new fixes ([[home-cluster-agents-md]], [[home-cluster-ai-operations]]).
- Skills in `.agents/skills/` and the `ops` agent in `.codex/agents/ops.toml` ([[home-cluster-ai-operations]]).
- Network: "other policy" in the inventory, no HTTPRoute ([[home-cluster-app-inventory]]).
- The container does not install Task. It has `terraform` ([[home-cluster-agents-md]], [[home-cluster-codex-readme]]).

## Bootstrap

1. Exec into the pod: `kubectl exec -it -n ai deploy/codex -- bash`.
2. Run `codex login --device-auth` and sign in with the ChatGPT account.
3. Exit, then run `kubectl rollout restart -n ai deploy/codex`.
4. Run `kubectl exec -n ai deploy/codex -- codex remote-control pair`.
5. Enter the pairing code in the ChatGPT app. The machine name is `codex`.

> [!warning] Experimental
> `codex remote-control` is experimental. OpenAI documents phone control only for a Mac or Windows host, so a new version can break the app ([[home-cluster-codex-readme]]).

## Related

- [[in-cluster-ai-stack]], [[security-posture]], [[kritika]], [[hermes]], [[renovate-risk-review]].
