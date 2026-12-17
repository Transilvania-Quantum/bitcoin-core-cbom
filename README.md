# Bitcoin Core CBOM

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25237383.svg)](https://doi.org/10.5281/zenodo.25237383)

**Every piece of cryptography in Bitcoin Core 32.1, and what a quantum computer would break.**
A Cryptography Bill of Materials (CBOM) for [Bitcoin Core](https://github.com/bitcoin/bitcoin)
32.1, built from its source, all eight release builds, their release signatures and five of the
builds running on regtest, with a post-quantum readiness report. 98 cryptographic assets, in
CycloneDX 1.7.

What it found, in brief:

1. **Coins whose public key is already on the chain** (pay-to-public-key, Taproot, reused
   addresses) can be stolen once a large quantum computer exists. Fixing that takes a soft fork;
   no release of Bitcoin Core can do it alone.
2. **The wallet reveals some public keys earlier than it has to** (`signmessage`, xpubs, PSBTs):
   warnings and documentation are within Bitcoin Core's reach today. Taproot change outputs
   expose keys too, but by a deliberate privacy choice.
3. **Peer-to-peer traffic recorded today could be decrypted later** (BIP324's key exchange), but
   it reveals only relay timing, and a hybrid post-quantum handshake needs no soft fork.

**Start here: [the summary](v32.1/summary.md)**, then the [detailed report](v32.1/report.md) and
the [CBOM](v32.1/cbom.cdx.json).

**Author:** Sorin Boloș, [Transilvania Quantum](https://transilvania-quantum.com), Cluj-Napoca, Romania

Each analysed release has its own folder, pinned to a signed tag and commit hash. A CBOM lists
every algorithm, protocol, key and certificate the release uses, where each is used, what it
protects and which builds contain it, in [CycloneDX 1.7](https://cyclonedx.org/capabilities/cbom/).
The report says what a quantum computer would break, what is weak already, and who can change
each part.

| Release | Commit | Start here | Details | Status |
|---|---|---|---|---|
| [v32.1](v32.1/) | `f0de87f040621468b956f01f526a43a010310501` | [Summary](v32.1/summary.md) | [Report](v32.1/report.md), [CBOM](v32.1/cbom.cdx.json), [one CBOM per build](v32.1/builds/) | Draft, for review (15 December 2026) |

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

A draft, not yet reviewed by Bitcoin Core's developers. Corrections are welcome as issues
([open one](../../issues/new/choose)); [CITATION.cff](CITATION.cff) says how to cite this work.
Anything that looks like a security problem in Bitcoin Core goes to the project privately first,
as its `SECURITY.md` asks, not here.
