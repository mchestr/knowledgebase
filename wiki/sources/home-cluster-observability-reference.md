---
title: home-cluster docs — Observability reference
type: source
source: raw/2026-12-13-home-cluster-observability-reference-f9e812c.md
author: Mike Chester
url: https://github.com/mchestr/home-cluster/blob/f9e812cdbdb90ed32983874c7520024ec9205666/docs/src/notes/observability-reference.md
commit: f9e812c
created: 2026-12-13
updated: 2026-12-13
tags: [home-cluster, observability, reference]
---

# home-cluster docs — Observability reference

## Summary

Reference details for metrics, logs, alert routing and external checks, linked from the shortened observability page ([[home-cluster-observability]]).

## Key points

- Prometheus finds targets through `ServiceMonitor`, `PodMonitor` and `ScrapeConfig`, and evaluates `PrometheusRule` across the cluster. It keeps up to 14 days of metrics with a 40 GB limit on a 50 GiB Ceph volume ([[kube-prometheus-stack]]). Grafana and kromgo query `prometheus-operated.observability.svc.cluster.local:9090`.
- Fluent Bit adds pod, namespace and app labels. [[victorialogs]] keeps 14 days of logs on a 40 GiB Ceph volume and its search page accepts LogsQL.
- Apps keep log alert rules in `vmrule.yaml`. VMAlert selects rules with the label `vmalert-logs.io/enabled: "true"`. `VMRule` and `VMAlert` need the VictoriaMetrics operator CRDs.
- Alertmanager groups by alert name, cluster and job. The default receiver sends firing and resolved notifications to Pushover. Sonarr and Radarr queue alerts and the Tuppr Talos upgrade alert use it ([[tuppr]]). Watchdog alerts have separate heartbeat receivers.
- External checks: the Alertmanager `Watchdog` heartbeat to Healthchecks.io (five-minute cycle), `LogPipelineWatchdog` (VMAlert checks for new logs every five minutes), [[gatus]] heartbeats every minute, and UptimeRobot checks a Cloudflare A record every five minutes. The UDM updates that record when the public IP changes ([[udm-pro-max]]).

## Data and quotes

The retention limit is stated as "14 days of metrics, with a 40 GB limit on a 50 GiB Ceph volume". The earlier observability page gave only 14 days and 50Gi.

## Connections

- [[home-cluster-observability]], [[home-cluster-faq]], [[triage-runbook]].

## Open questions

- None.
