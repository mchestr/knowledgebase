---
title: home-cluster docs — Troubleshooting
type: source
source: raw/2026-12-06-home-cluster-troubleshooting-21c1bc5.md
previous_sources:
  - raw/2026-10-18-home-cluster-troubleshooting.md
author: Mike Chester
url: https://github.com/mchestr/home-cluster/blob/21c1bc5a1cf2f2bafb8fa783a8c86474bdd48fe8/docs/src/notes/troubleshooting.md
commit: 21c1bc5
created: 2026-10-18
updated: 2026-12-06
tags: [home-cluster, troubleshooting, runbook]
---

# home-cluster docs — Troubleshooting

## Summary

Diagnostic commands and fixes for common pod, Flux, node, network, DNS and certificate problems. See [[triage-runbook]].

## Key points

- Quick checks: `kubectl get nodes -o wide`, `kubectl get pods -A`, recent events sorted by `.lastTimestamp`, `flux get all -A | grep -i false`.
- Pending pods: resources, node selector, unbound PVC, taints.
- ContainerCreating: image pull, volume mount, missing secret (check the ExternalSecret).
- CrashLoopBackOff: `kubectl logs --previous`.
- Clean failed pods: `task kubernetes:cleanse-pods`.
- Stuck HelmRelease: `task kubernetes:hr:restart`, or `flux suspend` and `flux resume`.
- Node NotReady: `talosctl -n <node> services`, `dmesg`, `service kubelet restart`.
- Node unreachable: `task talos:reboot-node`, then a power cycle through IPMI/KVM.
- Network: `cilium status` and `cilium bgp peers` in `ds/cilium`. List LoadBalancer services.
- DNS: check CoreDNS pods (`k8s-app=kube-dns`), then `nslookup kubernetes.default` from busybox.
- Certificates: check `certificate` and `certificaterequest` objects. Common causes: Cloudflare credentials for the DNS challenge, rate limits, wrong domain.
- Last resort: external monitoring, recent commits, upstream docs, the Kubernetes @Home Discord.

## Data and quotes

None.

Version `21c1bc5` added a "Start with the symptom" table and a "Related runbooks" footer. Diagnostics are unchanged.

## Connections

- [[triage-runbook]], [[cilium]], [[flux]], [[talos-linux]].

## Open questions

- None.
