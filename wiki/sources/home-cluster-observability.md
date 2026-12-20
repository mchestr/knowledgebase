---
title: home-cluster docs — Observability
type: source
source: raw/2026-12-20-home-cluster-observability-f1ff372.md
previous_sources:
  - raw/2026-12-13-home-cluster-observability-f9e812c.md
  - raw/2026-12-06-home-cluster-observability-21c1bc5.md
  - raw/2026-10-18-home-cluster-observability.md
author: Mike Chester
url: https://github.com/mchestr/home-cluster/blob/f1ff372c06814ac72aae7eed4176267232fa88d2/docs/src/notes/observability.md
commit: f1ff372
created: 2026-10-18
updated: 2026-12-20
tags: [home-cluster, observability]
---

# home-cluster docs — Observability

## Summary

Metrics, logs and alerts inside the [[home-cluster]], and the external services that watch it from outside.

## Key points

The points below are from `21c1bc5`. Since `f9e812c` the details are in [[home-cluster-observability-reference]] and [[home-cluster-faq]].

- Metrics: Prometheus from [[kube-prometheus-stack]]. Retention is 14 days on a 50Gi Ceph volume. Grafana (Grafana operator) and kromgo read from `prometheus-operated.observability.svc.cluster.local:9090`.
- Logs: Fluent Bit collects (about 10 mCPU and 15MB RAM). [[victorialogs]] stores. The author used vector and promtail before.
- Reasons to move from Loki to VictoriaLogs: Loki has no UI, ad-hoc queries in Grafana are slow, Loki is hard to set up, and VictoriaLogs has a built-in query UI.
- Alerts: Prometheus rules go to Alertmanager. Log alerts are `VMRule` objects, which a `VMAlert` evaluates against VictoriaLogs and sends to the same Alertmanager. These need the VictoriaMetrics operator CRDs.
- Push notifications go to Pushover ($5, one time).
- External checks:
  - UDM dynamic DNS updates a Cloudflare A record with the home IP.
  - Healthchecks.io: the Alertmanager `Watchdog` pings every 5 minutes. A second check watches the Gatus status page (status.chestr.dev).
  - UptimeRobot pings the dynamic DNS record every 5 minutes.

## Data and quotes

> "Loki is just a storage layer with no UI - you need Grafana to visualize logs"

Version `21c1bc5` added an intro and a diagram: Prometheus and VMAlert both send alerts to Alertmanager, then Pushover. Procedures are unchanged.

Version `f9e812c` replaced the diagram and the metrics, logging and alerting details with an included map and short text. The details moved to [[home-cluster-observability-reference]] and the reasons to [[home-cluster-faq]]. The page now has "Alert notifications" (Pushover tells the owner when an alert fires or clears) and "Off-cluster monitoring" (Healthchecks.io watches for missed heartbeats from metrics, logs and service checks. UptimeRobot checks the home connection. Gatus publishes service status).

Version `f1ff372` removed the `hermes-alert-triage` anchor. Nothing else changed.

## Connections

- [[kube-prometheus-stack]], [[victorialogs]], [[udm-pro-max]], [[triage-runbook]].

## Open questions

- None.
