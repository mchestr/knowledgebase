https://github.com/mchestr/home-cluster/blob/f1ff372c06814ac72aae7eed4176267232fa88d2/docs/src/notes/observability.md

# Observability

{{#include ../../theme/observability-map.html}}

<span id="in-cluster-monitoring"></span>
<span id="metrics"></span>
<span id="logging"></span>

A container restart appears in Prometheus metrics. The container logs in VictoriaLogs show what the app reported at the time. [Grafana dashboards](https://grafana.chestr.dev) · [Log search](https://victoria-logs.chestr.dev/select/vmui/)

<span id="alerting"></span>

## Alert notifications

Pushover tells me when an alert fires or clears. [Active alerts](https://alertmanager.chestr.dev)

## Off-cluster monitoring

<span id="healthchecksio"></span>

Healthchecks.io watches for missed heartbeats from the metrics, logs and service checks. It can report an outage even when the cluster cannot send an alert.

<span id="uptimerobot"></span>
<span id="udm-pro-dynamic-dns"></span>

UptimeRobot checks the home connection from the internet. Gatus publishes the status of individual services. [Public status page](https://status.chestr.dev) · [Monitoring settings and check intervals](observability-reference.md) · [Why monitor from outside?](faq.md#why-monitor-the-cluster-from-outside)
