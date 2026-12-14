# Bitcoin Core CBOM · plan

A Cryptography Bill of Materials (CBOM) for Bitcoin Core v32.1: every
algorithm, protocol, key and certificate the release uses, where each one
is used, what it protects, which release builds contain it, and who can
change it. It comes with a report for people: what a quantum computer
would break, what is weak already, and who controls each fix.

The CBOM is made with the tools in
[cbom-tools](https://github.com/Transilvania-Quantum/cbom-tools), which built the CBOMs of two earlier
projects. The method is theirs: **tools find, the agent drafts, people
decide.** Detectors write findings; reviewed decision files (YAML) bind the
findings to assets; `build.py` generates the CBOM; `check.py` fails when
anything is unaccounted for; `report.py` writes the report. Nobody edits
the CBOM by hand.

| Phase | Status |
|---|---|
| 0 · Scope, builds and layout | done |
| 1 · Make cbom-tools work for any project | done, except `cbom.py` |
| 2 · Source code and build configuration | done |
| 3 · Release binaries, per build | done |
| 4 · Runtime, on the release binaries | done for 5 of 8 builds |
| 5 · Release signing and supply chain | done |
| 6 · Decisions, CBOMs and the gate | done, for review |
| 7 · The report | done, for review |
| 8 · Lessons, back into cbom-tools | done |

Drafted by the agent on 2026-12-13 and 2026-12-14. The decision files and
the report wait for the maintainer's review.

## 1 · Decisions

Made on 2026-12-13.

- **Target:** Bitcoin Core v32.1, tag `v32.1`, commit
  `f0de87f040621468b956f01f526a43a010310501`, read from a local checkout of
  the Bitcoin Core repository. The tag, the source tarball and every release
  artifact were verified by the maintainer before this plan
  ([v32.1/provenance.md](v32.1/provenance.md)).
- **What the CBOM covers:** what the release ships and what makes it.
  The code compiled into the release binaries (`src/`, with the subtrees
  libsecp256k1, LevelDB, CRC32C, minisketch and libmultiprocess), the
  scripts shipped with it (`share/`), the build and release tooling
  (CMake, `depends/`, `contrib/guix/`, the code-signing scripts), and the
  maintainers' verification tools (`contrib/verify-*`). Tests, benchmarks,
  fuzzers, CI and docs are left out, each with its reason in
  [v32.1/scope.yaml](v32.1/scope.yaml); `test_bitcoin`, which ships, is
  covered as a binary.
- **Builds:** the eight hosts the release is built for with Guix:
  x86_64, aarch64, ARM, RISC-V and POWER Linux, Windows x86_64, and macOS
  x86_64 and arm64. They differ in cryptography: which SHA-256
  implementations are compiled in (SSE4, AVX2, SHA-NI on x86_64; ARMv8 SHA
  on 64-bit ARM; portable code elsewhere), the operating system's random
  source and the hardware random instructions, libsecp256k1's assembly, and
  the code signature (Authenticode on Windows, Apple's on macOS, none on
  Linux). So there is one CBOM for the whole release, which says for each
  asset which builds contain it, and one CBOM per build.
- **Format:** CycloneDX 1.7 JSON, schema-checked, with citations saying who
  supplied each value; a 1.6 copy for CBOMkit.
- **Distribution:** TLP:CLEAR. Everything in the CBOM comes from public
  source and public release files. A security problem found on the way
  goes to the Bitcoin Core project privately first (`SECURITY.md`), and
  stays out of this repository until it is disclosed.
- **Checklist:** the web-app checklist of cbom-tools doesn't fit a node.
  Its most important cryptography, consensus signatures and hashes, has no
  category there. This CBOM answers 15 categories, each with its assets or
  "none, because …" (section 4).

## 2 · How it works

```
detectors (automatic) ─► v32.1/findings/*.json         decisions (YAML, reviewed)
  code      Semgrep rules over src/, scripts, CMake,       inventory.yaml  assets, matchers,
            depends/, guix (C/C++, Python, shell)                          false positives, unused
  binaries  the release archives: symbols from the        checklist.yaml  15 categories answered
            debug archives, imports, strings, signatures    levels.yaml     security levels, cited
  constants crypto constants in every executable           migration.yaml  the report's items
            (independent cross-check)
  runtime   the release binaries run on regtest
  release   tag, SHA256SUMS, builders' signatures,
            Authenticode, Apple code signatures
                 └──────── cbom-tools/build.py (+ CycloneDX Cryptography Registry) ────────┘
                                       │
                v32.1/cbom.cdx.json  (whole release)  +  v32.1/builds/<host>.cdx.json
                          ├─► cbom-tools/check.py   the gate
                          └─► cbom-tools/report.py  v32.1/report.md
```

Each run of the tools is
`python ../cbom-tools/cbom.py --project v32.1 <step>`, from this
repository's root, with cbom-tools checked out beside it.

## 3 · Tools: use or build

| Need | Use or build |
|---|---|
| Crypto in C/C++ | Build: Semgrep rules for Bitcoin Core's crypto API, libsecp256k1's API, OS random and crypto APIs, crypto constants and crypto headers. Regex rules that skip comments: they read every `.c`, `.cpp` and `.h` alike, where Semgrep's C++ parser can stop partway. |
| Crypto in Python and shell scripts | Use the existing rules; add what the scripts need (calling `gpg`). |
| What each build compiles in | Build: the binaries collector reads the symbols in the release's debug archives (Linux and Windows) with LIEF, and the binaries themselves on macOS. |
| An independent cross-check | Build: a scanner for crypto constants (SHA-2, RIPEMD-160, SHA-1, Keccak, ChaCha, AES, SipHash, curve parameters, …) in every executable. Anything it finds that the inventory doesn't explain fails the strict gate. |
| Runtime measurement | Build: the runtime collector runs two regtest nodes from each runnable release build, connects them, and reads what they log and report. |
| Release signatures | Build: the release collector reads the maintainer's verification outputs and the code signatures in the binaries. |
| CBOM assembly, gate, report | Use `build.py`, `check.py`, `report.py`, made project-independent (Phase 1). |

## 4 · The checklist

Each category is answered with its assets or "none, because …":

| Category | The question |
|---|---|
| `consensus-signatures` | Which signature schemes do the consensus rules verify? |
| `consensus-hashing` | Which hashes make transaction and block IDs, Merkle trees, proof of work, script commitments and signature hashes? |
| `key-management` | How are wallet keys made, derived, tweaked, kept in memory and encoded? |
| `signing` | How does the node sign: transactions, PSBTs, messages, MuSig2, external signers? |
| `wallet-encryption` | How are wallet keys encrypted at rest, and how is the passphrase turned into a key? |
| `password-storage` | Where are passwords or their hashes stored (RPC credentials)? |
| `p2p-transport` | What protects connections between nodes? |
| `anonymity-networks` | What cryptography do Tor, I2P, CJDNS and private broadcast rely on? |
| `local-interfaces` | How are RPC, REST, ZMQ and IPC authenticated and protected? |
| `tls` | Where is TLS used, inbound or outbound? |
| `non-consensus-hashing` | Which hashes and checksums serve hash tables, relay, filters, indexes and storage? |
| `randomness` | Where does randomness come from, and how is it mixed? |
| `trust-anchors` | Which hashes and keys are built in and trusted (genesis, assumevalid, assumeutxo, signet)? |
| `supply-chain` | What proves the source and the release are authentic: git, signatures, hashes, reproducible builds, code signing? |
| `third-party` | What cryptography do the bundled libraries and the operating system bring? |

## 5 · Phases

Owners: **agent** (Claude Code) builds and drafts; **maintainer** decides
and reviews.

### Phase 0 · Scope, builds and layout

- [x] Lay the repository out as cbom-tools expects: `v32.1/` holds
      scope.yaml and the decision files; findings are regenerated and not
      committed; the CBOMs and the report are committed.
- [x] Move the provenance record from `method/scope.md` to
      `v32.1/provenance.md`; its plan sections are replaced by this file
      and `v32.1/scope.yaml`.
- [x] Download the debug archives of the six builds that have one, and
      check them against the signed `SHA256SUMS`.

### Phase 1 · Make cbom-tools work for any project

cbom-tools was written inside its first project's repository and assumes
it: the decision files next to the scripts, the code in the parent folder,
13 categories for a web service, AWS. Changes, each tested, with the
existing tests still passing:

- [x] `--project <folder>` for every script: the folder with scope.yaml and
      the decision files. scope.yaml names the source repository and the
      commit it must be at.
- [x] The checklist's categories, the TLP marking and the system's name come
      from scope.yaml.
- [x] Builds: one CBOM for the whole release and one per build, from the
      same inventory; each asset says which builds contain it.
- [x] Regex matchers (`symbol~: ...`), for findings from binaries.
- [x] From the WebGoat review (cbom-tools `docs/cbom-review-2026-12-08.md`):
      catch-all hits stay out of the evidence (counted, not listed); known
      weaknesses become properties of their asset; the bundled libraries
      become library components, linked to the assets they provide.
- [ ] `cbom.py`, which runs a project's steps in order. Not written:
      cbom-tools' README lists the commands, in order.

### Phase 2 · Source code and build configuration

- [x] C/C++ rules with tests: Bitcoin Core's crypto API (hashes, HMAC,
      HKDF, ChaCha20-Poly1305, AES, SipHash, MuHash, keys and signatures,
      BIP32, BIP324, randomness, encodings), libsecp256k1's API, OS random
      and crypto APIs, and catch-alls for crypto headers and constants.
