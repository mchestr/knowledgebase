---
title: home-cluster docs — Network reference
type: source
source: raw/2026-12-13-home-cluster-network-reference-f9e812c.md
author: Mike Chester
url: https://github.com/mchestr/home-cluster/blob/f9e812cdbdb90ed32983874c7520024ec9205666/docs/src/notes/network-reference.md
commit: f9e812c
created: 2026-12-13
updated: 2026-12-13
tags: [home-cluster, networking, reference]
---

# home-cluster docs — Network reference

## Summary

Reference tables that the shortened networking page links to: subnets and BGP, gateway access rules, IoT interfaces, device addresses and Thunderbolt cables ([[home-cluster-networking]]). It holds the facts that the old networking page had, with small additions.

## Key points

- Subnets: `192.168.1.0/24` home LAN, `192.168.33.0/24` WireGuard, `10.0.10.0/24` IoT (VLAN 10), `10.0.20.0/24` Cilium pool, `10.0.40.0/24` servers, `169.254.255.0/24` Ceph replication.
- [[cilium]] runs BGP as AS 64514 and advertises single service addresses to the [[udm-pro-max]] at `10.0.40.1` (AS 64513). See [[bgp-load-balancing]].
- External-DNS publishes HTTPRoute hostnames from both gateways to UniFi DNS. It publishes to Cloudflare only for `envoy-external`, plus the tunnel CNAMEs from a `DNSEndpoint`. The `httpsredirect` HTTPRoute opts out. See [[split-horizon-dns]].
- Internal Envoy uses the `internal-secure` policy and denies a request if [[authelia]] rejects it or cannot respond. The `media` group gets one factor for Sonarr, Radarr, SABnzbd and qBittorrent. The `admin` group needs two factors when no app rule applies. Authelia denies other unmatched `*.chestr.dev` requests ([[internal-vs-external-gateway]]).
- Multus gives Home Assistant, Frigate, ESPHome, matter-server and govee2mqtt a second interface on the IoT VLAN, outside Envoy and network policies. The UDM firewall rules control access.
- The USW-Pro-Aggregation connects the UDM, the three nodes (10 GbE LACP), the UNAS and the PoE switch. The access point is a U7 Pro XG. A PiKVM and an HDMI switch give console access. A UPS feeds the PDU that powers the nodes.
- Thunderbolt cables: m0 `0-1.0` to m1 `0-1.0`, m1 `1-1.0` to m2 `0-1.0`, m2 `1-1.0` to m0 `1-1.0`. Each node uses one `/32` address on both ports. Three steps check routes and pings ([[thunderbolt-ring-network]]).

## Data and quotes

Device addresses: UDM `192.168.1.1` and `10.0.40.1`, nodes `10.0.40.10`–`.12`, UNAS `10.0.40.13` ([[home-nas]]), Frigate NVR `10.0.10.239`, ESPHome `10.0.10.245`, Home Assistant `10.0.10.250`, PostgreSQL `10.0.20.17`, Mosquitto `10.0.20.50`, Frigate streams `10.0.20.60`, qBittorrent `10.0.20.80`, internal gateway `10.0.20.100`, Plex `10.0.20.110`, external gateway `10.0.20.200`.

## Connections

- [[home-cluster-networking]], [[envoy-gateway]], [[ms-01]], [[home-cluster-hardware]].

## Open questions

- None.
