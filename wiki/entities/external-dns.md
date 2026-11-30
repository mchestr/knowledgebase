---
title: external-dns
type: entity
kind: product
aliases: [External-DNS]
created: 2026-11-30
updated: 2026-11-30
tags: [dns, networking]
---

# external-dns

## Summary

external-dns writes the hostname of each HTTPRoute to two DNS systems: Cloudflare for external clients and the [[udm-pro-max]] for internal clients ([[home-cluster-networking]]). This gives the cluster [[split-horizon-dns]].

## Facts

- It runs as two Kustomizations in the `networking` namespace: `external-dns-cloudflare` and `external-dns-unifi`. The UniFi one uses the `external-dns-unifi-webhook` image ([[home-cluster-app-inventory]]).
- Terraform does not make the DNS records. external-dns does ([[home-cluster-agents-md]]). See [[cloudflare-terraform]].

## Timeline

- 2026-11-29: inventory at `f836cbc` lists both Kustomizations ([[home-cluster-app-inventory]]).

## Related

- [[split-horizon-dns]]
- [[udm-pro-max]]
- [[cloudflare-terraform]]
- [[home-cluster]]
