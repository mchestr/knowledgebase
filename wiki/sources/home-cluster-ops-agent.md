---
title: home-cluster ops agent
type: source
source: raw/2026-12-13-home-cluster-ops-agent-f9e812c.md
previous_sources:
  - raw/2026-10-18-home-cluster-ops-agent.md
author: Mike Chester
url: https://github.com/mchestr/home-cluster/blob/f9e812cdbdb90ed32983874c7520024ec9205666/.claude/agents/ops.md
commit: f9e812c
created: 2026-10-18
updated: 2026-12-13
tags: [home-cluster, agents, ai]
removed_upstream: 21c1bc5
---

# home-cluster ops agent

> [!note] Removed, then restored upstream
> Commit `21c1bc5` removed `.claude/agents/ops.md` and moved the `ops` agent to `.codex/agents/ops.toml`. Commit `f9e812c` has `.claude/agents/ops.md` again, with the same content as `e36a8c8` ([[home-cluster-ai-operations]]).

## Summary

A Claude Code subagent definition (`ops`, model sonnet) for cluster operations: investigate state, debug workloads, read logs, reconcile Flux. See [[claude-code-remote-control]].

## Key points

- Tools: `Read`, the `kubernetes` MCP server (pods, events, nodes, resources: get, list, create, delete, scale, exec) and the `flux-operator` MCP server (reconcile, suspend, resume, apply, delete, search docs).
- The tool list includes write tools: `pods_delete`, `resources_delete`, `resources_create_or_update`, `apply_kubernetes_manifest`, `install_flux_instance`.
- Method: check pod status and events, read logs (`previous: true` for crashes), compare with `kubernetes/apps/`, check Flux conditions, prefer MCP tools over kubectl commands for the user.
- Stack summary: rook-ceph, openebs, volsync; cilium, multus, envoy-gateway, cloudflare tunnel, external-dns; external-secrets with 1Password.

## Data and quotes

None.

Version `f9e812c` has the file again at `.claude/agents/ops.md`. Only the URL line changed, so the content matches `e36a8c8`.

## Connections

- [[claude-code-remote-control]], [[flux]], [[security-posture]].

## Open questions

- None.
