https://github.com/mchestr/home-cluster/tree/f9e812cdbdb90ed32983874c7520024ec9205666/kubernetes/apps

# home-cluster app inventory at f9e812c

Generated on 2026-12-13 from the Flux Kustomizations (`kubernetes/apps/*/*/ks.yaml`) and the YAML under each Kustomization `path`, with yq.
Gateway: `parentRefs` that name an `envoy-*` gateway. Main image: first two images in HelmRelease values.
NetworkPolicy: "gateway-only ingress" if the app path selects `gateway.envoyproxy.io/owning-gateway-name`; "kube-apiserver entity" if it admits the `kube-apiserver` Cilium entity; "other policy" for any other NetworkPolicy. Policies added through `components` (for example dragonfly) are not counted.

| Namespace | App | Chart | Main image | Gateway | Components | dependsOn | NetworkPolicy |
| --- | --- | --- | --- | --- | --- | --- | --- |
| actions-runner-system | actions-runner-controller | gha-runner-scale-set-controller |  |  |  |  |  |
| actions-runner-system | actions-runner-controller-runners | gha-runner-scale-set |  |  |  | actions-runner-controller, onepassword-store, openebs |  |
| ai | claude-code | app-template | docker.io/library/node:26-bookworm |  | volsync | onepassword-store, rook-ceph-cluster, volsync | other policy |
| ai | hermes | app-template | docker.io/library/node:26-bookworm, docker.io/nousresearch/hermes-agent:v1.0.2@sha256:08cb9e4a747055943ab6e7d9c3940c1a622cd032e7bf2f0c63cf9afcb080158a | envoy-internal | volsync | rook-ceph-cluster, onepassword-store, volsync, signal-cli-access | gateway-only ingress + kube-apiserver entity |
| ai | memini | memini |  | envoy-internal | volsync | rook-ceph-cluster, onepassword-store, volsync |  |
| ai | signal-cli | app-template | ghcr.io/asamk/signal-cli:0.14.11-native@sha256:39ce1b736bf745eb88251b95a086e0d548ad89cfec84792d02e7753becd7d065, docker.io/library/caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0 |  | volsync | rook-ceph-cluster, signal-cli-access, onepassword-store, volsync | other policy |
| ai | signal-cli-access |  |  |  |  | cert-manager, external-secrets |  |
| cert-manager | cert-manager | cert-manager |  |  |  |  |  |
| cert-manager | cert-manager-issuers |  |  |  |  | cert-manager, onepassword-store |  |
| database | cloudnative-pg | cloudnative-pg |  |  |  | onepassword-store |  |
| database | cloudnative-pg-cluster |  |  |  |  | cloudnative-pg, openebs |  |
| database | cloudnative-pg-roles |  |  |  |  | onepassword-store |  |
| database | dragonfly | app-template | ghcr.io/dragonflydb/operator:v1.9.0@sha256:f8e9af77aaa4d82714eea7cf919c1ae2250eef7502b4cfd9f8a975854d2a00e5 |  |  |  |  |
| default | atuin | app-template | ghcr.io/home-operations/postgres-init:19, ghcr.io/atuinsh/atuin:18.28.0@sha256:a48cb1a4821244db2e6c5dd05016acacc95fa0a0f2a4c0083c6e879bee28d80a | envoy-internal | cnpg | cloudnative-pg-cluster, onepassword-store |  |
| default | authelia | app-template | ghcr.io/home-operations/postgres-init:19, ghcr.io/authelia/authelia:4.39.28 | envoy-external | cnpg, dragonfly | cloudnative-pg-cluster, lldap, onepassword-store, smtp-relay | gateway-only ingress + kube-apiserver entity |
| default | esphome | app-template | ghcr.io/esphome/esphome:2026.11.3@sha256:8a5dce607bbb74329710d272a093a77f4259cd5c57a072e59241f1239454f58f | envoy-internal | volsync | onepassword-store, rook-ceph-cluster |  |
| default | frigate | app-template | ghcr.io/blakeblackshear/frigate:0.18.4 | envoy-internal | volsync | onepassword-store, rook-ceph-cluster |  |
| default | govee2mqtt | app-template | ghcr.io/wez/govee2mqtt:latest@sha256:d5427fa1524e3e6f87c59e5cbc59e782036a2b5274e4f96cfb581d844aa2b6dc | envoy-internal | volsync | mosquitto, onepassword-store, rook-ceph-cluster |  |
| default | home-assistant | app-template | docker.io/library/busybox:1.38, ghcr.io/home-operations/home-assistant:2026.12.2 | envoy-external | volsync | onepassword-store, rook-ceph-cluster | gateway-only ingress |
| default | homepage | app-template | ghcr.io/gethomepage/homepage:v2.10.0 | envoy-internal |  | onepassword-store |  |
| default | immich | app-template | ghcr.io/home-operations/postgres-init:19, ghcr.io/immich-app/immich-server:v3.4.2 | envoy-external | cnpg, dragonfly | cloudnative-pg-cluster, dragonfly, onepassword-store | gateway-only ingress + kube-apiserver entity |
| default | lldap | app-template | ghcr.io/home-operations/postgres-init:19, ghcr.io/lldap/lldap:v0.6.4-alpine-rootless@sha256:98f9d3d5f73e8390fdb4a01bb571e3aa8a0b317724e7641f4bbb5f4219e37e58 | envoy-internal | cnpg | cloudnative-pg-cluster, onepassword-store |  |
| default | matter-server | app-template | ghcr.io/home-assistant-libs/python-matter-server:8.1.0@sha256:170aa093ce91c76cde4cc390918307590f0f5558fcec93f913af3cb019e6562a | envoy-internal | volsync | home-assistant, onepassword-store, rook-ceph-cluster |  |
| default | mosquitto | app-template | public.ecr.aws/docker/library/eclipse-mosquitto:2.0.23 |  | volsync | onepassword-store, rook-ceph-cluster |  |
| default | paperless | app-template | ghcr.io/home-operations/postgres-init:19, ghcr.io/paperless-ngx/paperless-ngx:3.6.0 | envoy-internal | cnpg, dragonfly, volsync | cloudnative-pg-cluster, dragonfly, onepassword-store, rook-ceph-cluster | gateway-only ingress |
| default | radicale | app-template | tomsquest/docker-radicale:3.9.3.1 | envoy-external | volsync | onepassword-store, rook-ceph-cluster | gateway-only ingress + kube-apiserver entity |
| default | smtp-relay | app-template | ghcr.io/foxcpp/maddy:0.9.8 |  |  | onepassword-store | other policy |
| default | teslamate | app-template | ghcr.io/home-operations/postgres-init:19, teslamate/teslamate:4.5.0 | envoy-internal | cnpg | cloudnative-pg-cluster, onepassword-store |  |
| default | thelounge | app-template | ghcr.io/thelounge/thelounge:4.5.2 | envoy-internal | volsync | onepassword-store, rook-ceph-cluster |  |
| default | zigbee2mqtt | app-template | ghcr.io/koenkk/zigbee2mqtt:2.14.4 | envoy-internal | volsync | mosquitto, onepassword-store, rook-ceph-cluster |  |
| default | zwave-js-ui | app-template | ghcr.io/zwave-js/zwave-js-ui:11.28.0 | envoy-internal | volsync | mosquitto, onepassword-store, node-feature-discovery-rules, rook-ceph-cluster |  |
| external-secrets | external-secrets | external-secrets |  |  |  |  |  |
| external-secrets | onepassword | app-template | ghcr.io/1password/connect-api:1.8.4@sha256:37cf4d505f5c7bb08fa9290a2c44295646cbbaac960452667da9c499a78c3cc9, ghcr.io/1password/connect-sync:1.8.4@sha256:739688254d7a5ae757860e4165e925eb30028c71496299518c84d0361245d9bc |  |  | external-secrets |  |
| external-secrets | onepassword-store |  |  |  |  | onepassword |  |
| flux-system | flux-instance | flux-instance |  | envoy-external |  | onepassword-store, flux-operator |  |
| flux-system | flux-operator | flux-operator |  | envoy-internal |  |  |  |
| kritika-system | kritika | kritika |  | envoy-external, envoy-internal |  | kritika-database | gateway-only ingress + kube-apiserver entity |
| kritika-system | kritika-database |  |  |  |  | cloudnative-pg, onepassword-store, rook-ceph-cluster | other policy |
| kube-system | cilium | cilium |  | envoy-internal |  |  |  |
| kube-system | cilium-config |  |  |  |  | cilium |  |
| kube-system | coredns | coredns |  |  |  | cilium |  |
| kube-system | descheduler | descheduler |  |  |  |  |  |
| kube-system | intel-device-plugin-gpu | intel-device-plugins-gpu |  |  |  | intel-device-plugin-operator |  |
| kube-system | intel-device-plugin-operator | intel-device-plugins-operator |  |  |  | node-feature-discovery |  |
| kube-system | irqbalance | app-template | ghcr.io/home-operations/irqbalance:1.9.5@sha256:c83a571c3759947288b98a60ca65ce12ec65a54622250d61cf0790841dc0d956 |  |  |  |  |
| kube-system | kubelet-csr-approver | kubelet-csr-approver |  |  |  |  |  |
| kube-system | metrics-server | metrics-server |  |  |  |  |  |
| kube-system | node-feature-discovery | node-feature-discovery |  |  |  |  |  |
| kube-system | node-feature-discovery-rules |  |  |  |  | node-feature-discovery |  |
| kube-system | reloader | reloader |  |  |  |  |  |
| kube-system | spegel | spegel |  |  |  |  |  |
| media | autobrr | app-template | ghcr.io/home-operations/postgres-init:19, ghcr.io/autobrr/autobrr:v1.92.0 | envoy-internal | cnpg | cloudnative-pg-cluster, onepassword-store |  |
| media | bazarr | app-template | ghcr.io/home-operations/postgres-init:19, ghcr.io/home-operations/bazarr:1.6.2@sha256:6c40dfa683f767d28d1dc502837ed0a5a57682a84231f03e704e2b3f61b25a46 | envoy-internal | cnpg, volsync | cloudnative-pg-cluster, onepassword-store, rook-ceph-cluster |  |
| media | cross-seed | app-template | ghcr.io/cross-seed/cross-seed:6.13.10@sha256:9485158e070d710118140c5b043b2e9f1217b6e97d5b6455febcef912d54a967 |  | volsync | onepassword-store, rook-ceph-cluster |  |
| media | jellyseerr | app-template | ghcr.io/home-operations/postgres-init:19, ghcr.io/seerr-team/seerr:v3.5.2@sha256:aadee014b40e28cf9aa4928bc9d1183a6eb08f8c44d543cddc9efdcb16549be2 | envoy-external | cnpg, volsync | cloudnative-pg-cluster, onepassword-store, rook-ceph-cluster | gateway-only ingress + kube-apiserver entity |
| media | jellyseerr-exporter | app-template | ghcr.io/opspotes/jellyseerr-exporter:1.4.0@sha256:2667a7bed7aabfc2b08dac71cd14e352644c9e1ca7b4f9dd6f6687997c5fc825 |  |  | jellyseerr | other policy |
| media | kometa | app-template | docker.io/kometateam/kometa:v2.5.5@sha256:864cec57d099c71a26a5a5ce2784d34d9b53874c91269c3a12df3949eab96562 |  | volsync | onepassword-store, rook-ceph-cluster, plex, radarr, sonarr, tautulli |  |
| media | plex | app-template | ghcr.io/home-operations/plex:1.43.6.11212@sha256:afd4533e19711e14c95f2f39d2fefe73076e4959a130f8bde8bbb048e2ad2821 | envoy-external | volsync | intel-device-plugin-gpu, onepassword-store, rook-ceph-cluster |  |
| media | prowlarr | app-template | ghcr.io/home-operations/postgres-init:19, ghcr.io/home-operations/prowlarr:3.2.0.5840@sha256:736df3c558c88ead5bcb132e7325855c58434ff3254a9dbc514a3501788a7a3c | envoy-internal | cnpg | cloudnative-pg-cluster, onepassword-store |  |
| media | qbittorrent | app-template | ghcr.io/home-operations/qbittorrent:5.3.1@sha256:fcdbc4ac4a66d8c205ac67e4fe1b578158aaee0a50369c3d04918977f4f359c4 | envoy-internal | volsync | onepassword-store, rook-ceph-cluster |  |
| media | radarr | app-template | ghcr.io/home-operations/postgres-init:19, ghcr.io/home-operations/radarr:7.1.0.10948@sha256:d259bde2be6b1997c1832cf981d50017f919b305ed3dc9ce445c4661956553f3 | envoy-internal | cnpg | cloudnative-pg-cluster, onepassword-store, rook-ceph-cluster |  |
| media | recyclarr | app-template | ghcr.io/recyclarr/recyclarr:9.1.0@sha256:65ddc1e37d3c85c19ac2fc0aacffe02595c805264014754060c418c1bf431691 |  | volsync | onepassword-store, rook-ceph-cluster, radarr, sonarr |  |
| media | sabnzbd | app-template | ghcr.io/home-operations/sabnzbd:5.1.3@sha256:07790a7829201d9ea302e8b862078beac4b1a07003fe8359e3f069b6bcd84a95 | envoy-internal | volsync | onepassword-store, rook-ceph-cluster |  |
| media | silo | app-template | ghcr.io/home-operations/postgres-init:19, ghcr.io/silo-server/silo-server:build-3431@sha256:c8619b853ef2918984a59851ea2277aa94b2b88710ec554dd244f918bbc423e7 | envoy-internal | cnpg, dragonfly | cloudnative-pg-cluster, dragonfly, intel-device-plugin-gpu, onepassword-store, rook-ceph-cluster | other policy |
| media | sonarr | app-template | ghcr.io/home-operations/postgres-init:19, ghcr.io/home-operations/sonarr:5.0.0.3119@sha256:921745682cc184349373b740a146596adb6289e3a17377cdacccebaa49f8eab0 | envoy-internal | cnpg | cloudnative-pg-cluster, onepassword-store, rook-ceph-cluster |  |
| media | subs | app-template | ghcr.io/home-operations/postgres-init:19, ghcr.io/mchestr/plex-manager:0.14.0@sha256:4edd1c9218cf44f8f8f21143e5c4e09a643ccb7b03880a5c4ed9b9926f26738a | envoy-external | cnpg, dragonfly | cloudnative-pg-cluster, dragonfly, onepassword-store, rook-ceph-cluster | gateway-only ingress + kube-apiserver entity |
| media | tautulli | app-template | ghcr.io/home-operations/tautulli:2.19.2@sha256:6056e5719cf8b1d07b85cacecbe4334c7849b79636721e35b2e42745672886e2 | envoy-internal | volsync | onepassword-store, rook-ceph-cluster |  |
| media | tqm | app-template | ghcr.io/home-operations/tqm:1.20.0@sha256:c5bdff16ca1107712fd61dc6c39a276488908c702e68e427db889419af042761 |  |  |  |  |
| media | unpackerr | app-template | ghcr.io/unpackerr/unpackerr:v1.1.0 |  |  | onepassword-store |  |
| media | whisper | app-template | onerahmet/openai-whisper-asr-webservice:v2.0.1@sha256:fd36d1c44e4509720b0c4c578e62b62d72b76be194a79a680958b2a548d4070b |  |  | bazarr, rook-ceph-cluster |  |
| networking | cloudflared | app-template | docker.io/cloudflare/cloudflared:2026.12.0@sha256:cfe98613e211b393c5dd7dfd7adc4d302a16d87d7601b5f193edf343cc1e0254 |  |  | onepassword-store |  |
| networking | envoy | gateway-helm |  | envoy-external, envoy-internal |  | onepassword-store |  |
| networking | external-dns-cloudflare | external-dns |  |  |  | onepassword-store |  |
| networking | external-dns-unifi | external-dns | ghcr.io/kashalls/external-dns-unifi-webhook:v0.9.0@sha256:22f4106f44a0b9ac3c97cf29bbfef93026c1164492152dc797a1d6dc86ddfbb5 |  |  | onepassword-store |  |
| networking | multus | app-template | ghcr.io/home-operations/cni-plugins:1.10.0@sha256:42eac3f9ff0daa695cdb288afb4e52d73ef62346dcd3bef126b71cd84d6cee19, ghcr.io/k8snetworkplumbingwg/multus-cni:v4.3.2@sha256:82310e48db2eddf8c2329c1199d5693dc54532c773081a319bf19290a4ce6f73 |  |  |  |  |
| networking | multus-config |  |  |  |  | multus |  |
| observability | fluent-bit | fluent-bit-collector |  |  |  |  |  |
| observability | gatus | app-template | ghcr.io/home-operations/gatus-sidecar:0.6.2@sha256:24e47c31aa4bbb9014dd0b1549575b892f35ff1068e1ac296d6ddea03a76b69f, ghcr.io/twin/gatus:v5.38.0@sha256:085ed63da963728965d00a3c78aa6167e3bf135218485b893201758e079e8415 | envoy-external |  | onepassword-store | gateway-only ingress + kube-apiserver entity |
| observability | grafana | grafana-operator |  |  |  | onepassword-store |  |
| observability | grafana-instance |  |  | envoy-internal | cnpg | cloudnative-pg-cluster, grafana, onepassword-store, rook-ceph-cluster |  |
| observability | kromgo | app-template | ghcr.io/kashalls/kromgo:v0.10.0@sha256:965ecc92d68dc1a4a969397855367bbc70da03227a941ea607b73bb7e0b78fd6 | envoy-external |  |  | gateway-only ingress + kube-apiserver entity |
| observability | kube-prometheus-stack | kube-prometheus-stack |  | envoy-internal |  | onepassword-store, rook-ceph-cluster | kube-apiserver entity |
| observability | silence-operator | silence-operator |  |  |  | silence-operator-crds |  |
| observability | silence-operator-crds | silence-operator-crds |  |  |  |  |  |
| observability | unpoller | app-template | ghcr.io/unpoller/unpoller:v5.12.0@sha256:ff716175e63256e8af7782919e6f7ca0dbf2872080f91825c09149ec12e5bce2 |  |  | onepassword-store |  |
| observability | victoria-logs | victoria-logs-single |  | envoy-internal |  | rook-ceph-cluster, victoria-metrics-operator |  |
| observability | victoria-metrics-operator | victoria-metrics-operator |  |  |  |  |  |
| openebs-system | openebs | openebs |  |  |  |  |  |
| renovate | renovate-operator | renovate-operator |  | envoy-internal |  |  |  |
| renovate | renovate-operator-jobs |  |  |  |  | renovate-operator, onepassword-store |  |
| rook-ceph | rook-ceph | rook-ceph |  |  |  | onepassword-store |  |
| rook-ceph | rook-ceph-cluster | rook-ceph-cluster |  | envoy-internal |  | rook-ceph, rook-ceph-csi-drivers |  |
| rook-ceph | rook-ceph-csi-drivers | ceph-csi-drivers |  |  |  | rook-ceph |  |
| system-upgrade | etcd-defrag | app-template | ghcr.io/siderolabs/talosctl:v1.14.8@sha256:b57594815969e7dcd4e3bf59b4da39a23902217fdcc6f0cc1924dac17482883f |  |  |  |  |
| system-upgrade | tuppr | tuppr |  |  |  |  |  |
| system-upgrade | tuppr-upgrades |  |  |  |  | tuppr |  |
| volsync-system | snapshot-controller | snapshot-controller |  |  |  |  |  |
| volsync-system | volsync | volsync |  |  |  | snapshot-controller |  |
| waitlist | waitlist | app-template | ghcr.io/mchestr/waitlist-control:1.0.0@sha256:42c262ee983d32e1db0b49ff2639975b97dd3d4d1d1c78e7d5c4232353c1a159 | envoy-external | cnpg | onepassword-store, cloudnative-pg-cluster | gateway-only ingress + kube-apiserver entity |

Total Kustomizations: 99
