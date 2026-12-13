---
title: home-cluster docs — Hardware and Services
type: source
source: raw/2026-12-13-home-cluster-hardware-f9e812c.md
previous_sources:
  - raw/2026-12-06-home-cluster-hardware-21c1bc5.md
author: Mike Chester
url: https://github.com/mchestr/home-cluster/blob/f9e812cdbdb90ed32983874c7520024ec9205666/docs/src/notes/hardware.md
commit: f9e812c
created: 2026-12-06
updated: 2026-12-13
tags: [home-cluster, hardware]
---

# home-cluster docs — Hardware and Services

## Summary

New docs page that lists the hardware, the cluster services by layer, outside services and a repository map. It repeats the hardware table of [[home-cluster-readme]]. Since `f9e812c` the page is a short summary and the details are in [[home-cluster-network-reference]].

## Key points

- Three [[ms-01]] nodes (Core i9-13900H, 96 GB RAM, 1 TB OS disk, 2 TB data disk) form the [[talos-linux]] control plane.
- Network and storage gear matches the README: [[udm-pro-max]], aggregation and PoE switches, an access point, PiKVM and a KVM, and the [[home-nas]] with four 28 TB drives. A CyberPower UPS and a UniFi PDU supply power.
- Service layers: control plane ([[flux]], [[renovate]], [[tuppr]]), traffic and identity ([[cilium]], [[envoy-gateway]], [[authelia]], [[lldap]], cert-manager, external-dns), storage and data ([[rook-ceph]], OpenEBS, [[cloudnative-pg]], Dragonfly, [[volsync]]), secrets ([[external-secrets]]), monitoring, and AI ([[codex-remote-control]], [[memini]]). That layer table is gone at `f9e812c`.
- Outside services: Cloudflare (DNS, tunnel, R2), AWS SES, Pushover and the OpenAI API for memini.
- Repository map: `bootstrap/`, `kubernetes/flux/`, `kubernetes/components/`, `kubernetes/apps/`, `talos/`, `terraform/`, `docs/`.

## Data and quotes

The page has a rack photo, `rack.webp`, that is not in `raw/assets/`.

Version `f9e812c` dropped the hardware table, the service-layer table and the repository map from the page. It keeps the rack photo and a short summary: three MS-01 nodes run Talos Linux and Kubernetes (control plane and apps), the aggregation switch connects them to the UNAS Pro 8, and a PiKVM, an HDMI switch and a battery backup serve the rack. A four-row table links to deployment, networking, storage and observability pages. The device list moved to [[home-cluster-network-reference]] and the README. The repository map links to `AGENTS.md`. The page no longer lists AI services.

## Connections

- [[home-cluster]], [[home-cluster-readme]].

## Open questions

- None.
