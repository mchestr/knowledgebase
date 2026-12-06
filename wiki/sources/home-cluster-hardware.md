---
title: home-cluster docs — Hardware and Services
type: source
source: raw/2026-12-06-home-cluster-hardware-21c1bc5.md
author: Mike Chester
url: https://github.com/mchestr/home-cluster/blob/21c1bc5a1cf2f2bafb8fa783a8c86474bdd48fe8/docs/src/notes/hardware.md
commit: 21c1bc5
created: 2026-12-06
updated: 2026-12-06
tags: [home-cluster, hardware]
---

# home-cluster docs — Hardware and Services

## Summary

New docs page that lists the hardware, the cluster services by layer, outside services and a repository map. It repeats the hardware table of [[home-cluster-readme]].

## Key points

- Three [[ms-01]] nodes (Core i9-13900H, 96 GB RAM, 1 TB OS disk, 2 TB data disk) form the [[talos-linux]] control plane.
- Network and storage gear matches the README: [[udm-pro-max]], aggregation and PoE switches, an access point, PiKVM and a KVM, and the [[home-nas]] with four 28 TB drives. A CyberPower UPS and a UniFi PDU supply power.
- Service layers: control plane ([[flux]], [[renovate]], [[tuppr]]), traffic and identity ([[cilium]], [[envoy-gateway]], [[authelia]], [[lldap]], cert-manager, external-dns), storage and data ([[rook-ceph]], OpenEBS, [[cloudnative-pg]], Dragonfly, [[volsync]]), secrets ([[external-secrets]]), monitoring, and AI ([[codex-remote-control]], [[memini]]).
- Outside services: Cloudflare (DNS, tunnel, R2), AWS SES, Pushover and the OpenAI API for memini.
- Repository map: `bootstrap/`, `kubernetes/flux/`, `kubernetes/components/`, `kubernetes/apps/`, `talos/`, `terraform/`, `docs/`.

## Data and quotes

The page has a rack photo, `rack.webp`, that is not in `raw/assets/`.

## Connections

- [[home-cluster]], [[home-cluster-readme]].

## Open questions

- None.
