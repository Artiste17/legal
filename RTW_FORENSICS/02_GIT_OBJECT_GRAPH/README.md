# 02 — Git object graph

Public reference inventory observed 2026-12-04: [GitHub refs](https://api.github.com/repos/TheBitcoinFoundation/legal/git/refs).

| Reference | Commit |
|---|---|
| master | `e5d025dd6235a04223c24cc3b7d9fd8d4832b091` |
| refs/pull/1/head | `65b2584b541b60a5c8dc8bd42d09590c0c3ed032` |
| refs/pull/1/merge | `42343dba825ff0636a511bc13b36623e5914b2bd` |

The final merge and PR merge object have identical ordered parents and tree `4b625792f2b1db7f81d69babadf205a4c57d0320` but distinct commit metadata. Software Heritage returned 404 for the PR merge revision at the time of the audit.

Reconstructed official graph: 14 commits, 20 trees, 13 blobs (47 objects). Including the separate upstream root and tree: 15 commits, 21 trees, 13 blobs (49 objects). The author's fork is represented by 45 objects. Three bundles were restored and passed `git fsck --full --strict`; all 49 unique payloads were rehashed. The [object inventory](objects.json) lists byte lengths and payload SHA-256 values, without author contact information.

Scope is the observed reachable graph, not inaccessible objects or reflogs. This is reconstruction from archived files and Git API metadata, not a direct mirror clone.
