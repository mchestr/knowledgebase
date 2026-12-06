---
title: Hermes
type: entity
kind: software
aliases: [Hermes agent, signal-cli]
created: 2026-12-06
updated: 2026-12-06
tags: [home-cluster, ai, alerts]
---

# Hermes

## Summary

An agent (NousResearch hermes-agent) in the `ai` namespace that triages firing alerts for the [[home-cluster]] and talks to the owner over Signal ([[home-cluster-ai-operations]]).

## Facts

- Alertmanager pushes firing alert groups to an internal Hermes receiver beside Pushover. A queue creates one-shot jobs for new warning, error and critical alerts. A read-only collector gathers workload conditions and warning event reasons ([[home-cluster-ai-operations]]).
- Each model run uses the ChatGPT sign-in and has an empty tool allowlist. Reports are titled "Alertmanager triage" under Sessions, then Automation ([[home-cluster-ai-operations]]).
- To change anything, the owner brings a report into a chat with the `alertmanager-triage` skill. Hermes shows the exact change and waits for approval. Git-managed fixes go through a PR ([[home-cluster-ai-operations]]).
- To stop triage, remove the webhook from the Alertmanager receiver through Git ([[home-cluster-ai-operations]]).
- Signal runs in its own `signal-cli` pod. Its admin endpoint is loopback only. A proxy allows only health and event reads, text, typing, reaction and contact lookups. Cilium limits egress to DNS and TCP 443. VolSync backs up the device state daily ([[home-cluster-ai-operations]]).
- Enrolment uses a `kubectl port-forward` to loopback. The Signal numbers go in the `hermes` 1Password item, not in the wiki.
- Inventory: `hermes` is on `envoy-internal` with `volsync` and "other policy". `signal-cli` and `signal-cli-access` are separate Kustomizations ([[home-cluster-app-inventory]]).

## Related

- [[codex-remote-control]], [[in-cluster-ai-stack]], [[kube-prometheus-stack]], [[security-posture]].
