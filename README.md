# Bitcoin Core CBOM

A Cryptography Bill of Materials (CBOM) for [Bitcoin Core](https://github.com/bitcoin/bitcoin),
with a post-quantum readiness report, by Transilvania Quantum.

Each analysed release has its own folder, pinned to a signed tag and commit hash. A CBOM lists
every algorithm, protocol, key and certificate the release uses, where each is used, what it
protects and which builds contain it, in [CycloneDX 1.7](https://cyclonedx.org/capabilities/cbom/).
The report says what a quantum computer would break, what is weak already, and who can change
each part.

| Release | Commit | CBOM | Report | Status |
|---|---|---|---|---|
| [v32.1](v32.1/) | `f0de87f040621468b956f01f526a43a010310501` | [cbom.cdx.json](v32.1/cbom.cdx.json), and [one per build](v32.1/builds/) | [report.md](v32.1/report.md) | Drafted, for review |

## How it is made

With [cbom-tools](https://github.com/Transilvania-Quantum/cbom-tools): tools find, the agent
drafts, people decide. Collectors scan the source at the tagged commit, the eight release builds'
executables (and their debug symbols), the release's checksums and signatures, and the binaries
at work on regtest. Reviewed decision files bind every finding to an asset, or dismiss it with a
reason; `build.py` generates the CBOMs, `check.py` fails when anything is unaccounted for, and
`report.py` writes the report. Nobody edits a CBOM by hand. [PLAN.md](PLAN.md) has the plan and
its progress; cbom-tools' README has the commands.

## Layout

```
PLAN.md                 The plan for v32.1, its decisions and progress
CHANGES.md              Cryptographic changes between analysed releases
v32.1/
  scope.yaml            What the CBOM covers, the builds, and why anything is left out
  provenance.md         How the tag, the source and the release files were verified
  evidence/             Tag object, signatures and verification outputs
  inventory.yaml        Decisions: assets, libraries, false positives, unused cryptography
  checklist.yaml        Each of the 15 categories answered
  levels.yaml           Each algorithm's classical and quantum security level, with sources
  migration.yaml        The report's items: exposure, who can change it, what to move to
  cbom.cdx.json         The CBOM, CycloneDX 1.7 (generated)
  builds/<host>.cdx.json  One CBOM per build (generated)
  report.md             The PQC readiness report (generated)
scripts/utxo-exposure/  Planned: public-key exposure in the UTXO set
```

`findings/` (the collectors' output) and `cbom-1.6.cdx.json` (a copy for CBOMkit) are
regenerated and not committed.

## Status

Drafted by an agent and not yet reviewed by people, nor by Bitcoin Core developers.
Corrections are welcome as issues.