- [x] Build-configuration rules: libsecp256k1's modules and assembly, the
      SHA-256 implementations and their conditions, the dependencies'
      pinned hashes and their crypto-related options (Qt without OpenSSL,
      ZeroMQ without CURVE, Cap'n Proto without OpenSSL), Guix's pins.
- [x] Run the code collector on v32.1.

### Phase 3 · Release binaries, per build

- [x] Binaries collector: for each build and executable, its format and
      architecture, its SHA-256, the libraries it links and the functions
      it imports, the crypto symbols in its debug archive (precise rules and
      a catch-all), and the strings naming crypto implementations.
- [x] Constants scanner over every executable.
- [x] Instruction rules (added): the SHA-256 extensions' encodings show
      which implementations the stripped macOS executables carry.

### Phase 4 · Runtime, on the release binaries

- [x] Run two regtest nodes from each build this machine can run: Windows
      natively, and x86_64, aarch64, ARM and RISC-V Linux in Docker (all
      but x86_64 emulated). POWER (big-endian) and macOS can't run here;
      their CBOMs stay inferred for runtime facts. Ran: x86_64, aarch64,
      ARM and RISC-V Linux, and Windows.
- [x] Measure: the SHA-256 implementation chosen, hardware random sources,
      a BIP324 v2 connection between the nodes, wallet encryption, RPC
      authentication (rpcauth, cookie), message signing, Taproot and MuSig2
      descriptors, block filters and the MuHash UTXO hash. Output: names and
      versions only; every key is throwaway regtest material and isn't kept.

### Phase 5 · Release signing and supply chain

- [x] Release collector: the tag's OpenPGP signature, the builders'
      signatures on `SHA256SUMS`, the hashes, the Authenticode signatures
      and timestamps, and the Apple code signatures, read from the
      maintainer's evidence and from the binaries.

### Phase 6 · Decisions, CBOMs and the gate

- [x] `inventory.yaml`: assets with matchers, false positives and unused
      entries, until no finding is unbound.
- [x] `checklist.yaml`: the 15 categories.
- [x] `levels.yaml`: classical and quantum security levels, each cited
      (NIST SP 800-57, SP 800-186, FIPS 203/204/205, IR 8547; SEC 2 for
      secp256k1).
- [x] `build.py`: `cbom.cdx.json` and `builds/<host>.cdx.json`;
      `check.py --strict` passes.

### Phase 7 · The report

- [x] `migration.yaml` and `report.md`: ranked by exposure: key exchange
      first (traffic recorded today), then signatures (funds and releases),
      then symmetric and hashes; what is weak today regardless of quantum
      computers; differences between builds; what isn't measured and why;
      who supplied each fact; a glossary.

### Phase 8 · Lessons, back into cbom-tools

- [x] Write what this project taught into cbom-tools: `docs/lessons.md`,
      and the READMEs of the new tools.

## 6 · Guardrails

- **The source is read only.** The collectors never change the Bitcoin
  Core checkout; they check it is at the pinned commit.
- **Nothing is sent anywhere.** Detectors run locally or in Docker without
  network; the only downloads are the release's own files, checked against
  the signed `SHA256SUMS`.
- **No key material in any output,** not even regtest keys.
- **Regtest only.** The runtime collector's nodes listen on localhost and
  connect only to each other.
- **Tool versions are pinned,** by digest for Docker images and by version
  for Python packages.

## 7 · Not in this round

- The UTXO exposure analysis (`scripts/utxo-exposure/`): it needs a synced
  mainnet node.
- External review on Delving Bitcoin, and a second reviewer of the
  decision files.
