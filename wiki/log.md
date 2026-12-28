# Log

Append-only record of wiki operations. Add new entries at the bottom.
Heading format: `## [YYYY-MM-DD] <op> | <title>`. Ops: `ingest`, `query`, `lint`, `update`.
Find recent entries with `grep '^## \[' wiki/log.md | tail -5`.

## [2026-10-18] update | Initialize knowledge base

- Created the repository structure, schema, skills and lint workflows.

## [2026-10-18] ingest | home-cluster docs and README

- Source: https://github.com/mchestr/home-cluster/tree/2ce9069c102d7eda4c430078c05a2c400befe730/docs and README.md. 12 raw files, plus `raw/assets/thunderbolt.png`.
- Created sources: home-cluster-readme, -workstation-setup, -bootstrap, -networking, -observability, -storage-operations, -node-management, -application-deployment, -secrets-management, -upgrade-procedures, -troubleshooting, -disaster-recovery.
- Created entities: home-cluster, ms-01, home-nas, udm-pro-max, talos-linux, flux, cilium, rook-ceph, envoy-gateway, authelia, cloudflare-tunnel, external-secrets, volsync, cloudnative-pg, tuppr, renovate, victorialogs, kube-prometheus-stack.
- Created concepts: gitops, internal-vs-external-gateway, split-horizon-dns, bgp-load-balancing, thunderbolt-ring-network, backup-strategy, app-deployment-pattern.
- Created syntheses: triage-runbook, node-failure-runbook, complete-cluster-loss-runbook.
- Updated: index, overview.
- Contradictions: NAS model (home-nas), Renovate automerge condition (renovate). Unverified: current Talos version (talos-linux).

## [2026-10-18] ingest | home-cluster docs at eff692f

- Source: home-cluster commit eff692f, "docs: align Renovate automerge rules and Talos version with the repo". Only `application-deployment.md` and `upgrade-procedures.md` changed.
- New raw files: `raw/2026-10-18-home-cluster-application-deployment-eff692f.md`, `raw/2026-10-18-home-cluster-upgrade-procedures-eff692f.md`.
- Updated sources: home-cluster-application-deployment, home-cluster-upgrade-procedures (`source` now points to the new raw files; old files in `previous_sources`).
- Updated: renovate (contradiction settled), talos-linux (version confirmed: Talos 1.14, Kubernetes 1.37), tuppr, overview, index.
- Still open: NAS model (home-nas).
- Schema: added the `previous_sources` rule to CLAUDE.md, the lint and the kb-ingest skill.

## [2026-10-18] ingest | home-cluster docs at e36a8c8

- Source: home-cluster commit e36a8c8, "docs: replace the Synology DS920+ with the UNAS Pro 8 in the README". Only `README.md` and `networking.md` changed.
- New raw files: `raw/2026-10-18-home-cluster-readme-e36a8c8.md`, `raw/2026-10-18-home-cluster-networking-e36a8c8.md`.
- Updated sources: home-cluster-readme, home-cluster-networking (`source` now points to the new raw files; old files in `previous_sources`).
- Updated: home-nas (contradiction settled; UNAS Pro 8 at 10.0.40.13), home-cluster (removed the unsourced "media" claim), overview, index.

## [2026-10-18] ingest | home-cluster repository prose and app inventory at e36a8c8

- Source: 14 markdown files outside `docs/` (AGENTS.md, Claude agent and skills, renovate-risk prompt, component READMEs) and a generated app inventory of 98 Flux Kustomizations. Skipped: issue and PR templates, the 11-byte CLAUDE.md, all YAML.
- Created sources: home-cluster-agents-md, -ops-agent, -add-app-skill, -renovate-review-skill, -renovate-risk-prompt, -volsync-restore-skill, -claude-code-readme, -claude-code-agent-instructions, -authelia-readme, -cilium-config-readme, -rook-ceph-readme, -waitlist-readme, -cnpg-component-readme, -terraform-readme, -app-inventory.
- Created entities: claude-code-remote-control, litellm, memini, lldap, waitlist, gatus, cloudflare-terraform.
- Created concepts: in-cluster-ai-stack, renovate-risk-review.
- Created syntheses: security-posture, app-inventory.
- Updated: home-cluster, authelia, cilium, udm-pro-max, rook-ceph, cloudnative-pg, home-nas, volsync, renovate, flux, talos-linux, cloudflare-tunnel, kube-prometheus-stack, internal-vs-external-gateway, bgp-load-balancing, app-deployment-pattern, gitops, overview, index.
- Contradiction: NetworkPolicy reference app (docs say home-assistant, AGENTS.md and code say radicale).
- Lint: wikilink targets now drop the trailing backslash of `[[page\|alias]]` in tables.

