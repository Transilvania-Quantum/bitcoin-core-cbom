# Bitcoin Core CBOM

A Cryptography Bill of Materials (CBOM) for [Bitcoin Core](https://github.com/bitcoin/bitcoin),
with a post-quantum readiness report.

**Author:** Sorin Boloș, [Transilvania Quantum](https://transilvania-quantum.com), Cluj-Napoca, Romania
**Contact:** [transilvania-quantum.com](https://transilvania-quantum.com)

Each analysed release has its own folder, pinned to a signed tag and commit hash. A CBOM lists
every algorithm, protocol, key and certificate the release uses, where each is used, what it
protects and which builds contain it, in [CycloneDX 1.7](https://cyclonedx.org/capabilities/cbom/).
The report says what a quantum computer would break, what is weak already, and who can change
each part.

| Release | Commit | Start here | Details | Status |
|---|---|---|---|---|
| [v32.1](v32.1/) | `f0de87f040621468b956f01f526a43a010310501` | [Summary](v32.1/summary.md) | [Report](v32.1/report.md), [CBOM](v32.1/cbom.cdx.json), [one CBOM per build](v32.1/builds/) | Draft, for review (14 December 2026) |

## How it is made

Static analysis of the source and build configuration, analysis of each release build's binaries,
runtime measurements of the release binaries on a private test network, analysis of the bundled
dependencies, and verification of the release's signatures and hashes. Reviewed decision files
bind every finding to an asset or dismiss it with a reason; the CBOMs and the report are generated
from them, and nobody edits them by hand. [METHOD.md](METHOD.md) describes the method in full;
[PLAN.md](PLAN.md) records the plan and progress for v32.1.

## Layout

```
METHOD.md               How the CBOM and the report are built
PLAN.md                 The plan for v32.1, its decisions and progress
CHANGES.md              Cryptographic changes between analysed releases
v32.1/
  summary.md            The findings in brief, for people (start here)
  report.md             The PQC readiness report (generated)
  cbom.cdx.json         The CBOM, CycloneDX 1.7 (generated)
  builds/<host>.cdx.json  One CBOM per build (generated)
  scope.yaml            What the CBOM covers, the builds, and why anything is left out
  provenance.md         How the tag, the source and the release files were verified
  evidence/             Tag object, signatures and verification outputs
  findings/             What each collector found: the evidence the CBOM cites
  inventory.yaml        Decisions: assets, libraries, false positives, unused cryptography
  checklist.yaml        Each of the 15 categories answered
  levels.yaml           Each algorithm's classical and quantum security level, with sources
  migration.yaml        The report's items: exposure, who can change it, what to move to
scripts/utxo-exposure/  Planned: public-key exposure in the UTXO set
```

`cbom-1.6.cdx.json` (a CycloneDX 1.6 copy for tools that don't read 1.7 yet) is regenerated and not
committed.

## Licence

The reports, summaries, CBOMs and decision files in this repository are licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/):
you may share and adapt them, with credit to Sorin Boloș, Transilvania Quantum. Bitcoin Core itself
is MIT-licensed by its developers; the evidence files quote its release signatures and checksums
as published.

## Status

A draft, not yet reviewed by Bitcoin Core's developers. Corrections are welcome as issues.
Anything that looks like a security problem in Bitcoin Core goes to the project privately first,
as its `SECURITY.md` asks, not here.
