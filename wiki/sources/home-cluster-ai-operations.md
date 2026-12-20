---
title: home-cluster docs — AI Operations
type: source
source: raw/2026-12-20-home-cluster-ai-operations-f1ff372.md
previous_sources:
  - raw/2026-12-13-home-cluster-ai-operations-f9e812c.md
  - raw/2026-12-06-home-cluster-ai-operations-21c1bc5.md
author: Mike Chester
url: https://github.com/mchestr/home-cluster/blob/f1ff372c06814ac72aae7eed4176267232fa88d2/docs/src/notes/ai-operations.md
commit: f1ff372
created: 2026-12-06
updated: 2026-12-20
tags: [home-cluster, ai, claude-code, codex, runbook]
---

# home-cluster docs — AI Operations

## Summary

New docs page that describes how the owner uses AI on the [[home-cluster]]: the in-cluster [[claude-code-remote-control]] pod (Codex until `21c1bc5`, [[codex-remote-control]]), repository skills, how fixes are documented, the review and approval gates, and [[kritika]]. Hermes and its Signal channel were described until `f9e812c` and are gone at `f1ff372`.

## Key points

- Since `f9e812c` the owner hands an alert to Claude Code from claude.ai/code or the Claude app. (Versions `21c1bc5` and earlier described Codex and the ChatGPT app.) Claude inspects Kubernetes and Flux, compares with manifests and past incidents, and prepares a pull request for Git-managed fixes. Live fixes follow approval rules.
- Sign-in uses the owner's claude.ai account (`claude auth login`, `claude remote-control` once, `~/.remote-control-ready`, restart). [[memini]] uses a separate OpenAI API key through [[external-secrets]].
- Skills live in `.agents/skills/`: `add-app`, `renovate-review`, `home-assistant-config`, `ceph-nvme-recovery`, `volsync-restore`. The `ops` agent is `.claude/agents/ops.md` ([[home-cluster-ops-agent]]); at `21c1bc5` it was `.codex/agents/ops.toml`.
- Documenting fixes: Claude starts at the knowledge base index, reads matching incidents and procedures, and offers to record a new fix. The `kb-ingest` skill turns the record into an issue or SOP.
- Four gates: [[kritika]] review with the rules in `.kritika.yaml` (hosted Codex review until `f9e812c`; the Code Review Rules in [[home-cluster-agents-md]] now guide Claude's `renovate-review` skill); the Kritika confidence check (4/5) on in-repo Renovate PRs; Flate and Flux Diff plus Renovate package rules; approval rules for live cluster actions (auto mode with the classifier since `f9e812c`). See [[renovate-risk-review]].
- [[hermes]]: removed from the page at `f1ff372`. At `21c1bc5` Alertmanager sent firing alert groups to a Hermes receiver and a queue created "Alertmanager triage" jobs. At `f9e812c` the page describes the Hermes Webapp with Authelia sign-in instead, and no longer describes the triage webhook. A Signal daemon gives Hermes a text channel.
- The page has Webapp Basic-auth restore steps (at `f9e812c`; stop and rollback steps for webhook delivery at `21c1bc5`), and enrolment steps for Signal (port-forward to loopback, QR link or SMS registration).

## Data and quotes

> "Each model run uses the existing ChatGPT sign-in and has an empty tool allowlist."

Phone numbers and account IDs for Signal go in the `hermes` 1Password item, not in the wiki.

Version `f9e812c` returned the page to Claude Code ([[claude-code-remote-control]]). Sign-in is `claude auth login`, a one-time `claude remote-control` in the checkout, `~/.remote-control-ready`, a restart, then the `home-cluster` session in claude.ai/code. The `ops` agent is `.claude/agents/ops.md` again. The approval gate says sessions run in auto mode: argument-free reads and listed MCP tools run, Secret, kubeconfig and endpoint-override commands ask, and the auto-mode classifier decides the rest. The "Hermes alert triage" section became "Hermes": the Hermes Webapp signs in through Authelia (the `hermes-dashboard` public OIDC client with PKCE, two-factor for `admin`), the page has Basic-auth restore steps and says Git-granted MCP reads apply at the next startup. The alert-triage webhook, queue and rollback text is gone. The Hermes row joined the services table. The FAQ answers which AI services use a ChatGPT sign-in ([[home-cluster-faq]]).

Version `f1ff372` removed the whole Hermes section (Webapp sign-in, Basic-auth restore, MCP grants) and the "Signal for Hermes" section (daemon, enrolment, limits), along with the `hermes-alert-triage` and `kritika-planned` anchors. The review gate row is now "Kritika review": Kritika reviews pull requests with `.kritika.yaml` and posts a summary and inline findings, and the `renovate-review` skill follows the Code Review Rules when Claude reviews an update. The tools table lists Kritika (publishes the `Kritika / Review` merge check) in place of Hermes and hosted Codex review ([[hermes]], [[kritika]]).

## Connections

- [[codex-remote-control]], [[hermes]], [[kritika]], [[in-cluster-ai-stack]], [[renovate-risk-review]], [[memini]].

## Open questions

- The page does not say which Hermes version or model the triage uses beyond the ChatGPT sign-in.
