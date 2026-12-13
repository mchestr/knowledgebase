---
title: Thunderbolt ring network
type: concept
aliases: [TB4 ring]
created: 2026-10-18
updated: 2026-12-13
tags: [home-cluster, networking, storage]
---

# Thunderbolt ring network

## Definition

A full mesh of three nodes with Thunderbolt 4 cables. Each [[ms-01]] uses its two Thunderbolt ports to connect to the other two nodes. [[rook-ceph]] uses it ([[home-cluster-networking]]).

## Details

- Subnet: `169.254.255.0/24`. m0 `.10`, m1 `.11`, m2 `.12` ([[home-cluster-networking]]).

![[thunderbolt.png]]
- Cables: m0 port `0-1.0` to m1 `0-1.0`, m1 `1-1.0` to m2 `0-1.0`, m2 `1-1.0` to m0 `1-1.0`. Each node uses one `/32` address on both ports, and Ceph can replicate in either direction on each cable ([[home-cluster-network-reference]]).
- At `f9e812c` the route and ping checks moved to the network reference page. Each node pings both peers with `ping -c 3` ([[home-cluster-network-reference]]).


## Check the ring

1. Open a shell on each node: `task kubernetes:node-shell NODE=m0` (and m1, m2).
2. Check the routes: `ip r | grep '169.254.255'`.
3. From each node, ping the other two, for example from m0: `ping 169.254.255.11` and `ping 169.254.255.12`.

Source: [[home-cluster-networking]].

## Evidence

- [[home-cluster-networking]].

## Related

- [[rook-ceph]].
