---
title: memini
type: entity
kind: software
aliases: []
created: 2026-10-18
updated: 2026-12-06
tags: [home-cluster, ai]
---

# memini

## Summary

Persistent memory for AI agents (eleboucher/memini), at `memini.chestr.dev` in the `ai` namespace ([[home-cluster-readme]], [[home-cluster-agents-md]]).

## Facts

- At `21c1bc5` it calls the OpenAI API for embeddings and chat, with a separate API key supplied by [[external-secrets]] ([[home-cluster-agents-md]], [[home-cluster-ai-operations]]). Earlier versions used the in-cluster text-embeddings service for vectors and [[litellm]] for chat. `memini` no longer depends on `text-embeddings` ([[home-cluster-app-inventory]]).
- The `/v1` and `/mcp` paths bypass [[authelia]], because memini's own API key protects them ([[home-cluster-agents-md]]).
- It is on `envoy-internal`, with the `volsync` component ([[home-cluster-app-inventory]]).

## Related

- [[in-cluster-ai-stack]], [[security-posture]].
