---
title: home-cluster docs — Storage
type: source
source: raw/2026-12-13-home-cluster-storage-f9e812c.md
author: Mike Chester
url: https://github.com/mchestr/home-cluster/blob/f9e812cdbdb90ed32983874c7520024ec9205666/docs/src/notes/storage.md
commit: f9e812c
created: 2026-12-13
updated: 2026-12-13
tags: [home-cluster, storage]
---

# home-cluster docs — Storage

## Summary

Short new page on how app data is stored and backed up in the [[home-cluster]]. It links to [[home-cluster-storage-operations]] and [[home-cluster-disaster-recovery]].

## Key points

- Home Assistant keeps its settings on three nodes: [[rook-ceph]] copies them over the Thunderbolt links, and [[volsync]] takes a daily snapshot that Restic sends to Cloudflare R2.
- The Immich database uses local disks. The `immich` and `postgres17` [[cloudnative-pg]] clusters each have three instances and send backups to R2. Apps that use the shared database component also write a dump to the NAS every four hours ([[home-nas]]).
- Kritika runs one PostgreSQL instance on Ceph, and its configuration has no R2 backup ([[kritika]]).

## Data and quotes

> "Kritika runs one PostgreSQL instance on Ceph. Its configuration has no R2 backup."

## Connections

- [[backup-strategy]], [[home-cluster-storage-operations]].

## Open questions

- Does the Kritika database need an R2 backup? The page says only that it has none. See [[backup-strategy]].
