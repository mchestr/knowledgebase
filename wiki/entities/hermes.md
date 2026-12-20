---
title: Hermes
type: entity
kind: software
aliases: [Hermes agent, signal-cli]
created: 2026-12-06
updated: 2026-12-20
tags: [home-cluster, ai, alerts]
---

# Hermes

## Summary

> [!note] Removed upstream
> At `f1ff372` the `hermes`, `signal-cli` and `signal-cli-access` Kustomizations are gone from the inventory ([[home-cluster-app-inventory]]). The Hermes and Signal sections are gone from [[home-cluster-ai-operations]], the FAQ no longer mentions Hermes ([[home-cluster-faq]]) and the `hermes-alert-triage` anchors are removed ([[home-cluster-observability]]). The sources do not say why. The facts below describe `f9e812c` and earlier.

An agent (NousResearch hermes-agent) in the `ai` namespace of the [[home-cluster]]. The owner reaches it through the Hermes Webapp and Signal ([[home-cluster-ai-operations]]). At `21c1bc5` it also triaged firing alerts.

## Facts

- Webapp: sign-in goes through [[authelia]]. The internal gateway and the `hermes-dashboard` OIDC client both need two factors for the `admin` group. The Webapp uses a public client with PKCE and returns to `https://hermes.chestr.dev/auth/callback`. After the switch from the legacy dashboard, reload open tabs and sign in again ([[home-cluster-ai-operations]]).
- To restore Basic sign-in: restore the `HERMES_DASHBOARD_BASIC_AUTH_USERNAME` and `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD` mappings in the Hermes ExternalSecret, check both keys sync to `hermes-secret`, remove the managed `dashboard.oauth` settings from `/opt/data/config.yaml` while Hermes is stopped, keep `webapp.public_url` and `dashboard.trusted_proxies`, restart and check for password sign-in ([[home-cluster-ai-operations]]).
- MCP reads granted through Git take effect at the next startup. Remove any separate operator grant from `command_allowlist` in `/opt/data/config.yaml`. Generic Kubernetes resource reads need approval because they can return Secret values. Skills come from a read-only copy of the verified `origin/main` ([[home-cluster-ai-operations]]).
- Chat uses a ChatGPT sign-in ([[home-cluster-faq]]).
- Image: `hermes-agent` v1.0.2 at `f9e812c` (v0.23.6 at `21c1bc5`) ([[home-cluster-app-inventory]]).

> [!warning] Contradiction
> [[home-cluster-ai-operations]] at `21c1bc5` describes an Alertmanager webhook, a queue and "Alertmanager triage" reports. At `f9e812c` the page has no triage section, and the observability page says Pushover notifies the owner ([[home-cluster-observability]]). The sources do not say whether the webhook still exists. The facts below about triage come from `21c1bc5`.

- Alertmanager pushes firing alert groups to an internal Hermes receiver beside Pushover. A queue creates one-shot jobs for new warning, error and critical alerts. A read-only collector gathers workload conditions and warning event reasons ([[home-cluster-ai-operations]]).
- Each model run uses the ChatGPT sign-in and has an empty tool allowlist. Reports are titled "Alertmanager triage" under Sessions, then Automation ([[home-cluster-ai-operations]]).
- To change anything, the owner brings a report into a chat with the `alertmanager-triage` skill. Hermes shows the exact change and waits for approval. Git-managed fixes go through a PR ([[home-cluster-ai-operations]]).
- To stop triage, remove the webhook from the Alertmanager receiver through Git ([[home-cluster-ai-operations]]).
- Signal runs in its own `signal-cli` pod. Its admin endpoint is loopback only. A proxy allows only health and event reads, text, typing, reaction and contact lookups. Cilium limits egress to DNS and TCP 443. VolSync backs up the device state daily ([[home-cluster-ai-operations]]).
- Enrolment uses a `kubectl port-forward` to loopback. The Signal numbers go in the `hermes` 1Password item, not in the wiki.
- Inventory: `hermes` is on `envoy-internal` with `volsync`. Its policy was "other policy" at `21c1bc5` and is "gateway-only ingress + kube-apiserver entity" at `f9e812c`. `signal-cli` and `signal-cli-access` are separate Kustomizations ([[home-cluster-app-inventory]]).

## Related

- [[claude-code-remote-control]], [[in-cluster-ai-stack]], [[kube-prometheus-stack]], [[security-posture]].
