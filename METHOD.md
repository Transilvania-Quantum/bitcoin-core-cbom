# How the CBOM is built

This document describes how Transilvania Quantum builds the Cryptography Bill of Materials (CBOM)
and the post-quantum readiness report for each Bitcoin Core release in this repository. Each
release folder (`v32.1/`, …) records its own inputs, decisions and results; this file describes
the method they share.

The principle: **tools find, people decide, nothing is edited by hand.** Collectors write what
they find to `findings/`. Reviewed decision files bind each finding to a cryptographic asset, or
dismiss it with a reason. The CBOM and the report are generated from the decisions and the
findings, and a gate fails when any finding is unaccounted for.

## 1. Provenance of the inputs

Before any analysis, the inputs are verified, so that the CBOM describes exactly what users run.

- The release tag's OpenPGP signature, and its signer's key, cross-checked across independent
  sources (the builders' key repository, a keyserver, the maintainers' `trusted-keys` list).
- The source tarball against the signed `SHA256SUMS`, and against the tag: the release tarball is
  compared byte for byte with `git archive` of the tag.
- Every release artifact against `SHA256SUMS`, and `SHA256SUMS` against the builders' signatures,
  each builder's key cross-checked the same way.
- The code signatures of the Windows binaries, and the relation between each signed binary and its
  reproducibly built unsigned twin.

Each release's `provenance.md` records what was checked, how, and with which result; the raw
outputs are in its `evidence/` folder.

## 2. The analyses

Five independent views of the same release. They overlap on purpose: an asset seen by several is
better established, and a disagreement between them is a finding.

### 2.1 Static analysis of the source and build configuration

Semgrep rules over the source at the tagged commit: Bitcoin Core's own cryptographic API (hashes,
HMAC, HKDF, ChaCha20-Poly1305, AES, SipHash, MuHash, keys and signatures, BIP32, BIP324,
randomness, encodings), libsecp256k1's API, operating-system random and cryptographic APIs, and
catch-all rules for cryptographic headers, names and constants. Further rules read the build
system: which libsecp256k1 modules and assembly are enabled, which SHA-256 implementations are
compiled and under which conditions, and the release process (Guix, code signing, verification
scripts). `scope.yaml` lists what is scanned and why anything is left out (tests, benchmarks,
fuzzing, CI and documentation).

### 2.2 Binary analysis of each release build

The release's own executables, for each of the eight builds: format and architecture, hash, linked
libraries and imported functions, the cryptographic symbols in the debug archives (Linux and
Windows), and strings naming cryptographic implementations. A separate scanner looks for
cryptographic constants (SHA-2, SHA-1, RIPEMD-160, Keccak, ChaCha, AES, SipHash, curve parameters…)
in every executable, as a cross-check independent of symbols. For the stripped macOS executables,
the encodings of the CPU's SHA-256 instructions show which implementations are present. This is
what makes the CBOM per build: the same source compiles to different cryptography on different
targets. Where a build ships debug files (Linux and Windows), each symbol finding also gives the
file and line in the source at the pinned commit where its functions are defined, read from the
debug information, so a symbol in an executable leads back to the code that compiled to it.

### 2.3 Runtime analysis

Two nodes from each release build that can run here, started on regtest (a private test chain),
connected only to each other, without network access: natively on Windows, and in Docker for the
Linux builds (emulated with QEMU except x86_64). The runs measure what the code analysis can only
infer: which SHA-256 implementation the node selects, which hardware random sources it uses, a
BIP324 encrypted connection between the two nodes, wallet encryption and its key-derivation
rounds, RPC authentication (cookie and rpcauth, with a wrong password refused), message signing,
ECDSA and Schnorr spends, MuSig2 descriptors, block filters and the UTXO set hashes. The collector
records names, versions and counts only; every key is throwaway regtest material and none is
kept.

### 2.4 Dependency analysis

The libraries vendored in the source tree (libsecp256k1, LevelDB, CRC32C, minisketch, ctaes,
libmultiprocess, UniValue) and those the release builds from `depends/` (Qt, ZeroMQ, Cap'n Proto,
SQLite and others): their versions, the hashes that pin their sources, and the build options that
switch cryptography on or off (for example Qt built without OpenSSL, ZeroMQ without CURVE). Each
library becomes a component of the CBOM, with its package URL, the subtree commit or the source
archive and its SHA-256, the cryptographic assets it provides, and the libraries it uses (LevelDB
uses CRC32C, Qt the X11 libraries on Linux). The CBOM's dependencies also name the assets Bitcoin
Core implements itself, and its compositions say how complete each list of dependencies is.

### 2.5 Release and supply-chain analysis

The signatures and hashes that protect the release itself: the tag and commit signatures and the
`Tree-SHA512` lines, git's SHA-1 object format, `SHA256SUMS` and the builders' OpenPGP signatures,
the dependencies' pinned hashes, and the Windows Authenticode and macOS code signatures with their
certificate chains and timestamps.

## 3. Decisions

The findings become a CBOM through decision files in each release folder, drafted with the help of
an AI agent from the evidence and reviewed by a person:

- `inventory.yaml`: the cryptographic assets (algorithms, protocols, keys, certificates), what each
  protects, which findings are its evidence, which builds contain it, its known weaknesses with
  their CWE, and the libraries. Findings that aren't cryptography are dismissed here, with a reason.
- `checklist.yaml`: fifteen questions every CBOM answers, from consensus signatures to third-party
  libraries, each with its assets or "none, because …".
- `levels.yaml`: each algorithm's classical security level and NIST quantum security category,
  each with its sources (NIST SP 800-57, IR 8547, FIPS 203–205; SEC 2 for secp256k1).
