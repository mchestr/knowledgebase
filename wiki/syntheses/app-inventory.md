---
title: App inventory
type: synthesis
question: Which apps run in the home-cluster, and how is each one exposed and backed up?
created: 2026-10-18
updated: 2026-12-13
tags: [home-cluster, inventory]
---

# App inventory

## Answer

The [[home-cluster]] runs 99 Flux Kustomizations in 18 namespaces at commit `f9e812c` ([[home-cluster-app-inventory]]). The table is generated from the manifests. Check the source page for the method limits. Since `e36a8c8` the inventory dropped `jellyfin`, `jellyplex-watched` and `windmill`, and added `silo`. Between `924c31d` and `f836cbc` no app was added or removed; `authelia`, `gatus` and `kromgo` gained NetworkPolicies. Between `4c41c3b` and `f836cbc` only image versions changed. At `21c1bc5` the `ai` namespace changed: `claude-code`, `litellm`, `litellm-operator` and `text-embeddings` left; `codex`, `hermes`, `signal-cli` and `signal-cli-access` arrived; and a new `kritika-system` namespace has `kritika` and `kritika-database`. At `f9e812c` `codex` became `claude-code` again, `jellyseerr-exporter` is new, `hermes` gained a gateway and `kube-apiserver` policy, and the rest are image bumps.

- Gateway: **external** is `envoy-external` (internet through the [[cloudflare-tunnel]]). internal is `envoy-internal` (LAN, behind [[authelia]]). See [[internal-vs-external-gateway]].
- Components: `volsync` ([[volsync]] backup), `cnpg` ([[cloudnative-pg]] database), `dragonfly` (Redis-compatible store).
- Policy: `gateway` means only the external or internal gateway may connect. `apiserver` means the CiliumNetworkPolicy for the `kube-apiserver` entity. `other` means another NetworkPolicy. Empty means none in the app path.

