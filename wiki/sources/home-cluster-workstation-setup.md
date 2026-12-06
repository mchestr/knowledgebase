---
title: home-cluster docs — Workstation Setup
type: source
source: raw/2026-12-06-home-cluster-workstation-setup-21c1bc5.md
previous_sources:
  - raw/2026-10-18-home-cluster-workstation-setup.md
author: Mike Chester
url: https://github.com/mchestr/home-cluster/blob/21c1bc5a1cf2f2bafb8fa783a8c86474bdd48fe8/docs/src/notes/workstation-setup.md
commit: 21c1bc5
created: 2026-10-18
updated: 2026-12-06
tags: [home-cluster, tooling]
---

# home-cluster docs — Workstation Setup

## Summary

The tools and configuration needed to manage the [[home-cluster]] from a Mac. Homebrew installs all tools. Krew installs the kubectl plugins.

## Key points

- Install: `task workstation:brew` (Homebrew packages) and `task workstation:krew` (kubectl plugins).
- Core tools: `kubernetes-cli`, `talosctl`, `flux`, `helm`, `helmfile`, `kustomize`. Others: `go-task`, `jq`, `yq`, `k9s`, `kubecolor`, `stern`, `viddy`, `cloudflared`, `gh`, `minijinja-cli`, `1password`, `1password-cli`.
- kubectl plugins: `browse-pvc`, `node-shell`, `rook-ceph`, `view-secret`, `cert-manager`, `cnpg`. The `rook-ceph` plugin replaces the Ceph toolbox pod ([[rook-ceph]]).
- The kubeconfig is `kubernetes/kubeconfig`. `task` sets `KUBECONFIG` for each task. `.mise.toml` exports `KUBECONFIG` and `TALOSCONFIG` to the shell.
- `TALOSCONFIG` is `talos/talosconfig` (git-ignored). `task talos:regen-certs` makes it again from the machine CA in 1Password. `task talos:kubeconfig` makes the kubeconfig again.
- 1Password login: `eval $(op signin)`. Check: `op user get --me`.
- Check the setup: `kubectl get nodes`, `talosctl version`, `flux check`, `op user get --me`.

## Data and quotes

Suggested aliases: `k=kubectl`, `kc=kubecolor`, `f=flux`, `watch=viddy`, `logs=stern`.

Version `21c1bc5` changed the intro text and added a "Related runbooks" footer. Tool lists are unchanged.

## Connections

- [[talos-linux]], [[flux]], [[rook-ceph]], [[cloudnative-pg]], [[external-secrets]].

## Open questions

- None.
