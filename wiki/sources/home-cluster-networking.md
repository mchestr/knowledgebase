---
title: home-cluster docs — Home Network Setup
type: source
source: raw/2026-12-13-home-cluster-networking-f9e812c.md
previous_sources:
  - raw/2026-12-06-home-cluster-networking-21c1bc5.md
  - raw/2026-11-08-home-cluster-networking-924c31d.md
  - raw/2026-10-18-home-cluster-networking-fa79b82.md
  - raw/2026-10-18-home-cluster-networking-e36a8c8.md
  - raw/2026-10-18-home-cluster-networking.md
author: Mike Chester
url: https://github.com/mchestr/home-cluster/blob/f9e812cdbdb90ed32983874c7520024ec9205666/docs/src/notes/networking.md
commit: f9e812c
created: 2026-10-18
updated: 2026-12-13
tags: [home-cluster, networking]
---

# home-cluster docs — Home Network Setup

## Summary

The home network, the subnets, the ingress design and the Thunderbolt ring. At `21c1bc5` it had two Mermaid diagrams. At `f9e812c` it is a short "Network architecture" page and the reference tables are in [[home-cluster-network-reference]].

## Key points

- Subnets: `192.168.1.0/24` LAN, `192.168.33.0/24` WireGuard, `10.0.10.0/24` IoT (VLAN 10), `10.0.20.0/24` Cilium LoadBalancer pool, `10.0.40.0/24` servers.
- Nodes: m0 `10.0.40.10`, m1 `10.0.40.11`, m2 `10.0.40.12`. Ring addresses `169.254.255.10`–`.12`. Each node has a 10Gb LACP link to the USW-Pro-Aggregation.
- [[cilium]] allocates LoadBalancer IPs from `10.0.20.0/24` and advertises them to the [[udm-pro-max]] over BGP (ASN 64514 to 64513). See [[bgp-load-balancing]].
- Two gateways: `envoy-internal` `10.0.20.100` and `envoy-external` `10.0.20.200`. See [[internal-vs-external-gateway]].
- External traffic goes through Cloudflare DNS, the Cloudflare edge and the [[cloudflare-tunnel]] to the external gateway.
- Internal traffic resolves at the UDM to the gateway IP. On the internal gateway, [[authelia]] approves each request.
- External-DNS writes HTTPRoute hostnames to Cloudflare and to the UDM ([[split-horizon-dns]]).
- Home Assistant, Frigate, ESPHome, matter-server and govee2mqtt have a second interface on the IoT VLAN through Multus. That leg has no gateway and no NetworkPolicy. A UDM firewall rule controls it.
- [[thunderbolt-ring-network]] connects each node to the other two for [[rook-ceph]] traffic.

## Data and quotes

Service IPs in the LoadBalancer pool: Mosquitto MQTT `10.0.20.50`, Frigate streams `10.0.20.60`, qBittorrent `10.0.20.80`, Plex `10.0.20.110`, PostgreSQL `10.0.20.17`.

IoT VLAN: Home Assistant `10.0.10.250`, Frigate NVR `10.0.10.239`, ESPHome `10.0.10.245`, Zigbee2MQTT, Z-Wave JS UI.

Storage: "UNAS Pro 8, 4x 28TB (112TB raw)" at `10.0.40.13`, 10Gb to the aggregation switch ([[home-nas]]). Version `e36a8c8` added the IP. Version `2ce9069` showed `10.0.40.x`.

Management: PiKVM V4 Mini, CyberPower UPS, UniFi PDU Pro.

![[thunderbolt.png]]

Version `924c31d` removed the Jellyfin service (`10.0.20.70`) from the ingress diagram. Version `fa79b82` and earlier listed it. The same commit removed `jellyfin` from the app inventory ([[home-cluster-app-inventory]]).

Version `fa79b82` names `default/radicale` and `waitlist` as the reference NetworkPolicy implementations. Versions `2ce9069` to `e36a8c8` named `home-assistant` and `waitlist`.

Version `21c1bc5` added a summary flow, collapsible full topology, a private-versus-public ingress diagram and a Thunderbolt address cycle (m0 `.10`, m1 `.11`, m2 `.12` in `169.254.255.0/24`). The topology diagram no longer uses an emoji or per-class colours. Facts are unchanged.

Version `f9e812c` cut the page to a summary of about 30 lines. The subnets, BGP details, device addresses, gateway rules, IoT interfaces and Thunderbolt checks moved to [[home-cluster-network-reference]]. The page now has an included network map, a "Two ways to reach Plex" section (at home, UniFi DNS sends a Plex client to external Envoy on the LAN. Away from home, the same hostname goes through Cloudflare and the tunnel to the same gateway. Plex handles its own login), a note that Frigate uses internal Envoy behind Authelia, and "How the nodes connect" (Cilium announces service addresses over BGP, Ceph uses three Thunderbolt cables). The title is now "Network architecture".

## Connections

- [[home-cluster]], [[envoy-gateway]], [[ms-01]], [[internal-vs-external-gateway]].

## Open questions

- The source says the external-gateway NetworkPolicy work is not complete. See [[security-posture]] for the current coverage.
