---
title: kube-prometheus-stack
type: entity
kind: software
aliases: [Prometheus, Alertmanager, Grafana]
created: 2026-10-18
updated: 2026-12-20
tags: [home-cluster, observability, monitoring]
---

# kube-prometheus-stack

## Summary

The metrics and alerting stack of the [[home-cluster]]: Prometheus, Alertmanager and the standard monitoring CRDs ([[home-cluster-observability]]).

## Facts

- CRDs: ServiceMonitor, PodMonitor, PrometheusRule, ScrapeConfig ([[home-cluster-observability]]).
- Retention: 14 days on a 50Gi [[rook-ceph]] volume ([[home-cluster-observability]]).
- Grafana (Grafana operator) and kromgo read from `prometheus-operated.observability.svc.cluster.local:9090`. kromgo serves the README status badges ([[home-cluster-observability]], [[home-cluster-readme]]).
- Alertmanager sends alerts to Pushover ([[home-cluster-observability]]). At `21c1bc5` it also pushed firing groups to the [[hermes]] receiver for triage ([[home-cluster-ai-operations]]); [[hermes]] is gone at `f1ff372`.
- The Alertmanager `Watchdog` alert pings Healthchecks.io every 5 minutes. If the pings stop, the alerting path is broken ([[home-cluster-observability]]).
- Named alerts in the sources: `AutheliaDown` ([[authelia]]), `KubeJobFailed` ([[volsync]] checks).
- Retention detail: 14 days with a 40 GB size limit on the 50 GiB volume ([[home-cluster-observability-reference]]).
- Alertmanager groups by alert name, cluster and job. The default receiver sends firing and resolved notifications to Pushover. Sonarr and Radarr queue alerts and the Tuppr Talos upgrade alert use it. Watchdog alerts have separate heartbeat receivers ([[home-cluster-observability-reference]]).
- `LogPipelineWatchdog`: VMAlert checks every five minutes that new logs reach [[victorialogs]]. Alertmanager sends a heartbeat to Healthchecks.io while logs arrive ([[home-cluster-observability-reference]]).
- UptimeRobot checks the home connection every five minutes through a Cloudflare A record that the UDM updates ([[home-cluster-observability-reference]]).

## Related

- [[victorialogs]], [[gatus]], [[triage-runbook]].
