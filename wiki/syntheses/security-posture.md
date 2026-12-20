---
title: Security posture
type: synthesis
question: How exposed is the home-cluster, and where are the gaps?
created: 2026-10-18
updated: 2026-12-20
tags: [home-cluster, security]
---

# Security posture

## Answer

The [[home-cluster]] has two layers in front of apps: the gateway choice and the NetworkPolicy of each app. Internal apps are behind [[authelia]], which fails closed. External apps rely on their own login ([[internal-vs-external-gateway]]). At commit `21c1bc5`, the main gaps are external apps without a NetworkPolicy, OIDC clients without group limits, and a powerful in-cluster agent.

### External exposure

13 Kustomizations route to `envoy-external`. One of them is the `envoy` gateway itself, and `kritika` is new at `21c1bc5`. (`windmill`, an external app with no policy, was in the inventory at `e36a8c8` and is gone at `924c31d`.) The rule says each external app needs two policies: ingress only from the external gateway's Envoy pods, and a CiliumNetworkPolicy for the `kube-apiserver` entity, because cross-node gateway traffic is SNATed to a control-plane node ([[home-cluster-agents-md]], [[home-cluster-networking]]).

| Coverage | Apps |
| --- | --- |
| Both policies | [[authelia]], [[gatus]], `immich`, `jellyseerr`, [[kritika]], `kromgo`, `radicale`, `subs`, [[waitlist]] |
| Gateway policy only | `home-assistant` |
| No policy in the app path | `plex`, `flux-instance` |

Source: [[home-cluster-app-inventory]]. At `924c31d`, `authelia`, `gatus` and `kromgo` had no policy; the inventory at `bc9a054` shows both policies for them. `AGENTS.md` says "not every app has one yet" ([[home-cluster-agents-md]]).

The reference implementations are `default/radicale` and `waitlist` ([[home-cluster-agents-md]], [[home-cluster-networking]]). `home-assistant` has no `kube-apiserver` rule, so it is not a complete example ([[home-cluster-app-inventory]]).

> [!question] Unverified
> The sources do not say whether `home-assistant` loses cross-node gateway traffic without the `kube-apiserver` rule.

Other paths into pods:
- Home Assistant, Frigate, ESPHome, matter-server and govee2mqtt have a Multus leg on the IoT VLAN with no gateway and no NetworkPolicy. A UDM firewall rule is the only control ([[home-cluster-networking]]).
- [[memini]] `/v1` and `/mcp` bypass Authelia and rely on memini's API key ([[home-cluster-agents-md]]).

### Identity

- [[lldap]] is the user directory. Groups decide access: two-factor for `admin`, one-factor for `media` on the *arr apps, deny by default ([[home-cluster-networking]]).

WARNING: Before you add a second user to lldap, give Autobrr, Grafana, Immich, Paperless and Windmill their own `authorization_policies`. Any lldap account can use every OIDC client without one, and can enrol its own second factor ([[home-cluster-waitlist-readme]]).

> [!question] Unverified
> The warning names Windmill. The inventory at `bc9a054` has no `windmill` Kustomization ([[home-cluster-app-inventory]]). The sources do not say if its OIDC client still exists.

- OIDC client secrets go from the Authelia CLI straight into 1Password and never reach the screen ([[home-cluster-authelia-readme]]).

### Automation with write access

- [[claude-code-remote-control]] has `cluster-admin`, Talos credentials and push access to the repository. Since `f9e812c` its guard is auto mode: the `.claude/settings.json` allowlist, `ask` rules for Secret, kubeconfig and endpoint-override commands, and the auto-mode classifier for everything else. It deletes `settings.local.json` and plugins at each start and starts Remote Control only when the checked-out settings match `origin/main` ([[home-cluster-claude-code-readme]]). It has no route.
- At `21c1bc5` the same role belonged to [[codex-remote-control]]. Its guard was `prompt` rules, and a command that no rule matched ran with no prompt ([[home-cluster-codex-readme]]).
- The Kubernetes and Flux Operator MCP servers of the in-cluster agent start read-only, and the Kubernetes one cannot read Secrets ([[home-cluster-claude-code-readme]]). The `ops` agent is `.claude/agents/ops.md` again. Its tool list includes write tools such as `pods_delete` and `resources_create_or_update` ([[home-cluster-ops-agent]]).
- [[hermes]] had a Webapp (removed upstream at `f1ff372`, [[home-cluster-app-inventory]]). At `f9e812c` it had a Webapp behind Authelia and a gateway-only NetworkPolicy ([[home-cluster-ai-operations]], [[home-cluster-app-inventory]]). Its Signal proxy allows only text, typing, reaction and contact calls, and Cilium limits its egress ([[home-cluster-ai-operations]]).
- [[renovate]] automerges eligible updates after CI and the [[kritika]] gate. Renovate majors can automerge too. The Code Review Rules treat pull request text, release notes and web pages as untrusted ([[home-cluster-agents-md]], [[home-cluster-upgrade-procedures]]). The earlier review agent could edit config on a high rating ([[home-cluster-renovate-review-skill]]).

### Hardened example

[[waitlist]] is the most restricted app. It has three ValidatingAdmissionPolicies for its browser pods, and a fetcher with no credentials whose egress allows only one FQDN, with an `egressDeny` for private ranges ([[home-cluster-waitlist-readme]]).

## Analysis

The highest-value fixes in the sources are: add policies to the two external apps that have none (`plex`, `flux-instance`); add the `kube-apiserver` rule to `home-assistant`; add group limits to the five OIDC clients before any second user exists.

## Sources

- [[home-cluster-app-inventory]]
- [[home-cluster-agents-md]]
- [[home-cluster-networking]]
- [[home-cluster-waitlist-readme]]
- [[home-cluster-claude-code-readme]]
- [[home-cluster-codex-readme]]
- [[home-cluster-faq]]
- [[home-cluster-ai-operations]]
