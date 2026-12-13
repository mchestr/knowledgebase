---
title: home-cluster docs — Secrets Management
type: source
source: raw/2026-12-13-home-cluster-secrets-management-f9e812c.md
previous_sources:
  - raw/2026-12-06-home-cluster-secrets-management-21c1bc5.md
  - raw/2026-10-18-home-cluster-secrets-management.md
author: Mike Chester
url: https://github.com/mchestr/home-cluster/blob/f9e812cdbdb90ed32983874c7520024ec9205666/docs/src/notes/secrets-management.md
commit: f9e812c
created: 2026-10-18
updated: 2026-12-13
tags: [home-cluster, secrets, runbook]
---

# home-cluster docs — Secrets Management

## Summary

How secrets flow from 1Password into the cluster with [[external-secrets]], and how to add, sync, rotate and debug them.

## Key points

- Flow: 1Password, then 1Password Connect, then the External Secrets Operator, then Kubernetes Secrets. All secrets are in the `kubernetes` vault.
- Two exceptions: `op inject` renders the Talos machine secrets and bootstrap secrets (`op://kubernetes/...` references). `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_TUNNEL_ID` come from the `cluster-secrets` Secret as Flux `${VAR}` substitutions.
- Generated credentials have their own scripts: `kubernetes/apps/default/authelia/app/README.md` (OIDC clients) and `kubernetes/components/cnpg/README.md` (database users).
- Add a secret: make a 1Password item, add an `ExternalSecret` with `ClusterSecretStore` `onepassword`, commit.
- Sync all: `task kubernetes:sync-secrets`. Sync one: annotate the ExternalSecret with `force-sync="$(date +%s)"`.
- Rotate: change the value in 1Password, force a sync, restart the deployment.
- Errors: `item not found`, `field not found`, `connect error` (1Password Connect pod is down).
- Emergency: `kubectl create secret generic` works, but External Secrets overwrites it when it recovers.

## Data and quotes

None.

Version `21c1bc5` replaced the text flow with a diagram (vault, 1Password Connect, External Secrets Operator, Kubernetes Secret) and a new intro. Procedures are unchanged.

Version `f9e812c` replaced the Mermaid diagram with an included map, `secrets-map.html`. The vault name is written `Kubernetes` instead of `kubernetes`. The `op://kubernetes/...` references are unchanged.

## Connections

- [[external-secrets]], [[authelia]], [[cloudnative-pg]], [[app-deployment-pattern]].

## Open questions

- None.