## [2026-10-18] ingest | home-cluster at fa79b82

- Source: home-cluster commits 470f9f8 "chore(waitlist): remove the README" and fa79b82 "docs(networking): name radicale as the NetworkPolicy reference".
- New raw files: `raw/2026-10-18-home-cluster-{networking,application-deployment,authelia-readme}-fa79b82.md`.
- Updated sources: home-cluster-networking, home-cluster-application-deployment, home-cluster-authelia-readme (new versions), home-cluster-waitlist-readme (removed upstream), home-cluster-agents-md.
- Updated: internal-vs-external-gateway and security-posture (contradiction settled: radicale is the reference), waitlist, overview, index.
- Schema: added the `removed_upstream` rule to CLAUDE.md and the kb-ingest skill.

## [2026-10-22] ingest | Incident: a Plex user cannot sign in to Seerr

- Schema: added the `issue` and `sop` page types, `wiki/issues/`, `wiki/sops/`, their templates, the "Issues and SOPs" rules and the personal-information rule to CLAUDE.md, the lint and the kb-ingest and kb-query skills.
- New raw file: `raw/2026-10-22-incident-seerr-plex-signin.md`.
- Created source: incident-2026-10-22-seerr-plex-signin.
- Created entities: seerr, plex-manager.
- Created issue: seerr-plex-user-cannot-sign-in.
- Created SOP: look-up-a-plex-user.
- Updated: index.

## [2026-10-28] ingest | Incident: the Fluent Bit chart mirror denies pulls

- New raw file: `raw/2026-10-28-incident-fluent-bit-chart-mirror-403.md`.
- Created source: incident-2026-10-28-fluent-bit-chart-mirror-403.
- Created issue: oci-chart-pull-denied.
- Updated: victorialogs, flux, index.

## [2026-11-08] ingest | home-cluster at 924c31d

- Source: home-cluster commit 924c31d. Unattended re-ingest of 11 changed sources. New raw files: `raw/2026-11-08-home-cluster-{add-app-skill,renovate-review-skill,renovate-risk-prompt,agents-md,readme,application-deployment,networking,upgrade-procedures,claude-code-readme,claude-code-agent-instructions,app-inventory}-924c31d.md`.
- Updated sources: home-cluster-add-app-skill, home-cluster-renovate-review-skill, home-cluster-renovate-risk-prompt, home-cluster-agents-md, home-cluster-readme, home-cluster-application-deployment, home-cluster-networking, home-cluster-upgrade-procedures, home-cluster-claude-code-readme, home-cluster-claude-code-agent-instructions, home-cluster-app-inventory.
- Updated: home-cluster, flux, renovate, claude-code-remote-control, renovate-risk-review, gitops, app-deployment-pattern, bgp-load-balancing, app-inventory, security-posture, overview, index.
- Changes: flux-local replaced by flate and a single `ci.yaml`; Renovate rules moved to `.renovaterc.json5`; new commit-type table; the in-cluster Claude Code gets terraform and the knowledge base; Jellyfin removed from the networking doc; the inventory dropped jellyfin, jellyplex-watched and windmill and added silo (96 Kustomizations).

## [2026-11-15] ingest | home-cluster at bc9a054

- Source: home-cluster commit bc9a054. Unattended re-ingest of 2 changed sources. New raw files: `raw/2026-11-15-home-cluster-{renovate-review-skill,app-inventory}-bc9a054.md`.
- Updated sources: home-cluster-renovate-review-skill, home-cluster-app-inventory.
- Updated: renovate-risk-review, app-inventory, security-posture, authelia, gatus, overview.
- Changes: review skill adds `ruled_out`, operator-image and home-operations rebuild checks, UI-settings rule and a rating-by-effect rule; inventory shows policies for authelia, gatus and kromgo, and many image bumps (still 96 Kustomizations).

## [2026-11-22] ingest | home-cluster at 4c41c3b

- Source: home-cluster commit 4c41c3b. Unattended re-ingest of 1 changed source. New raw file: `raw/2026-11-22-home-cluster-app-inventory-4c41c3b.md`.
- Updated sources: home-cluster-app-inventory.
- Updated: app-inventory, authelia, gatus, overview.
- Changes: image bumps only (still 96 Kustomizations, no policy or dependsOn change).

## [2026-11-29] ingest | home-cluster at f836cbc

