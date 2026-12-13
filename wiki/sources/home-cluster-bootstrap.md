---
title: home-cluster docs — Cluster Bootstrap
type: source
source: raw/2026-12-13-home-cluster-bootstrap-f9e812c.md
previous_sources:
  - raw/2026-12-06-home-cluster-bootstrap-21c1bc5.md
  - raw/2026-10-18-home-cluster-bootstrap.md
author: Mike Chester
url: https://github.com/mchestr/home-cluster/blob/f9e812cdbdb90ed32983874c7520024ec9205666/docs/src/notes/bootstrap.md
commit: f9e812c
created: 2026-10-18
updated: 2026-12-13
tags: [home-cluster, bootstrap, runbook]
---

# home-cluster docs — Cluster Bootstrap

## Summary

How to build the [[home-cluster]] from bare hardware. `task bootstrap:apps` does most of the work. The cluster comes back from the last daily [[volsync]] snapshot. Postgres needs one manual step first ([[complete-cluster-loss-runbook]]).

## Key points

- Get the Talos ISO from the Talos image factory. Use the version in `kubernetes/apps/system-upgrade/tuppr/upgrades/talos.yaml` and the schematic `talos/schematic.yaml` (Secure Boot image).
- [[ms-01]] Secure Boot setup:
  1. Boot to the BIOS.
  2. Set `Security` > `Secure Boot` to `custom`.
  3. Open `Key Management`.
  4. Set `Factory Key Provision` to `disabled`.
  5. Click `Reset To Setup Mode`. Click `cancel` when it asks to save without exit.
  6. Save and reset.
  7. Mount the Talos image, reboot, and select `Enroll secure boot keys: auto`.
- Key violation errors at boot mean the factory keys were not wiped (step 4).
- Components installed before [[flux]] takes over, in order: [[cilium]] (Talos CNI disabled with `cluster.network.cni.name: none`), CoreDNS (Talos CoreDNS disabled with `cluster.coreDNS.disabled: true`), cert-manager, [[external-secrets]], kubelet-csr-approver, spegel (in-cluster OCI mirror), Flux.
- `task bootstrap:apps` applies `bootstrap/resources.yaml` (1Password and [[cloudflare-tunnel]]) and installs everything with helmfile.

## Data and quotes

> "If all goes well the cluster should come up based on the last available Volsync snapshot, which runs daily."

Version `21c1bc5` added a three-step flow (prepare hardware, install core services, reconcile with Flux) and says to recover PostgreSQL first during a rebuild. The page no longer says the bootstrap is "mostly automated".

Version `f9e812c` replaced the flow figure with an included map and turned the installed-components list into a table (Cilium, CoreDNS, cert-manager, External Secrets, kubelet-csr-approver, Spegel, Flux). The reasons for managing Cilium and CoreDNS moved to the FAQ ([[home-cluster-faq]]). A new WARNING says `task bootstrap:apps` erases every disk whose model matches `ROOK_DISK` on each node. Nine steps check the disks first: `talosctl --talosconfig talos/talosconfig config info`, set the three nodes if needed, `get disks --output json`, stop if a node is missing or a matching disk holds data you need, then run `task bootstrap:apps ROOK_DISK="<disk-model>"`.

## Connections

- [[talos-linux]], [[gitops]], [[complete-cluster-loss-runbook]].

## Open questions

- None.
