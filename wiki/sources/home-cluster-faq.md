---
title: home-cluster docs — FAQ
type: source
source: raw/2026-12-13-home-cluster-faq-f9e812c.md
author: Mike Chester
url: https://github.com/mchestr/home-cluster/blob/f9e812cdbdb90ed32983874c7520024ec9205666/docs/src/notes/faq.md
commit: f9e812c
created: 2026-12-13
updated: 2026-12-13
tags: [home-cluster, faq]
---

# home-cluster docs — FAQ

## Summary

New docs page with short answers to design questions about the [[home-cluster]]. Several answers moved here from other docs pages ([[home-cluster-observability]], [[home-cluster-bootstrap]], [[home-cluster-upgrade-procedures]]).

## Key points

- [[victorialogs]] replaced Loki because Loki needed Grafana to search logs, was hard to configure and was slow for one-off searches. VictoriaLogs has a built-in query page.
- Fluent Bit was chosen after Vector and Promtail. It gives logs from different apps consistent labels, at about 10 mCPU and 15 MB of memory.
- Off-cluster monitoring exists because an alert from inside the cluster might never reach the owner's phone if the home connection fails. Healthchecks.io detects a missing heartbeat. UptimeRobot checks the connection from the internet. Pushover cost $5.
- Gateways: `envoy-internal` (`10.0.20.100`, LAN and WireGuard, Authelia checks each request under `internal-secure`) and `envoy-external` (`10.0.20.200`, LAN and internet through the tunnel, no gateway login, apps handle sign-in and some use Authelia as OIDC provider). If Authelia is down, the internal gateway blocks requests and `AutheliaDown` fires. Plex, Immich, Home Assistant and the Authelia sign-in page use the external gateway. See [[internal-vs-external-gateway]].
- Talos' default CNI is disabled and [[cilium]] is installed at bootstrap. CoreDNS is managed by [[flux]] because that makes upgrades easier.
- Flux normally rolls back a failed Helm upgrade. Apps that migrate data use `RetryOnFailure`, because the previous app version can fail against the migrated schema.
- In-cluster repository work runs on Claude Code with the owner's claude.ai account, not ChatGPT. The owner "tried Codex for a while and moved back to Claude Code". [[hermes]] uses a ChatGPT sign-in, [[kritika]] uses a ChatGPT provider, and [[memini]] calls the OpenAI API with a separate key from [[external-secrets]].
- A repository skill gives the steps for a repeated task. `AGENTS.md` gives rules across tasks. The knowledge base keeps incident history, evidence and the procedures that came from it.

## Data and quotes

> "I tried Codex for a while and moved back to Claude Code."

## Connections

- [[claude-code-remote-control]], [[codex-remote-control]], [[in-cluster-ai-stack]], [[app-deployment-pattern]].

## Open questions

- None.
