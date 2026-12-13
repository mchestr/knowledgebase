---
title: home-cluster docs — AI Operations
type: source
source: raw/2026-12-13-home-cluster-ai-operations-f9e812c.md
previous_sources:
  - raw/2026-12-06-home-cluster-ai-operations-21c1bc5.md
author: Mike Chester
url: https://github.com/mchestr/home-cluster/blob/f9e812cdbdb90ed32983874c7520024ec9205666/docs/src/notes/ai-operations.md
commit: f9e812c
created: 2026-12-06
updated: 2026-12-13
tags: [home-cluster, ai, claude-code, codex, runbook]
---

# home-cluster docs — AI Operations

## Summary

New docs page that describes how the owner uses AI on the [[home-cluster]]: the in-cluster [[claude-code-remote-control]] pod (Codex until `21c1bc5`, [[codex-remote-control]]), repository skills, how fixes are documented, the review and approval gates, Hermes alert triage with a Signal channel, and [[kritika]].

## Key points

- Since `f9e812c` the owner hands an alert to Claude Code from claude.ai/code or the Claude app. (Versions `21c1bc5` and earlier described Codex and the ChatGPT app.) Claude inspects Kubernetes and Flux, compares with manifests and past incidents, and prepares a pull request for Git-managed fixes. Live fixes follow approval rules.
- Sign-in uses the owner's claude.ai account (`claude auth login`, `claude remote-control` once, `~/.remote-control-ready`, restart). [[memini]] uses a separate OpenAI API key through [[external-secrets]].
- Skills live in `.agents/skills/`: `add-app`, `renovate-review`, `home-assistant-config`, `ceph-nvme-recovery`, `volsync-restore`. The `ops` agent is `.claude/agents/ops.md` ([[home-cluster-ops-agent]]); at `21c1bc5` it was `.codex/agents/ops.toml`.
- Documenting fixes: Claude starts at the knowledge base index, reads matching incidents and procedures, and offers to record a new fix. The `kb-ingest` skill turns the record into an issue or SOP.
- Four gates: hosted Codex review against the Code Review Rules in [[home-cluster-agents-md]]; the [[kritika]] confidence check (4/5) on in-repo Renovate PRs; Flate and Flux Diff plus Renovate package rules; approval rules for live cluster actions (auto mode with the classifier since `f9e812c`). See [[renovate-risk-review]].
- [[hermes]]: at `21c1bc5` Alertmanager sent firing alert groups to a Hermes receiver and a queue created "Alertmanager triage" jobs. At `f9e812c` the page describes the Hermes Webapp with Authelia sign-in instead, and no longer describes the triage webhook. A Signal daemon gives Hermes a text channel.
- The page has Webapp Basic-auth restore steps (at `f9e812c`; stop and rollback steps for webhook delivery at `21c1bc5`), and enrolment steps for Signal (port-forward to loopback, QR link or SMS registration).

## Data and quotes

> "Each model run uses the existing ChatGPT sign-in and has an empty tool allowlist."

Phone numbers and account IDs for Signal go in the `hermes` 1Password item, not in the wiki.

Version `f9e812c` returned the page to Claude Code ([[claude-code-remote-control]]). Sign-in is `claude auth login`, a one-time `claude remote-control` in the checkout, `~/.remote-control-ready`, a restart, then the `home-cluster` session in claude.ai/code. The `ops` agent is `.claude/agents/ops.md` again. The approval gate says sessions run in auto mode: argument-free reads and listed MCP tools run, Secret, kubeconfig and endpoint-override commands ask, and the auto-mode classifier decides the rest. The "Hermes alert triage" section became "Hermes": the Hermes Webapp signs in through Authelia (the `hermes-dashboard` public OIDC client with PKCE, two-factor for `admin`), the page has Basic-auth restore steps and says Git-granted MCP reads apply at the next startup. The alert-triage webhook, queue and rollback text is gone. The Hermes row joined the services table. The FAQ answers which AI services use a ChatGPT sign-in ([[home-cluster-faq]]).

## Connections

- [[codex-remote-control]], [[hermes]], [[kritika]], [[in-cluster-ai-stack]], [[renovate-risk-review]], [[memini]].

## Open questions

- The page does not say which Hermes version or model the triage uses beyond the ChatGPT sign-in.
