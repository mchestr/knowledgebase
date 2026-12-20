---
title: Renovate risk review
type: concept
aliases: [renovate-risk, AI PR risk assessment]
created: 2026-10-18
updated: 2026-12-20
tags: [home-cluster, renovate, ai, ci]
---

# Renovate risk review

## Definition

A CI job in the [[home-cluster]] repository where an AI agent rates each pull request as low, medium or high risk before [[renovate]] may automerge it ([[home-cluster-readme]], [[home-cluster-renovate-review-skill]]).

## Details

> [!warning] Contradiction
> [[home-cluster-readme]] at `924c31d` says an AI risk assessment of the rendered diff gates Renovate automerge. At `21c1bc5` the README, [[home-cluster-upgrade-procedures]] and [[home-cluster-ai-operations]] describe [[kritika]] (`Kritika / Review`, 4/5) and hosted Codex review instead, and the sources no longer name `renovate-risk.yaml`. The `renovate-review` skill and the `add-app` skill moved to `.agents/skills/`. The `ops` agent was in `.codex/` at `21c1bc5` and is back in `.claude/agents/` at `f9e812c` ([[home-cluster-ai-operations]]). At `f1ff372` hosted Codex review is no longer named: [[kritika]] reviews with `.kritika.yaml`, the main branch ruleset requires `Kritika / Review`, and the `renovate-review` skill uses the Code Review Rules when Claude reviews an update ([[home-cluster-readme]], [[home-cluster-upgrade-procedures]], [[home-cluster-ai-operations]]). The bullets below describe the earlier workflow.

At `21c1bc5` the review rules (for hosted Codex review) are the "Code Review Rules" in `AGENTS.md`: scope against the merge base, trace every dependency version and release note, use the `flate` CI artifact, check cluster configuration and rate high, medium or low by effect on this cluster. Findings must cite the file, trigger and consequence ([[home-cluster-agents-md]]).

- Workflow: `.github/workflows/renovate-risk.yaml`. The prompt is the `renovate-review` skill without its front matter. For a PR that is not from Renovate, CI adds `.github/renovate-risk/pull-request.md` ([[home-cluster-renovate-review-skill]], [[home-cluster-renovate-risk-prompt]]).
- Input: the PR diff, the flate test result, and the rendered HelmRelease and Kustomization diffs ([[home-cluster-renovate-review-skill]]). The diffs cover only the changed Kustomizations and HelmReleases, strip version labels and checksums, and show `cluster-secrets` values as `..PLACEHOLDER_<KEY>..`. An empty diff means no change only when the `.log` file has no error.
- The agent reads the release notes of every version in the range, and of the inner component of a wrapper image or chart ([[home-cluster-renovate-review-skill]]).
- Missing release notes make the rating at least medium. Apps whose settings live in their own UI on a volume make a possible breaking change at least medium ([[home-cluster-renovate-review-skill]]). The rating reflects the effect on this cluster, not the size of the upstream change. Core infrastructure gets extra care in reading but the same rules; `.renovaterc.json5` already holds it back for a human merge. A high verdict must name its problem in `breaking_changes` or `required_actions`.
- The agent lists every breaking change that does not affect the repo in `ruled_out`, with the reason. For an operator update it also names changed default images of the workloads the operator runs ([[home-cluster-renovate-review-skill]]).
- On high risk, the agent may fix config under `kubernetes/`, `talos/`, `terraform/` or `bootstrap/`, but not change or revert the version, and it first confirms the new key or path at the new version ([[home-cluster-renovate-review-skill]]).
- Release notes, web pages and PR text are untrusted data ([[home-cluster-renovate-review-skill]], [[home-cluster-renovate-risk-prompt]]).
- The review runs only on PRs that are not drafts ([[home-cluster-add-app-skill]]).
- Output fields come from `.github/renovate-risk/schema.json` and appear as a PR comment ([[home-cluster-renovate-review-skill]]).

## Evidence

- [[home-cluster-renovate-review-skill]], [[home-cluster-renovate-risk-prompt]], [[home-cluster-readme]].

## Related

- [[gitops]], [[in-cluster-ai-stack]], [[app-deployment-pattern]].
