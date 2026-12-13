---
title: Claude Code Remote Control (in-cluster)
type: entity
kind: software
aliases: [claude-code, in-cluster Claude Code]
created: 2026-10-18
updated: 2026-12-13
tags: [home-cluster, ai, claude-code, security]
---

# Claude Code Remote Control (in-cluster)

> [!note] Replaced, then restored
> Commit `21c1bc5` removed the `claude-code` Kustomization and its README, and [[codex-remote-control]] took its role. Commit `f9e812c` has `claude-code` again and no `codex` ([[home-cluster-claude-code-readme]], [[home-cluster-app-inventory]]). The FAQ says the owner tried Codex for a while and moved back ([[home-cluster-faq]]).

## Summary

A Claude Code server in the `ai` namespace of the [[home-cluster]]. The owner connects to it from claude.ai/code or the Claude app to fix the cluster without the Mac ([[home-cluster-claude-code-readme]]).

## Facts

- Reach: `cluster-admin`, talosctl, gh with push access to `mchestr/home-cluster`, and the kubernetes and flux-operator MCP servers ([[home-cluster-claude-code-readme]]).
- Guard: the permission mode. Since `f9e812c` sessions start in auto mode. The `.claude/settings.json` allowlist runs at once, `ask` rules still prompt in the app and the auto-mode classifier approves or blocks everything else. If auto mode is not available, Claude Code starts in manual mode and anything outside the allowlist waits for approval ([[home-cluster-claude-code-readme]]).
- MCP servers: kubernetes, flux-operator, memini and Home Assistant. The first two start read-only. The kubernetes server cannot read Secrets ([[home-cluster-claude-code-readme]]).
- Home Assistant MCP server through a non-admin user's `HASS_TOKEN` (`/api/mcp/assist`, Assist-exposed entities only) ([[home-cluster-claude-code-readme]]).
- Always asks, even in auto mode: `kubectl` commands that mention secrets, `config view`, `--raw`, `--server`, `-s`, `-f` or `-k`, template files, and `flux --server`. The match is on text, so a flag such as `--field-selector` also asks ([[home-cluster-claude-code-readme]]).
- Startup checks: the entrypoint starts Remote Control only after a fresh fetch of `origin/main` and only when `.claude/settings.json` in the checkout matches it. It deletes `.claude/settings.local.json`, plugins and permission rules in `~/.claude/settings.json` each start. No marketplace plugins are installed ([[home-cluster-claude-code-readme]]).
- Shares `memini-secret` and the Cloudflare, 1Password Connect and Terraform Cloud items with other apps, so rotating them affects other apps too. Repository skills are read through `.claude/skills`, a link to `.agents/skills` ([[home-cluster-claude-code-readme]]).
- Network: an outbound-only NetworkPolicy. No HTTPRoute ([[home-cluster-claude-code-readme]], [[home-cluster-app-inventory]]).
- Login: a full claude.ai login, stored in `~/.claude` on the 20Gi `claude-code` PVC, which also holds the repository checkouts and worktrees. `claude setup-token` tokens are rejected ([[home-cluster-claude-code-readme]]).
- Backup: since `f9e812c` [[volsync]] backs up the whole PVC to R2, including the login. Before that the PVC was not backed up on purpose ([[home-cluster-claude-code-readme]]).
- `terraform` is installed, and the ExternalSecret copies the Cloudflare, 1Password Connect and Terraform Cloud tokens, so `task terraform:cf:*` runs without `op` ([[home-cluster-claude-code-readme]]).
- No `op` CLI. `talos:apply-node` still needs the Mac ([[home-cluster-claude-code-readme]]).
- The container installs Task ([[home-cluster-agents-md]]).
- The server has the knowledge base wiki cloned at `~/knowledgebase`. It reads `wiki/index.md` before it troubleshoots and offers to record new fixes ([[home-cluster-claude-code-agent-instructions]]).
- Its `CLAUDE.md` sets the ASD-STE100 writing style ([[home-cluster-claude-code-agent-instructions]]).
- The repository defines the `ops` subagent at `.claude/agents/ops.md` ([[home-cluster-ops-agent]]). Skills live in `.agents/skills/` ([[home-cluster-ai-operations]]).

## Bootstrap

1. Exec into the pod: `kubectl exec -it -n ai deploy/claude-code -- bash`.
2. Log in: `claude auth login`.
3. Run `cd ~/home-cluster && claude remote-control`. Answer y and y, then press Ctrl-C.
4. Run `touch ~/.remote-control-ready`, then exit.
5. Restart: `kubectl rollout restart -n ai deploy/claude-code`.

If the login expires, sessions stop. Run `claude auth login` again ([[home-cluster-claude-code-readme]]).

## Restore the PVC

If only the PVC is lost, the replacement uses the existing bootstrap snapshot, not the newest R2 backup. Run these steps from a workstation, not from the `claude-code` pod, because the restore task scales the deployment to zero ([[home-cluster-claude-code-readme]]).

1. Pause backups after the new claim is bound, then wait until no `volsync-src-claude-code` pod is running.

   ```bash
   kubectl -n ai patch replicationsource claude-code --type merge -p '{"spec":{"paused":true}}'
   ```

2. List the snapshots and pick the newest one from before the loss.

   ```bash
   task volsync:list APP=claude-code NS=ai
   ```

3. Restore it. `0` is the newest snapshot and `1` the one before it.

   ```bash
   task volsync:restore APP=claude-code NS=ai PREVIOUS=<n>
   ```

4. Check the data, then set `paused` back to `false`.

WARNING: Remote Control does not start if `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` or `DISABLE_GROWTHBOOK` is set.

## Related

- [[in-cluster-ai-stack]], [[security-posture]], [[renovate-risk-review]].
