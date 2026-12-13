---
title: home-cluster claude-code README
type: source
source: raw/2026-12-13-home-cluster-claude-code-readme-f9e812c.md
previous_sources:
  - raw/2026-11-08-home-cluster-claude-code-readme-924c31d.md
  - raw/2026-10-18-home-cluster-claude-code-readme.md
author: Mike Chester
url: https://github.com/mchestr/home-cluster/blob/f9e812cdbdb90ed32983874c7520024ec9205666/kubernetes/apps/ai/claude-code/README.md
commit: f9e812c
created: 2026-10-18
updated: 2026-12-13
tags: [home-cluster, ai, claude-code]
removed_upstream: 21c1bc5
---

# home-cluster claude-code README

> [!note] Removed, then restored upstream
> Commit `21c1bc5` removed this README and the `claude-code` Kustomization when Codex took over ([[home-cluster-codex-readme]], [[codex-remote-control]]). Commit `f9e812c` has both again ([[home-cluster-app-inventory]]). The FAQ says the owner tried Codex for a while and moved back to Claude Code ([[home-cluster-faq]]).

## Summary

How Claude Code runs in the cluster as a Remote Control server, so the owner can fix the cluster from claude.ai/code or the Claude app. See [[claude-code-remote-control]].

## Key points

- Reach: `cluster-admin`, talosctl, gh with push access, and the kubernetes, flux-operator, memini and Home Assistant MCP servers. The guard is the permission mode. Since `f9e812c` sessions start in auto mode: the `.claude/settings.json` allowlist runs, `ask` rules prompt, and the classifier decides the rest. Without auto mode, anything outside the allowlist waits for approval in the app.
- 1Password item `claude-code`: `GITHUB_TOKEN` (fine-grained PAT on `mchestr/home-cluster`, contents and PRs read/write), `TALOSCONFIG` (admin talosconfig), `HASS_TOKEN` (non-admin Home Assistant user for the `/api/mcp/assist` MCP server). Without `HASS_TOKEN` the ExternalSecret does not sync and the pod cannot start. An empty value skips the server.
- Remote Control needs a full claude.ai login. A `claude setup-token` token is rejected. The first run is interactive. The pod only sleeps until `~/.remote-control-ready` exists.
- Bootstrap: exec into `deploy/claude-code` in `ai`, `claude auth login`, `claude remote-control` in `~/home-cluster` (answer y twice, then Ctrl-C), `touch ~/.remote-control-ready`, restart the deployment.
- Each new session gets its own git worktree. The session name is `home-cluster`.
- `~/.claude` is on the 20Gi `claude-code` PVC. Since `f9e812c` [[volsync]] backs it up to R2, including the login. Before that it was not backed up on purpose. See the version note below for the restore steps.
- Remote Control does not start if `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` or `DISABLE_GROWTHBOOK` is set.
- `terraform` is installed. The ExternalSecret also copies `CLOUDFLARE_TERRAFORM_TOKEN` (item `cloudflare`), `OP_CONNECT_TOKEN` (item `1password`) and `TERRAFORM_TOKEN` (item `terraform`, as `TF_TOKEN_app_terraform_io`) from the vault, so `task terraform:cf:*` needs no `op` ([[cloudflare-terraform]]).
- There is no `op` CLI, so `talos:apply-node` (`op inject`) still needs the Mac.

## Data and quotes

The app has an outbound-only NetworkPolicy (`app/networkpolicy.yaml`, "Remote Control is outbound-only") ([[home-cluster-app-inventory]]).

Version `924c31d` added terraform and three vault tokens. Version `e36a8c8` said that all 1Password tasks, including terraform, still needed the Mac.

Version `f9e812c` has the file again. The server starts sessions in auto mode, adds the memini and Home Assistant MCP servers, and has a "Guards" list: read-only `kubectl` and `flux` go to the auto-mode classifier (only argument-free reads are allowlisted), commands that mention secrets, `config view`, `--raw`, `--server`, `-s`, `-f` or `-k`, template files, and `flux --server` always ask. The MCP servers start read-only and the kubernetes server cannot read Secrets. The entrypoint starts Remote Control only after a fresh fetch of `origin/main` whose `.claude/settings.json` matches the checkout. It deletes `.claude/settings.local.json`, plugins and permission rules in `~/.claude/settings.json` on each start. The `install-tools` init container has no Kubernetes token and checks SHA-256 of pinned tools. The 20Gi `claude-code` PVC now has a VolSync backup that includes the claude.ai login. The PVC restore uses the bootstrap snapshot first, so pause the ReplicationSource, pick the newest snapshot from before the loss with `task volsync:list APP=claude-code NS=ai`, and restore it from a workstation with `task volsync:restore APP=claude-code NS=ai PREVIOUS=<n>`. `memini-secret` and the Cloudflare, 1Password Connect and Terraform Cloud items are shared with other apps.

## Connections

- [[claude-code-remote-control]], [[security-posture]], [[in-cluster-ai-stack]].

## Open questions

- None.