- Source: home-cluster commit f836cbc. Unattended re-ingest of 1 changed source. New raw file: `raw/2026-11-29-home-cluster-app-inventory-f836cbc.md`.
- Updated sources: home-cluster-app-inventory.
- Updated: app-inventory, authelia, gatus, overview.
- Changes: image bumps only, including `postgres-init` 18 to 19 in every cnpg app (still 96 Kustomizations, no policy or dependsOn change).

## [2026-12-06] ingest | home-cluster at 21c1bc5

- Source: home-cluster commit 21c1bc5. Unattended re-ingest: 14 changed sources, 3 added, 7 removed upstream. New raw files: `raw/2026-12-06-home-cluster-*-21c1bc5.md`.
- Created: home-cluster-ai-operations, home-cluster-codex-readme, home-cluster-hardware, codex-remote-control, hermes, kritika.
- Updated sources: home-cluster-agents-md, home-cluster-readme, home-cluster-application-deployment, home-cluster-bootstrap, home-cluster-disaster-recovery, home-cluster-networking, home-cluster-node-management, home-cluster-observability, home-cluster-secrets-management, home-cluster-storage-operations, home-cluster-troubleshooting, home-cluster-upgrade-procedures, home-cluster-workstation-setup, home-cluster-app-inventory.
- Marked removed upstream: home-cluster-add-app-skill, home-cluster-ops-agent, home-cluster-renovate-review-skill, home-cluster-volsync-restore-skill, home-cluster-renovate-risk-prompt, home-cluster-claude-code-readme, home-cluster-claude-code-agent-instructions.
- Updated: claude-code-remote-control, litellm, memini, kube-prometheus-stack, renovate, home-cluster, in-cluster-ai-stack, renovate-risk-review, app-inventory, security-posture, overview, index.
- Changes: Codex replaced Claude Code; LiteLLM and text-embeddings removed; memini uses the OpenAI API; Kritika gates Renovate PRs; Hermes and Signal added; Code Review Rules added to AGENTS.md; docs gained diagrams and runbook links (98 Kustomizations).

## [2026-12-13] ingest | Weekly re-ingest of home-cluster at f9e812c
- Created: wiki/sources/home-cluster-faq.md, wiki/sources/home-cluster-network-reference.md, wiki/sources/home-cluster-observability-reference.md, wiki/sources/home-cluster-storage.md
- Changed sources (new version f9e812c): home-cluster-agents-md, home-cluster-ai-operations, home-cluster-app-inventory, home-cluster-application-deployment, home-cluster-bootstrap, home-cluster-claude-code-agent-instructions, home-cluster-claude-code-readme, home-cluster-disaster-recovery, home-cluster-hardware, home-cluster-networking, home-cluster-observability, home-cluster-ops-agent, home-cluster-readme, home-cluster-secrets-management, home-cluster-storage-operations, home-cluster-upgrade-procedures
- Removed upstream: wiki/sources/home-cluster-codex-readme.md
- Changed entities and concepts: claude-code-remote-control, codex-remote-control, hermes, kritika, flux, gatus, kube-prometheus-stack, victorialogs, volsync, rook-ceph, ms-01, home-cluster, in-cluster-ai-stack, app-deployment-pattern, backup-strategy, bgp-load-balancing, internal-vs-external-gateway, split-horizon-dns, thunderbolt-ring-network, renovate-risk-review
- Changed syntheses: app-inventory, security-posture
- Changed: wiki/overview.md, wiki/index.md

## [2026-12-20] ingest | Weekly re-ingest of home-cluster at f1ff372
- Changed sources (new version f1ff372): home-cluster-agents-md, home-cluster-readme, home-cluster-ai-operations, home-cluster-application-deployment, home-cluster-faq, home-cluster-observability, home-cluster-upgrade-procedures, home-cluster-app-inventory
- Changed entities and concepts: hermes (removed upstream), kritika, kube-prometheus-stack, home-cluster, in-cluster-ai-stack, renovate-risk-review
- Changed syntheses: app-inventory, security-posture
- Changed: wiki/overview.md, wiki/index.md
- Changes: Hermes, signal-cli and signal-cli-access removed (96 Kustomizations); hosted Codex review replaced by Kritika in the docs; the `Kritika / Review` ruleset is now in force; image bumps.

## [2026-12-27] ingest | Weekly re-ingest of home-cluster at 998c61b
- Changed sources (new version 998c61b): home-cluster-app-inventory
- Changed syntheses: app-inventory
- Changed: wiki/index.md
- Changes: image bumps only (96 Kustomizations), including immich v4.0.1.

## [2026-12-28] lint | Weekly lint
- Changed: wiki/index.md (app-inventory entry said 99 Kustomizations; the page says 96), wiki/overview.md (source commit range), wiki/entities/home-cluster.md (Kustomization count commit)
