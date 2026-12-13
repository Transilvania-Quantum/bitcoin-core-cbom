# Bitcoin Core CBOM

A Cryptography Bill of Materials (CBOM) for [Bitcoin Core](https://github.com/bitcoin/bitcoin),
with a post-quantum exposure analysis, by Transilvania Quantum.

Each analysed release has its own folder, pinned to a signed tag and commit hash.

| Release | Commit | Status |
|---|---|---|
| [v32.1](v32.1/) | `f0de87f040621468b956f01f526a43a010310501` | In progress |

## Layout

```
method/                 Scope, method and review checklist (start with method/scope.md)
v32.1/
  cbom.cdx.json         CycloneDX CBOM (to be produced)
  REPORT.md             Analysis and recommendations (to be produced)
  evidence/             Tag object, signature, verification outputs
  scans/                Raw scanner outputs
scripts/utxo-exposure/  Reproducible analysis of public-key exposure in the UTXO set
CHANGES.md              Cryptographic changes between analysed releases
```

## Status

Work in progress. Nothing here has been reviewed by Bitcoin Core developers yet.
Corrections are welcome as issues.
