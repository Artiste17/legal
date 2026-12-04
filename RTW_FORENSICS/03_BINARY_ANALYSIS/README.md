# 03 — Binary analysis

Status: initial findings; full B-tree parsing remains OPEN.

Two historical `.DS_Store` blobs are each 6,148 bytes, with `Bud1` format signature. They differ at 473 byte positions. Both were retrieved from [historical tree](https://api.github.com/repos/TheBitcoinFoundation/legal/git/trees/55d7ecff0f1d3e6d43d898e90234dbcaea4ca3cd?recursive=1) and their Git hashes were reproduced.

| Object | Git blob SHA-1 | SHA-256 |
|---|---|---|
| White Papers/.DS_Store | `84c620583597ef6e1ccac1e74812aa5e1bb6f696` | `c9f4d05f13e2c086b77a8a640f25e6a6628a12f3dc9e3fc6a4021efb5b6ff88e` |
| .DS_Store | `d6e6b78986dd6c93b63f8caff98f9c16298b1ef3` | `635178511cec72cf73076a124abf89ef774f0022065145db6adb0fd86f789bd0` |

The root blob contains a 175-byte `bplist00` object at offset 1160 (zero-based), successfully parsed using Python `plistlib`. Its keys describe Finder window bounds, sidebar, toolbar, status bar, path bar and sidebar width. The other blob includes UTF-16BE `.git` strings. These observations are consistent with ordinary Finder metadata and do not establish any hidden message.

No raw metadata, contact details or unrelated personal information are republished here.
