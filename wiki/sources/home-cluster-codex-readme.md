---
title: home-cluster Codex README
type: source
source: raw/2026-12-06-home-cluster-codex-readme-21c1bc5.md
author: Mike Chester
url: https://github.com/mchestr/home-cluster/blob/21c1bc5a1cf2f2bafb8fa783a8c86474bdd48fe8/kubernetes/apps/ai/codex/README.md
commit: 21c1bc5
created: 2026-12-06
updated: 2026-12-13
tags: [home-cluster, ai, codex, security, runbook]
removed_upstream: f9e812c
---

# home-cluster Codex README

> [!note] Removed upstream
> Commit `f9e812c` no longer has `kubernetes/apps/ai/codex/README.md`. The content stays in git history and in the raw file. The in-cluster agent is Claude Code again ([[home-cluster-claude-code-readme]], [[claude-code-remote-control]]). The `codex` Kustomization became `claude-code` ([[home-cluster-app-inventory]]). The FAQ says the owner tried Codex for a while and moved back ([[home-cluster-faq]]).

## Summary

Setup and limits of the in-cluster Codex Remote Control server. It replaces [[home-cluster-claude-code-readme]]. See [[codex-remote-control]].

## Key points

- The container has `cluster-admin`, Talos credentials and GitHub push access, and MCP servers for Kubernetes, Flux Operator, memini and Home Assistant.
- The pod is the sandbox: `sandbox_mode = "danger-full-access"`, `approval_policy = "on-request"`. The Codex sandbox cannot start on Talos (`user.max_user_namespaces` is 0). `/etc/codex/requirements.toml` fixes the allowed modes.
- The guard is the `prompt` rules in `.codex/rules/default.rules`. A command that no rule matches runs with no prompt.
- Kubernetes and Flux Operator MCP servers start read-only, and every MCP call prompts. The page says MCP write approval is unproven.
- `codex remote-control` is experimental. OpenAI documents phone control only for a Mac or Windows host.
- The 1Password item `codex` holds `GITHUB_TOKEN`, `TALOSCONFIG` and `HASS_TOKEN`.
- Bootstrap: exec into the pod, `codex login --device-auth`, restart the deployment, `codex remote-control pair`, enter the code in the app.
- Seven post-deploy tests check that prompts and limits hold.
- `~/.codex` is on a 5Gi PVC that [[volsync]] backs up, including the ChatGPT login. The Claude Code PVC was not backed up.
- Tools are pinned in `resources/tools.env` and updated by [[renovate]]. `terraform` is installed. The Codex pod does not run VolSync restores.

## Data and quotes

> "Any command that no rule matches runs without a prompt, with the full reach of the pod."

## Connections

- [[codex-remote-control]], [[in-cluster-ai-stack]], [[security-posture]], [[home-cluster-ai-operations]].

## Open questions

- Does an MCP write wait for approval under `on-request`? The README says to prove it before enabling writes.