| Namespace | App | Chart / image | Gateway | Components | Policy |
| --- | --- | --- | --- | --- | --- |
| actions-runner-system | actions-runner-controller | gha-runner-scale-set-controller |  |  |  |
| actions-runner-system | actions-runner-controller-runners | gha-runner-scale-set |  |  |  |
| ai | [[claude-code-remote-control\|claude-code]] | node:26-bookworm |  | volsync | other |
| ai | [[hermes\|hermes]] | hermes-agent:v1.0.2 | internal | volsync | gateway + apiserver |
| ai | [[memini\|memini]] | memini | internal | volsync |  |
| ai | signal-cli | signal-cli:0.14.11-native | | volsync | other |
| ai | signal-cli-access |  |  |  |  |
| cert-manager | cert-manager | cert-manager |  |  |  |
| cert-manager | cert-manager-issuers |  |  |  |  |
| database | [[cloudnative-pg\|cloudnative-pg]] | cloudnative-pg |  |  |  |
| database | cloudnative-pg-cluster |  |  |  |  |
| database | cloudnative-pg-roles |  |  |  |  |
| database | dragonfly | operator:v1.9.0 |  |  |  |
| default | atuin | atuin:18.28.0 | internal | cnpg |  |
| default | [[authelia\|authelia]] | authelia:4.39.28 | **external** | cnpg, dragonfly | gateway + apiserver |
| default | esphome | esphome:2026.11.3 | internal | volsync |  |
| default | frigate | frigate:0.18.4 | internal | volsync |  |
| default | govee2mqtt | govee2mqtt:latest | internal | volsync |  |
| default | home-assistant | home-assistant:2026.12.2 | **external** | volsync | gateway |
| default | homepage | homepage:v2.10.0 | internal |  |  |
| default | immich | immich-server:v3.4.2 | **external** | cnpg, dragonfly | gateway + apiserver |
| default | [[lldap\|lldap]] | lldap:v0.6.4-alpine-rootless | internal | cnpg |  |
| default | matter-server | python-matter-server:8.1.0 | internal | volsync |  |
| default | mosquitto | eclipse-mosquitto:2.0.23 |  | volsync |  |
| default | paperless | paperless-ngx:3.6.0 | internal | cnpg, dragonfly, volsync | gateway |
| default | radicale | docker-radicale:3.9.3.1 | **external** | volsync | gateway + apiserver |
| default | smtp-relay | maddy:0.9.8 |  |  | other |
| default | teslamate | teslamate:4.5.0 | internal | cnpg |  |
| default | thelounge | thelounge:4.5.2 | internal | volsync |  |
| default | zigbee2mqtt | zigbee2mqtt:2.14.4 | internal | volsync |  |
| default | zwave-js-ui | zwave-js-ui:11.28.0 | internal | volsync |  |
| external-secrets | external-secrets | external-secrets |  |  |  |
| external-secrets | onepassword | connect-api:1.8.4 |  |  |  |
| external-secrets | onepassword-store |  |  |  |  |
| flux-system | flux-instance | flux-instance | **external** |  |  |
| flux-system | flux-operator | flux-operator | internal |  |  |
| kube-system | [[cilium\|cilium]] | cilium | internal |  |  |
| kube-system | cilium-config |  |  |  |  |
| kube-system | coredns | coredns |  |  |  |
| kube-system | descheduler | descheduler |  |  |  |
| kube-system | intel-device-plugin-gpu | intel-device-plugins-gpu |  |  |  |
| kube-system | intel-device-plugin-operator | intel-device-plugins-operator |  |  |  |
| kube-system | irqbalance | irqbalance:1.9.5 |  |  |  |
| kube-system | kubelet-csr-approver | kubelet-csr-approver |  |  |  |
| kube-system | metrics-server | metrics-server |  |  |  |
| kube-system | node-feature-discovery | node-feature-discovery |  |  |  |
| kube-system | node-feature-discovery-rules |  |  |  |  |
| kube-system | reloader | reloader |  |  |  |
| kube-system | spegel | spegel |  |  |  |
| kritika-system | [[kritika\|kritika]] | kritika | **external**, internal |  | gateway + apiserver |
| kritika-system | kritika-database |  |  |  | other |
| media | autobrr | autobrr:v1.92.0 | internal | cnpg |  |
| media | bazarr | bazarr:1.6.2 | internal | cnpg, volsync |  |
| media | cross-seed | cross-seed:6.13.10 |  | volsync |  |
| media | jellyseerr | seerr:v3.5.2 | **external** | cnpg, volsync | gateway + apiserver |
| media | jellyseerr-exporter | jellyseerr-exporter:1.4.0 |  |  | other |
| media | kometa | kometa:v2.5.5 |  | volsync |  |
| media | plex | plex:1.43.6.11212 | **external** | volsync |  |
| media | prowlarr | prowlarr:3.2.0.5840 | internal | cnpg |  |
| media | qbittorrent | qbittorrent:5.3.1 | internal | volsync |  |
| media | radarr | radarr:7.1.0.10948 | internal | cnpg |  |
| media | recyclarr | recyclarr:9.1.0 |  | volsync |  |
| media | sabnzbd | sabnzbd:5.1.3 | internal | volsync |  |
| media | silo | silo-server:build-3431 | internal | cnpg, dragonfly | other |
| media | sonarr | sonarr:5.0.0.3119 | internal | cnpg |  |
| media | subs | plex-manager:0.14.0 | **external** | cnpg, dragonfly | gateway + apiserver |
| media | tautulli | tautulli:2.19.2 | internal | volsync |  |
| media | tqm | tqm:1.20.0 |  |  |  |
| media | unpackerr | unpackerr:v1.1.0 |  |  |  |
| media | whisper | openai-whisper-asr-webservice:v2.0.1 |  |  |  |
| networking | cloudflared | cloudflared:2026.12.0 |  |  |  |
| networking | [[envoy-gateway\|envoy]] | gateway-helm | **external**, internal |  |  |
| networking | external-dns-cloudflare | external-dns |  |  |  |
| networking | external-dns-unifi | external-dns; external-dns-unifi-webhook:v0.9.0 |  |  |  |
| networking | multus | cni-plugins:1.10.0 |  |  |  |
| networking | multus-config |  |  |  |  |
| observability | fluent-bit | fluent-bit-collector |  |  |  |
| observability | [[gatus\|gatus]] | gatus-sidecar:0.6.2 | **external** |  | gateway + apiserver |
| observability | grafana | grafana-operator |  |  |  |
| observability | grafana-instance |  | internal | cnpg |  |
| observability | kromgo | kromgo:v0.10.0 | **external** |  | gateway + apiserver |
| observability | [[kube-prometheus-stack\|kube-prometheus-stack]] | kube-prometheus-stack | internal |  | apiserver |
| observability | silence-operator | silence-operator |  |  |  |
| observability | silence-operator-crds | silence-operator-crds |  |  |  |
| observability | unpoller | unpoller:v5.12.0 |  |  |  |
| observability | victoria-logs | victoria-logs-single | internal |  |  |
| observability | victoria-metrics-operator | victoria-metrics-operator |  |  |  |
| openebs-system | openebs | openebs |  |  |  |
| renovate | renovate-operator | renovate-operator | internal |  |  |
| renovate | renovate-operator-jobs |  |  |  |  |
| rook-ceph | rook-ceph | rook-ceph |  |  |  |
| rook-ceph | rook-ceph-cluster | rook-ceph-cluster | internal |  |  |
| rook-ceph | rook-ceph-csi-drivers | ceph-csi-drivers |  |  |  |
| system-upgrade | etcd-defrag | talosctl:v1.14.8 |  |  |  |
| system-upgrade | [[tuppr\|tuppr]] | tuppr |  |  |  |
| system-upgrade | tuppr-upgrades |  |  |  |  |
| volsync-system | snapshot-controller | snapshot-controller |  |  |  |
| volsync-system | [[volsync\|volsync]] | volsync |  |  |  |
| waitlist | [[waitlist\|waitlist]] | waitlist-control:1.0.0 | **external** | cnpg | gateway + apiserver |

## Analysis

- 13 Kustomizations route to `envoy-external` (12 at `f836cbc`; `kritika` is new; 13 at `e36a8c8`, before `windmill` left). Their policy coverage is in [[security-posture]].
- Images pinned with `@sha256` digests in the raw file are shown here without the digest.
- `busybox` and `postgres-init` init images are left out of the "Chart / image" column. At `21c1bc5` every `cnpg` app uses `postgres-init:19` (it was `:18` at `4c41c3b`).
- `kritika` runs on both gateways and has both external-app policies. `claude-code`, `signal-cli`, `jellyseerr-exporter` and `kritika-database` have "other policy". `hermes` moved from "other policy" to "gateway + apiserver" at `f9e812c`.
- `silo` is new. It runs on the internal gateway with the `cnpg` and `dragonfly` components and uses the Intel GPU plugin. At `21c1bc5` it has "other policy".
- The `onepassword` Connect images moved from `docker.io/1password` to `ghcr.io/1password`.

## Sources

- [[home-cluster-app-inventory]]
