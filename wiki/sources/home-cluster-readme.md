---
title: home-cluster README
type: source
source: raw/2026-12-20-home-cluster-readme-f1ff372.md
previous_sources:
  - raw/2026-12-13-home-cluster-readme-f9e812c.md
  - raw/2026-12-06-home-cluster-readme-21c1bc5.md
  - raw/2026-11-08-home-cluster-readme-924c31d.md
  - raw/2026-10-18-home-cluster-readme-e36a8c8.md
  - raw/2026-10-18-home-cluster-readme.md
author: Mike Chester
url: https://github.com/mchestr/home-cluster/blob/f1ff372c06814ac72aae7eed4176267232fa88d2/README.md
commit: f1ff372
created: 2026-10-18
updated: 2026-12-20
tags: [home-cluster, kubernetes]
---

# home-cluster README

## Summary

The front page of the [[home-cluster]] repository. It lists the core components, the observability stack, the in-cluster AI services, the cloud dependencies and the hardware. Flux applies the `kubernetes/` folder to the cluster ([[gitops]]).

## Key points

- Core components: [[authelia]] (with lldap as the user directory), [[volsync]], [[cilium]], [[cloudnative-pg]], Dragonfly, [[envoy-gateway]], [[external-secrets]], [[tuppr]], cert-manager, external-dns, [[rook-ceph]], [[talos-linux]].
- Observability: Fluent Bit, Grafana, Alertmanager, Pushover, Gatus, [[victorialogs]], Prometheus. See [[kube-prometheus-stack]].
- AI Operations: an in-cluster [[claude-code-remote-control]] server (claude.ai sign-in, Remote Control; [[codex-remote-control]] at `21c1bc5`), repository skills in `.agents/skills/`, the knowledge base, memini on the OpenAI API, and [[kritika]]. Before `21c1bc5` this was Claude Code, LiteLLM (OpenRouter), memini and text-embeddings.
- CI: GitHub Actions runs Flate on cluster changes and Renovate pull requests, posts the rendered changes and pre-pulls new images. [[kritika]] reviews pull requests with the rules in `.kritika.yaml` (hosted Codex review with the rules in `AGENTS.md` until `f9e812c`). Before `21c1bc5` an AI risk assessment gated Renovate automerge ([[renovate-risk-review]]).
- Cloud dependencies: 1Password, AWS SES (email), Cloudflare (tunnels, certificates, domains), Cloudflare R2 (backups), the OpenAI API (memini), Pushover. OpenRouter was listed until `924c31d`. Total cost is about $150 each year.
- Repository directories: `bootstrap/`, `docs/`, `kubernetes/{flux,components,apps}`, `talos/`, `terraform/` (Cloudflare).
- The repository started from `onedr0p/cluster-template`.

## Data and quotes

Hardware table:

| Device | Count | Purpose |
| --- | --- | --- |
| UDM-Pro-Max | 1 | Router ([[udm-pro-max]]) |
| USW-Pro-Aggregation | 1 | Switch |
| USW-Pro-Max-24-PoE | 1 | Switch |
| UAP-AC-Lite (U7 Pro XG since `f9e812c`) | 1 | WiFi AP |
| ER-10X | 1 | Switch |
| PiKVM V4 Mini | 1 | KVM |
| TESmart HDMI KVM Switch 8 Ports | 1 | KVM switch |
| CyberPower CP1500PFCRM2U | 1 | UPS |
| USP-PDU-Pro | 1 | PDU |
| UNAS Pro 8 (4x28TB, UniFi OS) | 1 | NAS ([[home-nas]]) |
| MS-01 i9-13900H (1TB OS, 2TB data, 96GB RAM) | 3 | Control plane ([[ms-01]]) |

Version `924c31d` changed only the CI line, from flux-local to flate. Version `e36a8c8` changed only the NAS row. Version `2ce9069` listed a Synology DS920+ with 2x8TB & 2x16TB disks, 20GB RAM and DSM.

Version `21c1bc5` renamed the AI section to "AI Operations". It lists Codex Remote Control, repository skills in `.agents/skills/`, the knowledge base, hosted Codex review, memini on the OpenAI API and Kritika. It no longer lists Claude Code, LiteLLM, text-embeddings or OpenRouter ([[codex-remote-control]], [[home-cluster-ai-operations]]).

Version `f9e812c` returned the AI Operations section to [[claude-code-remote-control]] (claude.ai account, claude.ai/code or the Claude app). Repository skills and the knowledge base now serve Claude. Live-operation approval rules link to `.claude/settings.json`. Hosted Codex review stays. The access point in the hardware table is a U7 Pro XG, not a UAP-AC-Lite. The rack photo is a relative image with a link to the network reference ([[home-cluster-network-reference]]). The Pushover line is reworded.

Version `f1ff372` replaced the hosted Codex review lines with [[kritika]]: it runs in the cluster (`kubernetes/apps/kritika-system/kritika/`), reviews pull requests with the rules in `.kritika.yaml`, publishes `Kritika / Review` and applies a confidence threshold to Renovate pull requests. The `renovate-review` skill uses the Code Review Rules in `AGENTS.md` when Claude reviews an update. Live cluster operations keep separate approval rules in `.claude/settings.json`. Hosted Codex review is no longer listed ([[renovate-risk-review]]).

## Connections

- [[home-cluster]], [[gitops]], [[home-nas]], [[ms-01]].

## Open questions

- None. Version `e36a8c8` settled the NAS conflict with [[home-cluster-networking]].