- `migration.yaml`: the report's items, ranked by exposure: key exchange first (traffic recorded
  today), then signatures, then hashes and symmetric cryptography; for each, who can change it and
  what to move to.

Each asset is labelled with how it is known: **measured** (seen at work in a run), **observed**
(reported by the signed release), or **inferred** (from source, binaries or build files alone, with
the reason no run showed it).

## 4. Generation and the gate

`build.py` (from cbom-tools) generates the CBOM of the whole release (`cbom.cdx.json`, CycloneDX
1.7) and one per build (`builds/<host>.cdx.json`). Each CBOM keeps its serial number across
analyses of the release, and its `version` counts its revisions: a CBOM whose content changed since
its last commit is the next version, dated by `scope.yaml`'s `analysis.date`. `check.py --strict`
fails when a finding is bound to no asset, an asset lacks evidence or levels, a build's binaries
show an asset its decision leaves out, a new version keeps the old date, or the report is out of
date. `report.py` writes `report.md` from the CBOM and `migration.yaml`; it opens with a link to
`summary.md`, the summary written by people.

Citations in each CBOM say where every field comes from: a decision file, the Cryptography
Registry, the tool behind a piece of evidence, the collector that recorded a fact about its own
run (an artifact's SHA-256, a run), or `build.py` for what it computes.

## 5. The CBOM's own properties

CycloneDX leaves room for properties of one's own, by namespace. Ours are `tq:cbom:…`, and these
are their meanings.

On a component (an asset or a library):

| Property | Meaning | Source |
|---|---|---|
| `tq:cbom:category` | The checklist category the asset answers to, such as `consensus-signatures` or `p2p-transport`. | `inventory.yaml` |
| `tq:cbom:basis` | How the asset is known: `measured` (seen at work in a run), `observed` (reported by the signed release), or `inferred` (from source, binaries or build files alone). | computed |
| `tq:cbom:builds` | The builds, by host, that contain the asset or library; `none` for what concerns the source or the release process alone, such as the keys that sign commits (such a component also has the scope `excluded`). | `inventory.yaml`, else every build |
| `tq:cbom:builds:shown` | Of those builds, the ones whose own executables or runs show it. A stripped macOS executable shows little, so this is evidence, not the decision. | computed |
| `tq:cbom:levels:sources` | The sources of the asset's classical security level and NIST quantum category. | `levels.yaml` |
| `tq:cbom:levels:note` | How the levels were read from those sources. | `levels.yaml` |
| `tq:cbom:levels:shor` | `true`: Shor's algorithm breaks it outright (quantum category 0 for that reason). | `levels.yaml` |
| `tq:cbom:levels:unrated` | Why no level applies: an algorithm NIST's tables don't rate (SipHash), a checksum or a non-cryptographic hash or generator, a random source the CBOM can't see into, a key only as strong as its passphrase, or memory hygiene. | `levels.yaml` |
| `tq:cbom:weakness` | A known weakness, quantum computers aside: an id, what it is, and its CWE. | `inventory.yaml` |
| `tq:cbom:catch-all-hits` | How many findings of the broad catch-all rules are bound to the asset; they are counted, not listed, so the precise evidence isn't buried. | computed |
| `tq:cbom:evidence:outside-source` | In the 1.6 copy for CBOMkit only: how many occurrences it leaves out because they are in release files, runs or signatures, not the source. | computed |

On the CBOM (its metadata):

| Property | Meaning | Source |
|---|---|---|
| `tq:cbom:builds` | The builds the release publishes, by host. | `scope.yaml` |
| `tq:cbom:build`, `tq:cbom:build:<field>` | In a build's CBOM: its host, and the build's entry in `scope.yaml` (operating system, architecture, artifacts, how it ran). | `scope.yaml` |
| `tq:cbom:surface` | Each analysis whose findings the CBOM rests on: `code`, `binaries`, `release`, `runtime`. | the collector |
| `tq:cbom:scope:<surface>:include`, `:exclude` | What an analysis covers, and what it leaves out, with the reason. | `scope.yaml` |
| `tq:cbom:code:files-in-scope`, `:files-scanned` | How many files the source analysis had in scope, and scanned. | the code collector |
| `tq:cbom:binaries:artifact`, `tq:cbom:release:artifact` | Each release file read, with its SHA-256. | the collector |
| `tq:cbom:runtime:run`, `tq:cbom:runtime:not-run` | Each build run on regtest, with what it measured (such as the wallet's key-derivation rounds); each build not run, with the reason. | the runtime collector |
| `tq:cbom:checklist:<category>`, `:later` | The answer to each checklist question, and what is left for later. | `checklist.yaml` |
| `tq:cbom:unused` | Cryptography that is present but that nothing uses, with the reason it gets no component. | `inventory.yaml` |
| `tq:cbom:source-commit` | The commit of the source the CBOM describes. | `scope.yaml` |
| `tq:cbom:dirty` | `true` if a collector ran on a working tree with uncommitted changes; a published CBOM never has it. | the collector |

A tool may carry `tq:cbom:image`, the pinned container image it ran in.

## 6. Limits

- The CBOM describes one release as shipped, not the Bitcoin ecosystem.
- Builds that cannot run on the analysis machine (macOS, big-endian POWER) rest on code and binary
  analysis only.
- The runs are offline: anything needing Tor, I2P, a hardware wallet or mainnet is inferred, and
  marked so.
- Static rules find what they are written to find; the constants scanner and the gate's
  "nothing unaccounted for" rule limit, but don't remove, that risk.

## Reproducing

The tools are Transilvania Quantum's own and are not published; what they produce is. Each
release folder's `findings/` holds every finding the CBOM cites, by file and line in the Bitcoin
Core source or by path in the release, so each piece of evidence can be checked against the
source at the pinned commit and the signed release files.
