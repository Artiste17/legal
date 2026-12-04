# 04 — Integrity and verification

Original source anchor: `e5d025dd6235a04223c24cc3b7d9fd8d4832b091`.

For each object, Git SHA-1 is calculated over `type + space + decimal payload length + NUL + payload`; payload SHA-256 is calculated over the unwrapped payload. These are distinct from an archive SHA-256.

The reconstructed evidence archive `RTW_LEGAL_OBJECT_REBUILD_009_v1.0_2026-12-04.zip` has SHA-256 `fa24baefb58ee83d7729599aadf580e54aeb991ebd12cb3ece796c1f515aec2e`. The archived copy was re-read and matched byte-for-byte. The archive itself is maintained separately and is not published here.

All three restored bundles passed strict Git fsck; all 49 unique objects were independently rehashed. See [object inventory](../02_GIT_OBJECT_GRAPH/objects.json).

`SHA256SUMS.txt` in this directory covers the derived public research files, relative to `RTW_FORENSICS/`. It excludes itself. From that directory: `shasum -a 256 -c 04_INTEGRITY/SHA256SUMS.txt`.

No external timestamp is claimed. Hash equality verifies content integrity, not authorship or legal rights.
