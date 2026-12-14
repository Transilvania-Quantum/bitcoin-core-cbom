# PQC readiness report

Start with the [summary](summary.md), written by people; this is the detailed report, generated from the CBOM.

Bitcoin Core 32.1. Public: TLP:CLEAR, anyone may share it.

## At a glance

- **56 algorithms.** A quantum computer would break 12, 11 public-key and MuHash3072, which rests on a problem Shor's algorithm solves (NIST category 0); 3 more meet no category already, as classical attacks weaken them; 21 keep a category from 1 to 5; 20 are unrated, as no table rates them.
- **23 items:** 2 need a soft fork, 1 for Bitcoin Core now, 3 for Bitcoin Core later, 4 to watch, 2 someone else's, 7 already safe, 4 for the record.
- **How the 84 assets are known:** 22 measured in action, 5 read from the signed release, 57 inferred from source code, the binaries' symbols, constants and instructions, or build files.
- **8 builds:** 63 assets are in every build, 19 in some only ("Builds" lists them), and 2 concern the source or the release process, in no build.

What to change, most exposed first:

1. **Who can spend a coin: ECDSA and Schnorr signatures in consensus** (need a soft fork). A soft fork adding post-quantum signatures, such as the hash-based SLH-DSA (FIPS 205) or a smaller hash-based scheme, or the lattice-based ML-DSA (FIPS 204), in an output type without a key-path spend; drafts such as BIP 360 take this route. Then a migration in which owners move their coins, and a decision on coins whose keys are exposed and which nobody moves. Until then, the least exposed outputs are those that hide their key behind a hash and are never reused.
2. **What the wallet signs: transactions, PSBTs, MuSig2 and hardware wallets** (need a soft fork). Keys, descriptors, addresses and signing for the new output type, in PSBT and the external signer interface too; then tools to move coins to it, starting with the most exposed.
3. **Public keys the wallet reveals before a coin is spent** (for Bitcoin Core now). Until a post-quantum output type exists: warn before signmessage reveals the key of an address that holds coins, and say in the documentation that an xpub is as sensitive as the coins under it once quantum computers come. Change is harder: it matches the payment's output type on purpose, so that it doesn't stand out on the chain, and a hash-based change output after a Taproot payment would mark which output is the change. Trading that privacy for quantum exposure is for the wallet's developers to weigh, for instance as an option (-changetype already sets it by hand).

## Reading the items

Each item is one use of cryptography: its status, what we know, who can fix it and what to move to. A table follows with the assets of the CBOM it concerns, one row each: the protocol, certificate, key or algorithm, and for an algorithm how strong it is.

- **Classical bits:** how hard it is to break with today's computers: n bits means about 2^n operations. NIST allows 112 and up.
- **Quantum category:** NIST's security category against a quantum computer, 0 to 5. 0 meets none: a quantum computer breaks RSA, elliptic curves and Diffie-Hellman outright, and SHA-1 is weak already. 1, 3 and 5 are as hard as finding an AES-128, AES-192 or AES-256 key; 2 and 4 as finding a SHA-256 or SHA-384 collision.
- **Unrated:** no NIST table rates it, such as bcrypt or a random generator; `levels.yaml` says why.
- **NIST's dates:** for an algorithm NIST is retiring, when it becomes deprecated and when disallowed (NIST IR 8547; for SHA-1, NIST's announcement of 2022).
- **How we know:** measured, when a tool saw it at work; observed, when the signed release reports it; inferred, from source code, the binaries' symbols, constants and instructions, or build files alone, and "What isn't measured" says why. Then how many places in the CBOM's evidence show it.
- **Builds:** the builds that have it: all, the ones named, or none when it concerns the source or the release process alone.

Rows without levels are protocols, certificates and keys: their strength is their algorithms', listed in the same or another item. Terms are explained at the end.

## Key exchange, which traffic recorded today exposes

### 1. Encrypted connections between nodes (BIP324)

*Later: Bitcoin Core can change it, not urgent.*

The v2 transport is on by default: two nodes agree on keys with an ECDH over secp256k1, each public key ElligatorSwift-encoded so the handshake looks like random bytes, derive them with HKDF-SHA256, and encrypt every message with ChaCha20-Poly1305 and every length with ChaCha20, rekeying every 224 messages. Regtest nodes of all five builds that ran chose it and got a 32-byte session id. Shor's algorithm recovers a session's keys from the two public keys in the handshake, so anyone who records traffic today can decrypt it once a quantum computer exists. What that reveals is limited: transactions and blocks become public anyway, but which node sent a transaction first, and when, can point to its owner. BIP324 never authenticated peers, so an active attacker can already read the traffic; it protects against passive observers, and those are what a recording is.

**Who can fix it:** Bitcoin Core's developers, with a BIP that changes or replaces BIP324. It needs no soft fork: both ends negotiate the transport, and v1 and v2 already coexist.

**Move to:** A hybrid key exchange: ML-KEM-768 (FIPS 203) beside the current ECDH, both feeding HKDF, as TLS's X25519MLKEM768 does; ChaCha20-Poly1305 stays. The open questions are the handshake's size (an ML-KEM-768 public key is 1184 bytes and its ciphertext 1088, against 64 bytes per side now) and keeping it indistinguishable from random bytes, which ML-KEM's encodings aren't as they stand.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `bip324-transport` | BIP324 v2 P2P transport |  |  |  | measured, 261 pieces of evidence | all |
| `ellswift-ecdh` | ECDH-secp256k1 | 128 | 0 | deprecated after 2030, disallowed after 2035 | inferred, 100 pieces of evidence | all |
| `hkdf-sha256` | HKDF-SHA-256 | 256 | 5 |  | inferred, 35 pieces of evidence | all |
| `chacha20-poly1305` | ChaCha20-Poly1305 | 256 | 5 |  | inferred, 102 pieces of evidence | all |
| `chacha20` | ChaCha20 | 256 | 5 |  | inferred, 279 pieces of evidence | all |

### 2. Connections over Tor, and the node's onion service

*Someone else's to change.*

With -listenonion, the node asks Tor's control port for a v3 onion service and stores the Ed25519 key Tor generates; its onion address is that public key, with a SHA3-256 checksum. It authenticates to the control port with SAFECOOKIE (HMAC-SHA256) or a password. Tor's circuits agree on keys with x25519, which a quantum computer breaks, so recorded Tor traffic is exposed as BIP324's is; and since the address is the public key, a quantum computer can recover the private key and impersonate the onion service. No Tor router ran for this CBOM.

**Who can fix it:** The Tor Project, for circuits and onion services. Bitcoin Core only chooses the service's key type, and has no post-quantum one to choose.

**Move to:** Whatever post-quantum handshakes and onion service keys Tor adopts; then Bitcoin Core asks for the new key type. Over Tor, BIP324 still runs inside the circuit, so a hybrid BIP324 would protect peer traffic there too.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `tor-onion-service` | Tor onion service v3 |  |  |  | inferred, 104 pieces of evidence | all |
| `onion-service-key` | Tor onion service key |  |  |  | inferred, 33 pieces of evidence | all |
| `sha3-256` | SHA3-256 | 128 | 2 |  | inferred, 132 pieces of evidence | all |
| `tor-control-auth` | HMAC-SHA-256 | 256 | 5 |  | inferred, 182 pieces of evidence | all |

### 3. Connections over I2P

*Someone else's to change.*

With -i2psam, the node opens sessions through the router's SAM v3.1 bridge and keeps a persistent destination, whose signing key it asks for as type 7, EdDSA-SHA512-Ed25519. The router's transports agree on keys with X25519. Both fall to a quantum computer: recorded traffic can be decrypted later, and a destination impersonated. No I2P router ran for this CBOM. Private broadcast (-privatebroadcast, experimental and off by default) sends transactions given to sendrawtransaction over short-lived Tor or I2P connections, with a fresh transient I2P session for each; it adds no cryptography, so it is exactly as exposed as the Tor and I2P connections it uses. CJDNS connections are encrypted by the cjdns router, with Curve25519 keys, and are exposed the same way.

**Who can fix it:** The I2P project, for its transports and destination types; Bitcoin Core chooses the destination's signature type. The cjdns project, for CJDNS.

**Move to:** Post-quantum transports and a post-quantum destination type when I2P offers them; then Bitcoin Core asks for that type.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `i2p-sam-session` | I2P SAM v3.1 session |  |  |  | inferred, 106 pieces of evidence | all |
| `i2p-destination-key` | I2P destination key |  |  |  | inferred, 38 pieces of evidence | all |

## Signatures and public keys, which coins on the chain expose for as long as they sit there

### 4. Who can spend a coin: ECDSA and Schnorr signatures in consensus

*Needs a soft fork: a change to the consensus rules, which the network has to adopt.*

Every spend proves ownership with an ECDSA signature (legacy and SegWit v0 outputs) or a BIP340 Schnorr signature (Taproot), both over secp256k1 and verified with libsecp256k1; regtest nodes of five builds verified both. Shor's algorithm recovers a private key from its public key, and many public keys are on the chain: in pay-to-public-key outputs from Bitcoin's first years, in every Taproot output, and in every output at an address already spent from. Those coins can be taken at any time once a quantum computer exists. Coins behind a hash (P2PKH, P2WPKH, P2SH, P2WSH) reveal their key only when spent, and are then exposed for the minutes or hours until the spend confirms.

**Who can fix it:** The Bitcoin network, by soft fork: developers propose and implement it, miners and nodes enforce it, and owners have to move their coins. No release of Bitcoin Core can do it alone.

**Move to:** A soft fork adding post-quantum signatures, such as the hash-based SLH-DSA (FIPS 205) or a smaller hash-based scheme, or the lattice-based ML-DSA (FIPS 204), in an output type without a key-path spend; drafts such as BIP 360 take this route. Then a migration in which owners move their coins, and a decision on coins whose keys are exposed and which nobody moves. Until then, the least exposed outputs are those that hide their key behind a hash and are never reused.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `ecdsa-verify` | ECDSA-secp256k1 | 128 | 0 | deprecated after 2030, disallowed after 2035 | measured, 155 pieces of evidence | all |
| `schnorr-verify` | BIP340 Schnorr (secp256k1) | 128 | 0 | deprecated after 2030, disallowed after 2035 | measured, 163 pieces of evidence | all |
| `secp256k1-public-keys` | secp256k1 public keys |  |  |  | inferred, 136 pieces of evidence | all |

### 5. What the wallet signs: transactions, PSBTs, MuSig2 and hardware wallets

*Needs a soft fork: a change to the consensus rules, which the network has to adopt.*

The wallet signs with ECDSA (RFC 6979 nonces with extra entropy, low-R grinding) and BIP340 Schnorr (fresh auxiliary randomness), and takes part in MuSig2; it exchanges partially signed transactions as PSBT version 2, and with -signer leaves signing to an external program such as HWI and a hardware wallet. The runs signed a P2WPKH spend with ECDSA and a Taproot key-path spend with Schnorr, and accepted a MuSig2 descriptor. The wallet can sign only what consensus verifies, so it follows the soft fork.

**Who can fix it:** Bitcoin Core's developers once a soft fork is defined, and the makers of hardware wallets for theirs.

**Move to:** Keys, descriptors, addresses and signing for the new output type, in PSBT and the external signer interface too; then tools to move coins to it, starting with the most exposed.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `ecdsa-sign` | ECDSA-secp256k1 | 128 | 0 | deprecated after 2030, disallowed after 2035 | measured, 101 pieces of evidence | all |
| `schnorr-sign` | BIP340 Schnorr (secp256k1) | 128 | 0 | deprecated after 2030, disallowed after 2035 | measured, 203 pieces of evidence | all |
| `musig2` | MuSig2 | 128 | 0 | deprecated after 2030, disallowed after 2035 | measured, 386 pieces of evidence | all |
| `psbt` | PSBT |  |  |  | measured, 11 pieces of evidence | all |
| `external-signer` | External signer (HWI) |  |  |  | inferred, 34 pieces of evidence | all |
| `secp256k1-private-keys` | secp256k1 private keys |  |  |  | inferred, 469 pieces of evidence | all |

### 6. Public keys the wallet reveals before a coin is spent

*To do: Bitcoin Core can change it in a release.*

New receiving addresses are P2WPKH by default (-addresstype=bech32), which hides the key behind HASH160 until the coin is spent. But change follows the payment: paying a Taproot address puts the change in a Taproot output, whose key is in the output itself. Signing a message with an address (signmessage) gives a 65-byte recoverable signature, from which anyone gets the public key, so the coins at that address become exposed. And an extended public key (xpub), as given to watch-only wallets and coordinators, reveals the public key of every address derived from it without hardening; with a quantum computer, one xpub gives every key below it.

**Who can fix it:** Bitcoin Core's developers, in the wallet.

**Move to:** Until a post-quantum output type exists: warn before signmessage reveals the key of an address that holds coins, and say in the documentation that an xpub is as sensitive as the coins under it once quantum computers come. Change is harder: it matches the payment's output type on purpose, so that it doesn't stand out on the chain, and a hash-based change output after a Taproot payment would mark which output is the change. Trading that privacy for quantum exposure is for the wallet's developers to weigh, for instance as an option (-changetype already sets it by hand).

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `secp256k1-public-keys` | secp256k1 public keys |  |  |  | inferred, 136 pieces of evidence | all |
| `message-signing` | ECDSA-secp256k1 | 128 | 0 | deprecated after 2030, disallowed after 2035 | measured, 211 pieces of evidence | all |
| `bip32-derivation` | HMAC-SHA-512 | 256 | 5 |  | inferred, 294 pieces of evidence | all |

### 7. The default signet's block signers

*Later: Bitcoin Core can change it, not urgent.*

Blocks on the default signet, a test network, must carry a signature that satisfies a built-in 1-of-2 multisig script of two secp256k1 public keys. A quantum computer could recover either private key from the script and mine that network. Test coins only.

**Who can fix it:** Bitcoin Core's developers, and whoever runs the default signet.

**Move to:** A signet challenge with post-quantum signatures once consensus has them; a signet's challenge is just a script, so it can change with the rules it uses.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `signet-challenge` | Default signet challenge |  |  |  | inferred, 1 piece of evidence | all |

### 8. Signatures on the release and on the source

*To watch: nothing to change until a supplier or upstream project offers it.*

Eight builders signed SHA256SUMS, which lists all 28 release files, with OpenPGP v4 RSA keys of 3072 and 4096 bits, and the tag and its commit carry RSA-4096 signatures. All eight signatures verified, and so did the tag's, made with a key that contrib/verify-commits/trusted-keys lists (provenance.md). With a quantum computer, anyone could forge signatures that look like the builders' or the maintainers', so users checking the signatures would accept a malicious release. That needs the quantum computer when the forgery is made, not today.

**Who can fix it:** Each builder and maintainer, for their own key, and the OpenPGP tools they use.

**Move to:** Post-quantum OpenPGP keys (the IETF's OpenPGP post-quantum work pairs ML-DSA with Ed25519) once GnuPG and the other tools sign and verify with them; guix.sigs and the verification scripts then accept those keys. Until then, the reproducible Guix builds let anyone rebuild and compare hashes without trusting a signature.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `release-pgp-signatures` | RSA-PKCS1-1.5-SHA256 (RSA-4096 and RSA-3072 keys) | 128 | 0 | deprecated after 2030, disallowed after 2035 | observed, 14 pieces of evidence | all |
| `builder-pgp-keys` | Builders' PGP keys |  |  |  | observed, 8 pieces of evidence | all |
| `commit-signatures` | RSA-PKCS1-1.5-SHA256-4096 | 128 | 0 | deprecated after 2030, disallowed after 2035 | observed, 14 pieces of evidence | none |
| `maintainer-pgp-keys` | Maintainers' PGP keys |  |  |  | inferred, 7 pieces of evidence | none |

### 9. Windows code signing

*To watch: nothing to change until a supplier or upstream project offers it.*

The installer and every executable in the release's zip archive carry an Authenticode signature: a SHA-256 digest signed with RSA-4096 by Bitcoin Core Code Signing LLC's certificate, which DigiCert's G4 code-signing CA issued under DigiCert Trusted Root G4, and a timestamp, a countersignature through Sectigo's RSA-4096 chain. Whether the executables packed inside the installer are signed as well is still to check (provenance.md). A quantum computer could forge such signatures, and Windows would accept them for as long as it trusts RSA.

**Who can fix it:** Microsoft, for what Windows verifies; DigiCert and Sectigo, for the certificates they issue.

**Move to:** Post-quantum code-signing certificates (ML-DSA) once Windows verifies them in Authenticode and the CAs issue them; the project then gets one, as it renews its certificate today.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `authenticode-signature` | RSA-PKCS1-1.5-SHA256-4096 | 128 | 0 | deprecated after 2030, disallowed after 2035 | inferred, 20 pieces of evidence | x86_64-w64-mingw32 |
| `cert-bitcoin-core-llc` | Bitcoin Core Code Signing LLC |  |  |  | inferred, 9 pieces of evidence | x86_64-w64-mingw32 |
| `cert-digicert-g4-cs-ca` | DigiCert Trusted G4 Code Signing RSA4096 SHA384 2021 CA1 |  |  |  | inferred, 9 pieces of evidence | x86_64-w64-mingw32 |
| `cert-digicert-g4-root` | DigiCert Trusted Root G4 |  |  |  | inferred, 9 pieces of evidence | x86_64-w64-mingw32 |
| `cert-sectigo-timestamping` | Sectigo Public Time Stamping chain |  |  |  | inferred, 27 pieces of evidence | x86_64-w64-mingw32 |
| `win-codesign-cert-file` | contrib/windeploy/win-codesign.cert |  |  |  | inferred, 3 pieces of evidence | x86_64-w64-mingw32 |

### 10. macOS code signing

*To watch: nothing to change until a supplier or upstream project offers it.*

The macOS executables carry Apple code signatures: SHA-256 code directories, signed with the Bitcoin Core Code Signing Association's Developer ID certificate, an RSA-2048 key, under Apple's Developer ID CA and Apple Root CA, with Apple's timestamps. RSA-2048 gives 112 bits, which NIST deprecates after 2030; a quantum computer breaks it outright.

**Who can fix it:** Apple, which issues Developer ID certificates and decides what macOS verifies.

**Move to:** Post-quantum Developer ID certificates when Apple offers them, and before that a larger RSA key if Apple allows one.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `apple-code-signature` | RSA-PKCS1-1.5-SHA256-2048 | 112 | 0 | deprecated after 2030, disallowed after 2035 | inferred, 79 pieces of evidence | x86_64-apple-darwin, arm64-apple-darwin |
| `cert-apple-developer-id` | Developer ID Application: Bitcoin Core Code Signing Association (YZC7WH3MRU) |  |  |  | inferred, 20 pieces of evidence | x86_64-apple-darwin, arm64-apple-darwin |
| `cert-apple-developer-id-ca` | Developer ID Certification Authority |  |  |  | inferred, 20 pieces of evidence | x86_64-apple-darwin, arm64-apple-darwin |
| `cert-apple-root` | Apple Root CA |  |  |  | inferred, 20 pieces of evidence | x86_64-apple-darwin, arm64-apple-darwin |
| `cert-apple-timestamping` | Apple Timestamp Certification Authority |  |  |  | inferred, 40 pieces of evidence | x86_64-apple-darwin, arm64-apple-darwin |

## Hashes, symmetric keys, passwords and random numbers, which Grover's algorithm at most weakens

### 11. MuHash, the UTXO set's rolling hash

*Later: Bitcoin Core can change it, not urgent.*

gettxoutsetinfo's muhash and the coinstats index summarize the UTXO set with MuHash3072, a product modulo a 3072-bit prime, whose collision resistance rests on the discrete logarithm problem in that group, which Shor's algorithm solves. Consensus doesn't use it, and assumeutxo checks its snapshots with SHA-256 (hash_serialized_3); the runs computed both.

**Who can fix it:** Bitcoin Core's developers.

**Move to:** Keep MuHash out of anything that has to resist forgery; if a rolling UTXO set hash ever must, use a construction that rests on hashes or lattices instead.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `muhash3072` | MuHash3072 | 128 | 0 |  | measured, 129 pieces of evidence | all |

### 12. Git's SHA-1 object ids

*To watch: nothing to change until a supplier or upstream project offers it.*

The repository uses git's SHA-1 object format: commits, trees and the tag name each other by SHA-1, and Guix and some dependencies are pinned by git commit. SHA-1 collisions are practical, though git detects the known attack; the release's tag and commit carry a Tree-SHA512 line and signatures, which pin the source with SHA-512.

**Who can fix it:** The project, and its git hosting, which would have to support git's SHA-256 object format.

**Move to:** Git's SHA-256 object format when the hosting and tools support it; until then, the Tree-SHA512 lines.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `git-sha1` | SHA-1 | 63 | 0 | retired by the end of 2030 | observed, 6 pieces of evidence | all |

### 13. SHA-256 in consensus, ids, Merkle trees, proof of work and Taproot

*Already safe.*

Block and transaction ids, signature hashes, Merkle roots, proof of work and Taproot's tagged hashes are SHA-256, single or double, as are the block hashes and UTXO set hashes built into the release (assumevalid, assumeutxo). Each build has the portable code, and the x86_64 and 64-bit ARM builds have CPU-specific code that the node picks at start: the runs chose SHA-NI on x86_64 and the ARMv8 SHA-2 instructions on aarch64 (under QEMU, which offers them), and the portable code on 32-bit ARM and RISC-V, whose builds have no other. Grover's algorithm searches a preimage in about 2^128 steps instead of 2^256, and collisions stay at about 2^128; proof of work would see at most a quadratic speed-up from quantum mining, against ASICs.

**Who can fix it:** Nobody needs to change it.

**Move to:** Nothing to change.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `sha256` | SHA-256 | 128 | 2 |  | measured, 344 pieces of evidence | all |
| `sha256-x86-sse4` | SHA-256 | 128 | 2 |  | inferred, 42 pieces of evidence | x86_64-linux-gnu, x86_64-w64-mingw32, x86_64-apple-darwin |
| `sha256-x86-avx2` | SHA-256 | 128 | 2 |  | inferred, 22 pieces of evidence | x86_64-linux-gnu, x86_64-w64-mingw32, x86_64-apple-darwin |
| `sha256-x86-shani` | SHA-256 | 128 | 2 |  | measured, 70 pieces of evidence | x86_64-linux-gnu, x86_64-w64-mingw32, x86_64-apple-darwin |
| `sha256-arm-shani` | SHA-256 | 128 | 2 |  | measured, 45 pieces of evidence | aarch64-linux-gnu, arm64-apple-darwin |
| `sha256d` | SHA-256 | 128 | 2 |  | measured, 111 pieces of evidence | all |
| `proof-of-work` | SHA-256 | unrated | unrated |  | inferred, 78 pieces of evidence | all |
| `merkle-root` | SHA-256 | 128 | 2 |  | inferred, 215 pieces of evidence | all |
| `taproot-tagged-hashes` | SHA-256 | 128 | 2 |  | inferred, 393 pieces of evidence | all |
| `chain-anchor-hashes` | Built-in block hashes |  |  |  | inferred, 11 pieces of evidence | all |
| `assumeutxo-hashes` | assumeutxo snapshot hashes |  |  |  | inferred, 17 pieces of evidence | all |

### 14. Keyed hashes, filters and checksums inside the node

*Already safe.*

SipHash with random salts keys the hash tables, compact block ids and the UTXO cache; salted SHA-256 keys the signature cache and places addresses in the address manager's buckets; BIP158 block filters use SipHash, BIP37 Bloom filters MurmurHash3; LevelDB checksums its blocks with CRC-32C; and the block files and chainstate are XORed with a random key so antivirus software doesn't flag them. These resist denial of service or catch corruption; a quantum computer changes none of that. The fixed seed addresses carry no cryptography: the node checks what peers say against the chain.

**Who can fix it:** Nobody needs to change it.

**Move to:** Nothing to change.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `siphash-2-4` | SipHash-2-4 | unrated | unrated |  | inferred, 403 pieces of evidence | all |
| `siphash-1-3-uj` | SipHash-1-3 | unrated | unrated |  | inferred, 72 pieces of evidence | all |
| `signature-cache-hash` | SHA-256 | 128 | 2 |  | inferred, 9 pieces of evidence | all |
| `addrman-bucketing` | SHA-256 | 128 | 2 |  | inferred, 10 pieces of evidence | all |
| `block-filter-gcs` | SipHash-2-4 | unrated | unrated |  | measured, 61 pieces of evidence | all |
| `murmurhash3` | MurmurHash3 | unrated | unrated |  | inferred, 121 pieces of evidence | all |
| `crc32c` | CRC-32C | unrated | unrated |  | inferred, 42 pieces of evidence | all |
| `obfuscation-key` | XOR obfuscation | unrated | unrated |  | inferred, 53 pieces of evidence | all |
| `seed-addresses` | Fixed seed addresses |  |  |  | inferred, 24 pieces of evidence | all |

### 15. Wallet encryption

*Already safe.*

An encrypted wallet keeps each private key under AES-256-CBC with a random 256-bit master key, which is itself encrypted under a key derived from the passphrase by iterated SHA-512 with an 8-byte salt, calibrated to about 100 ms and at least 25000 rounds. The runs encrypted a wallet, unlocked it and refused a wrong passphrase; the round counts they measured are under "Builds". AES-256 keeps 128 bits against Grover's algorithm. The weak point is the passphrase: the derivation isn't memory-hard, so guesses parallelize well, with or without a quantum computer.

**Who can fix it:** Users, who choose the passphrase.

**Move to:** Nothing for quantum computers. A memory-hard derivation such as Argon2id would make weak passphrases costlier to guess.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `wallet-aes` | AES-256-CBC | 256 | 5 |  | measured, 358 pieces of evidence | all |
| `wallet-master-key` | Wallet master key |  |  |  | measured, 120 pieces of evidence | all |
| `wallet-passphrase-kdf` | SHA-512 iterated (EVP_BytesToKey) | unrated | unrated |  | measured, 10 pieces of evidence | all |

### 16. RPC passwords and the cookie file

*Already safe.*

The RPC interface accepts the cookie file's 32 random bytes, made at each start, or rpcauth lines, which store HMAC-SHA256 of the password under a 16-byte salt and compare in constant time; the runs logged in with both and were refused with a wrong password. Grover's algorithm at most halves the strength of a random password; a short chosen one is weak either way, since one HMAC per guess is cheap.

**Who can fix it:** Users and operators, who choose the passwords and protect the files.

**Move to:** Nothing to change; random passwords, as share/rpcauth/rpcauth.py makes.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `rpc-cookie` | RPC cookie |  |  |  | measured, 136 pieces of evidence | all |
| `rpcauth-hmac` | HMAC-SHA-256 | 256 | 5 |  | measured, 58 pieces of evidence | all |

### 17. Key derivation, encoding and erasure

*Already safe.*

BIP32 derives keys with HMAC-SHA512, Base58Check encodes keys and addresses with a SHA-256d checksum, and memory_cleanse wipes key material from memory. Grover's algorithm doesn't threaten these; the keys they handle are what the signature items cover.

**Who can fix it:** Nobody needs to change it.

**Move to:** Nothing to change.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `bip32-derivation` | HMAC-SHA-512 | 256 | 5 |  | inferred, 294 pieces of evidence | all |
| `base58check` | SHA-256 | unrated | unrated |  | inferred, 62 pieces of evidence | all |
| `memory-cleanse` | memory_cleanse | unrated | unrated |  | inferred, 91 pieces of evidence | all |

### 18. Random numbers

*Already safe.*

Keys and nonces come from Bitcoin Core's own generator, which mixes the operating system's generator, RDSEED and RDRAND on x86_64 (the runs logged both there and neither elsewhere) and other events into a SHA-512 pool. ChaCha20 (FastRandomContext) and xoshiro256++ serve where unpredictability matters less. Third parties have their own: the Windows C runtime seeds its stack canary from CryptGenRandom, Qt's QRandomGenerator serves the GUI, and SQLite makes temporary names. A quantum computer doesn't predict a well-seeded generator.

**Who can fix it:** Nobody needs to change it.

**Move to:** Nothing to change.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `rng-strong` | Bitcoin Core RNG | unrated | unrated |  | measured, 593 pieces of evidence | all |
| `sha512` | SHA-512 | 256 | 4 |  | inferred, 158 pieces of evidence | all |
| `os-entropy` | OS random number generator | unrated | unrated |  | inferred, 174 pieces of evidence | all |
| `hardware-rng` | RDRAND/RDSEED | unrated | unrated |  | measured, 64 pieces of evidence | x86_64-linux-gnu, x86_64-w64-mingw32, x86_64-apple-darwin |
| `fast-random` | FastRandomContext (ChaCha20) | unrated | unrated |  | inferred, 156 pieces of evidence | all |
| `insecure-random` | xoshiro256++ | unrated | unrated |  | inferred, 6 pieces of evidence | all |
| `stack-canary-seed` | CryptGenRandom | unrated | unrated |  | inferred, 42 pieces of evidence | x86_64-w64-mingw32 |
| `qt-random` | QRandomGenerator | unrated | unrated |  | inferred, 23 pieces of evidence | all |
| `sqlite-randomness` | SQLite PRNG | unrated | unrated |  | inferred, 68 pieces of evidence | all |

### 19. Hashes that pin the release and its sources

*Already safe.*

SHA256SUMS lists the SHA-256 of every release file, and each dependency the depends system builds is pinned by SHA-256 before it is unpacked. Every file of the release matched.

**Who can fix it:** Nobody needs to change it.

**Move to:** Nothing to change.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `release-sha256sums` | SHA-256 | 128 | 2 |  | observed, 85 pieces of evidence | all |
| `depends-source-hashes` | SHA-256 | 128 | 2 |  | inferred, 55 pieces of evidence | all |

### 20. RIPEMD-160 in addresses, and OP_SHA1

*For the record: nothing a quantum computer changes.*

P2PKH, P2WPKH and P2SH addresses are HASH160, RIPEMD-160 of SHA-256: 160 bits, so 80 bits against collisions, which matters when several parties build one script, as a P2SH or P2WSH-in-P2SH multisig. SHA-1 is in consensus only as the opcode OP_SHA1, and its collisions are practical. Neither has a NIST quantum category, for classical reasons; Grover's algorithm would still need about 2^80 steps for a HASH160 preimage.

**Who can fix it:** Consensus, which keeps both for the outputs that use them; users choose their output types.

**Move to:** Nothing in consensus. Scripts shared by several parties use P2WSH or Taproot, which commit with 256-bit hashes, and no script relies on OP_SHA1 for collision resistance.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `ripemd160` | RIPEMD-160 | 80 | 0 |  | inferred, 166 pieces of evidence | all |
| `sha1` | SHA-1 | 63 | 0 | retired by the end of 2030 | inferred, 113 pieces of evidence | all |

## Other findings, not about quantum computers

### 21. Plaintext v1 connections

*For the record: nothing a quantum computer changes.*

With peers that don't offer v2, and with -v2transport=0, the node speaks the original unencrypted protocol: anyone on the path can read and change the traffic and see which transactions a node relays first. A run with v2 switched off confirmed it.

**Who can fix it:** Bitcoin Core's developers, who keep v1 for older peers.

**Move to:** Nothing for quantum computers; v1 fades as peers upgrade.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `v1-transport` | Bitcoin P2P v1 transport |  |  |  | measured, 5 pieces of evidence | all |

### 22. Local checks: ZMQ notifications and the installer's checksum

*For the record: nothing a quantum computer changes.*

ZMQ notifications use ZeroMQ's NULL mechanism, with no authentication or encryption, so they belong on localhost or a trusted network. The Windows installer checks itself with CRC-32, which catches corruption, not tampering; the Authenticode signature covers that.

**Who can fix it:** Operators, for where they bind ZMQ.

**Move to:** Nothing for quantum computers.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `zmq-null` | ZMTP NULL mechanism |  |  |  | inferred, 28 pieces of evidence | all |
| `nsis-crc32` | CRC-32 | unrated | unrated |  | inferred, 1 piece of evidence | x86_64-w64-mingw32 |

### 23. Qt's own hashes in the Windows GUI

*For the record: nothing a quantum computer changes.*

The Windows GUI contains Qt's QCryptographicHash, with MD4, MD5, SHA-2 and BLAKE2 among others, which Qt uses internally for caches and file names. Bitcoin Core's own code doesn't call it.

**Who can fix it:** The Qt project.

**Move to:** Nothing to change.

The CBOM's assets for it:

| Asset | What | Classical bits | Quantum category | NIST's dates | How we know | Builds |
|---|---|---|---|---|---|---|
| `qt-cryptographic-hash` | QCryptographicHash | unrated | unrated |  | inferred, 2 pieces of evidence | x86_64-w64-mingw32 |

## Builds

The CBOM describes 8 builds, and each has a CBOM of its own in `builds/<host>.cdx.json`. The same source builds them all, so most of the cryptography is in every build. These assets are in some only: ● marks a build that has the asset and whose own binaries or runs show it, ○ one that has it though they don't.

| Asset | What | Items | x86_64-linux-gnu | aarch64-linux-gnu | arm-linux-gnueabihf | riscv64-linux-gnu | powerpc64-linux-gnu | x86_64-w64-mingw32 | x86_64-apple-darwin | arm64-apple-darwin |
|---|---|---|---|---|---|---|---|---|---|---|
| `sha256-x86-sse4` | SHA-256 | 13 | ● |  |  |  |  | ● | ○ |  |
| `sha256-x86-avx2` | SHA-256 | 13 | ● |  |  |  |  | ● | ○ |  |
| `sha256-x86-shani` | SHA-256 | 13 | ● |  |  |  |  | ● | ● |  |
| `sha256-arm-shani` | SHA-256 | 13 |  | ● |  |  |  |  |  | ● |
| `hardware-rng` | RDRAND/RDSEED | 18 | ● |  |  |  |  | ● | ● |  |
| `stack-canary-seed` | CryptGenRandom | 18 |  |  |  |  |  | ● |  |  |
| `win-codesign-cert-file` | contrib/windeploy/win-codesign.cert | 9 |  |  |  |  |  | ○ |  |  |
| `cert-bitcoin-core-llc` | Bitcoin Core Code Signing LLC | 9 |  |  |  |  |  | ● |  |  |
| `cert-digicert-g4-cs-ca` | DigiCert Trusted G4 Code Signing RSA4096 SHA384 2021 CA1 | 9 |  |  |  |  |  | ● |  |  |
| `cert-digicert-g4-root` | DigiCert Trusted Root G4 | 9 |  |  |  |  |  | ● |  |  |
| `cert-sectigo-timestamping` | Sectigo Public Time Stamping chain | 9 |  |  |  |  |  | ● |  |  |
| `cert-apple-developer-id` | Developer ID Application: Bitcoin Core Code Signing Association (YZC7WH3MRU) | 10 |  |  |  |  |  |  | ● | ● |
| `cert-apple-developer-id-ca` | Developer ID Certification Authority | 10 |  |  |  |  |  |  | ● | ● |
| `cert-apple-root` | Apple Root CA | 10 |  |  |  |  |  |  | ● | ● |
| `cert-apple-timestamping` | Apple Timestamp Certification Authority | 10 |  |  |  |  |  |  | ● | ● |
| `authenticode-signature` | RSA-PKCS1-1.5-SHA256-4096 | 9 |  |  |  |  |  | ● |  |  |
| `apple-code-signature` | RSA-PKCS1-1.5-SHA256-2048 | 10 |  |  |  |  |  |  | ● | ● |
| `nsis-crc32` | CRC-32 | 22 |  |  |  |  |  | ○ |  |  |
| `qt-cryptographic-hash` | QCryptographicHash | 23 |  |  |  |  |  | ● |  |  |

In no build, as they concern the source or the release process alone: `maintainer-pgp-keys` (Maintainers' PGP keys), `commit-signatures` (RSA-PKCS1-1.5-SHA256-4096).

What each build's CBOM holds, and how much of it the build's own binaries or runs show; the rest rests on the source, the same for every build.

| Build | Assets | Shown by its binaries or runs | Run |
|---|---|---|---|
| x86_64-linux-gnu | 67 | 56 | yes |
| aarch64-linux-gnu | 64 | 53 | yes |
| arm-linux-gnueabihf | 63 | 53 | yes |
| riscv64-linux-gnu | 63 | 52 | yes |
| powerpc64-linux-gnu | 63 | 49 | no: no emulator for big-endian POWER here |
| x86_64-w64-mingw32 | 76 | 62 | yes |
| x86_64-apple-darwin | 72 | 25 | no: no macOS host |
| arm64-apple-darwin | 69 | 26 | no: no macOS host |

What the runs measured, build by build:

| Build | Runner | Version | SHA-256 code chosen | CPU entropy sources | Wallet key derivation rounds |
|---|---|---|---|---|---|
| x86_64-linux-gnu | docker linux/amd64 | v32.1.0 | x86_shani(1way;2way) | RdSeed and RdRand | 189511 |
| aarch64-linux-gnu | docker linux/arm64 (emulated) | v32.1.0 | arm_shani(1way;2way) | none | 78603 |
| arm-linux-gnueabihf | docker linux/arm/v7 (emulated) | v32.1.0 | standard | none | 28719 |
| riscv64-linux-gnu | docker linux/riscv64 (emulated) | v32.1.0 | standard | none | 25000 |
| x86_64-w64-mingw32 | native Windows 11 | v32.1.0 | x86_shani(1way;2way) | RdSeed and RdRand | 172917 |

The containers ran `debian:trixie-slim@sha256:8aa5a7bf5a1955bddbe7d74fcdd0b91ab30e74362a8b73af672b0481b35b44a0`.

## Libraries

The libraries in the builds, and the assets of the CBOM each provides.

| Library | Version | Builds | Provides |
|---|---|---|---|
| libsecp256k1 | 0.8.1 | all | `ecdsa-verify`, `schnorr-verify`, `ecdsa-sign`, `schnorr-sign`, `musig2`, `message-signing`, `ellswift-ecdh`, `secp256k1-private-keys`, `secp256k1-public-keys` |
| ctaes |  | all | `wallet-aes` |
| LevelDB | 1.22 | all | `crc32c` |
| crc32c | 1.1.0 | all | `crc32c` |
| minisketch | 0.0.1 | all | none in use |
| Qt | 6.8.4 | all | `qt-random`, `qt-cryptographic-hash` |
| ZeroMQ | 4.3.5 | all | `zmq-null` |
| Cap'n Proto | 1.5.0 | x86_64-linux-gnu, aarch64-linux-gnu, arm-linux-gnueabihf, riscv64-linux-gnu, powerpc64-linux-gnu, x86_64-apple-darwin, arm64-apple-darwin | none in use |
| SQLite | 3.50.4 | all | `sqlite-randomness` |
| GCC runtime (libssp, libstdc++, MinGW-w64 CRT) |  | x86_64-w64-mingw32 | `stack-canary-seed` |

## Weaknesses

What the inventory records that each asset doesn't protect against, with the weakness's CWE:

- **`merkle-root`**, SHA-256 (item 13): The tree duplicates the last hash on an odd level, so two different lists of transactions can have the same root (CVE-2012-2459). Validation detects the mutation and doesn't mark such a block invalid for good. (CWE-345)
- **`ripemd160`**, RIPEMD-160 (item 20): 160 bits give 80-bit collision resistance. Where several parties build one P2SH script together, including P2SH-wrapped SegWit, one of them can search for a collision with about 2^80 work; P2WSH and P2TR commit with 256-bit hashes instead. (CWE-328)
- **`sha1`**, SHA-1 (item 20): SHA-1 collisions are practical (SHAttered, 2017). A script that relies on OP_SHA1 for collision resistance can be defeated; the opcode stays for consensus compatibility. (CWE-328)
- **`muhash3072`**, MuHash3072 (item 11): MuHash's collision resistance rests on the discrete logarithm problem in its multiplicative group, which Shor's algorithm solves. It is used for statistics and an index, not consensus. (CWE-327)
- **`murmurhash3`**, MurmurHash3 (item 14): BIP37 filters leak which addresses a client watches, and a peer can make a node do costly filtering; serving them is off by default (-peerbloomfilters=0). (CWE-359)
- **`wallet-passphrase-kdf`**, SHA-512 iterated (EVP_BytesToKey) (item 15): Iterated SHA-512 isn't memory-hard, so guessing passphrases parallelizes well on GPUs and ASICs, and a wallet encrypted on a slow machine gets fewer rounds. A strong passphrase is the defence. (CWE-916)
- **`rpcauth-hmac`**, HMAC-SHA-256 (item 16): One HMAC per guess makes a stolen rpcauth line cheap to attack offline; it is safe only with random passwords such as the 256-bit ones rpcauth.py makes. (CWE-916)
- **`bip324-transport`**, BIP324 v2 P2P transport (item 1): Connections are encrypted but peers aren't authenticated, so an active man in the middle can still relay (and read) traffic; BIP324 defeats passive observers and cheap tampering. (CWE-306)
- **`v1-transport`**, Bitcoin P2P v1 transport (item 21): Anyone on the path can read and alter v1 traffic, and see which transactions a node relays first. (CWE-319)
- **`git-sha1`**, SHA-1 (item 12): SHA-1 collisions are practical. Tree-SHA512 lines and signed commits protect the release's source; git commits pinned elsewhere rest on SHA-1 with collision detection. (CWE-328)
- **`apple-code-signature`**, RSA-PKCS1-1.5-SHA256-2048 (item 10): Apple's timestamp tokens on these signatures are signed with a SHA-1 digest (Timestamp Signer ST01 and ST02). It is Apple's service; the code signature itself uses SHA-256. (CWE-328)
- **`zmq-null`**, ZMTP NULL mechanism (item 22): Anyone who can reach a ZMQ endpoint can subscribe; bind it to localhost or a trusted network. (CWE-306)

## What isn't measured

These assets are in the CBOM and in the items above, but rest on source code, the binaries' symbols, constants and instructions, or build files alone: no tool saw them at work, and the signed release doesn't report them. Why, for each:

- **`sha256-x86-sse4`**, SHA-256 (item 13); **`sha256-x86-avx2`**, SHA-256 (item 13): The node picks the best SHA-256 code the CPU offers, and the x86_64 machines of the runs had SHA-NI, so the SSE4.1 and AVX2 code never ran; the binaries' symbols show it is there.
- **`ellswift-ecdh`**, ECDH-secp256k1 (item 1); **`hkdf-sha256`**, HKDF-SHA-256 (item 1); **`chacha20-poly1305`**, ChaCha20-Poly1305 (item 1); **`chacha20`**, ChaCha20 (item 1): Parts of the v2 transport, which the runs measured as a whole (bip324-transport): a completed handshake and a session id show these worked, but no tool watched each one.
- **`proof-of-work`**, SHA-256 (item 13); **`merkle-root`**, SHA-256 (item 13); **`taproot-tagged-hashes`**, SHA-256 (item 13); **`ripemd160`**, RIPEMD-160 (item 20); **`sha1`**, SHA-1 (item 20); **`siphash-2-4`**, SipHash-2-4 (item 14); **`siphash-1-3-uj`**, SipHash-1-3 (item 14); **`signature-cache-hash`**, SHA-256 (item 14); **`addrman-bucketing`**, SHA-256 (item 14); **`murmurhash3`**, MurmurHash3 (item 14); **`crc32c`**, CRC-32C (item 14); **`obfuscation-key`**, XOR obfuscation (item 14); **`sha512`**, SHA-512 (item 18); **`os-entropy`**, OS random number generator (item 18); **`fast-random`**, FastRandomContext (ChaCha20) (item 18); **`insecure-random`**, xoshiro256++ (item 18); **`base58check`**, SHA-256 (item 17); **`memory-cleanse`**, memory_cleanse (item 17); **`bip32-derivation`**, HMAC-SHA-512 (items 6, 17): Computed inside the node whenever it runs, for every block, message or key, but nothing the runtime collector reads through RPC or the log reports them, and no tool traced the calls; the code and the binaries' symbols and constants show them.
- **`secp256k1-private-keys`**, secp256k1 private keys (item 5); **`secp256k1-public-keys`**, secp256k1 public keys (items 4, 6): The runs made keys and signed with them, but the collector records signatures, never key material, as scope.yaml's output policy requires.
- **`tor-onion-service`**, Tor onion service v3 (item 2); **`onion-service-key`**, Tor onion service key (item 2); **`sha3-256`**, SHA3-256 (item 2); **`tor-control-auth`**, HMAC-SHA-256 (item 2); **`i2p-sam-session`**, I2P SAM v3.1 session (item 3); **`i2p-destination-key`**, I2P destination key (item 3): The runs were offline, on regtest without a network, so no Tor or I2P router ran; the code and the strings in the binaries show what the node asks the routers for.
- **`chain-anchor-hashes`**, Built-in block hashes (item 13); **`assumeutxo-hashes`**, assumeutxo snapshot hashes (item 13); **`signet-challenge`**, Default signet challenge (item 7); **`seed-addresses`**, Fixed seed addresses (item 14): Constants of mainnet, testnet and signet, built into every executable; the runs used regtest, which has none of them.
- **`maintainer-pgp-keys`**, Maintainers' PGP keys (item 8): A file in the repository, contrib/verify-commits/trusted-keys. The release collector read the tag's and commit's signatures (commit-signatures), not this list; provenance.md records that the tag's key is in it.
- **`depends-source-hashes`**, SHA-256 (item 19): The depends system checks these hashes when it fetches sources; no build ran for this CBOM, which describes the binaries the project's Guix builds made.
- **`authenticode-signature`**, RSA-PKCS1-1.5-SHA256-4096 (item 9); **`apple-code-signature`**, RSA-PKCS1-1.5-SHA256-2048 (item 10); **`cert-bitcoin-core-llc`**, Bitcoin Core Code Signing LLC (item 9); **`cert-digicert-g4-cs-ca`**, DigiCert Trusted G4 Code Signing RSA4096 SHA384 2021 CA1 (item 9); **`cert-digicert-g4-root`**, DigiCert Trusted Root G4 (item 9); **`cert-sectigo-timestamping`**, Sectigo Public Time Stamping chain (item 9); **`cert-apple-developer-id`**, Developer ID Application: Bitcoin Core Code Signing Association (YZC7WH3MRU) (item 10); **`cert-apple-developer-id-ca`**, Developer ID Certification Authority (item 10); **`cert-apple-root`**, Apple Root CA (item 10); **`cert-apple-timestamping`**, Apple Timestamp Certification Authority (item 10); **`win-codesign-cert-file`**, contrib/windeploy/win-codesign.cert (item 9): Read from the signed executables and the repository. LIEF checked that each Windows signature matches its file, but no tool checked the certificate chains against Windows' or Apple's trust stores, as the operating systems do.
- **`nsis-crc32`**, CRC-32 (item 22): The installer's self-check, in its NSIS script; the installer didn't run.
- **`zmq-null`**, ZMTP NULL mechanism (item 22): No run configured a ZMQ endpoint.
- **`external-signer`**, External signer (HWI) (item 5): No external signer, HWI with a hardware wallet, was attached.
- **`qt-random`**, QRandomGenerator (item 18); **`qt-cryptographic-hash`**, QCryptographicHash (item 23): The GUI didn't run; the runs used bitcoind and bitcoin-cli.
- **`sqlite-randomness`**, SQLite PRNG (item 18): SQLite's generator works inside the wallet database, and nothing the runs read reports it.
- **`stack-canary-seed`**, CryptGenRandom (item 18): The Windows C runtime seeds the canary before main; the Windows run doesn't trace what happens at process start.

## Terms

- **assumeutxo:** Starting a node from a snapshot of the UTXO set, checked against a SHA-256 hash built into the release, while the full chain validates in the background.
- **assumevalid:** A block hash built into the release: signatures in blocks below it aren't checked again, though everything else is.
- **BIP:** Bitcoin Improvement Proposal, how changes to the protocol are written down and discussed.
- **BIP324:** The v2 peer-to-peer transport, which encrypts connections between nodes.
- **ElligatorSwift:** An encoding of secp256k1 public keys that looks like 64 random bytes.
- **Grover's algorithm:** A quantum search that finds a key or a hash preimage in about the square root of the classical steps, so 256 bits keep about 128.
- **Guix:** The reproducible build system that makes Bitcoin Core's releases, so anyone can rebuild them and compare.
- **HASH160:** RIPEMD-160 of SHA-256, which P2PKH, P2WPKH and P2SH addresses use.
- **HKDF:** A key derivation function built on HMAC (RFC 5869).
- **ML-DSA:** NIST's lattice-based post-quantum signature (FIPS 204).
- **ML-KEM:** NIST's lattice-based post-quantum key encapsulation (FIPS 203).
- **MuSig2:** A protocol for several signers to make one Schnorr signature together (BIP327).
- **onion service:** A service reachable only through Tor, at an address that is its Ed25519 public key.
- **P2PK, P2PKH, P2WPKH, P2SH, P2WSH, P2TR:** Output types: pay to a public key, to its hash (legacy or SegWit), to a script's hash (legacy or SegWit), and Taproot, whose output holds a public key.
- **PSBT:** Partially Signed Bitcoin Transaction, a format for passing a transaction between signers.
- **regtest:** A private test chain where blocks can be mined at will, as the runtime collector does.
- **SAM:** The Simple Anonymous Messaging bridge, through which applications use an I2P router.
- **Shor's algorithm:** A quantum algorithm that factors and solves discrete logarithms, so it breaks RSA, elliptic curves and Diffie-Hellman.
- **signet:** A test network whose blocks must be signed by keys its challenge script names.
- **SLH-DSA:** NIST's hash-based post-quantum signature (FIPS 205), whose security rests on hash functions alone.
- **soft fork:** A tightening of the consensus rules that old nodes still accept, so the network can adopt it without splitting; Taproot came this way.
- **Taproot:** The output type of BIP341, spent with a Schnorr signature or through a script tree.
- **TLP:** Traffic Light Protocol, which says who may share a document; CLEAR means anyone.
- **xpub:** An extended public key (BIP32), from which the public keys of a wallet's addresses derive.

## How this report is made

Made by cbom-tools' `report.py` from the CBOM, `v32.1/cbom.cdx.json` (urn:uuid:e588912a-c31f-51bb-9edb-355ed1d6b0b9), which describes commit `f0de87f` (tag v32.1) and its 8 builds, and from `v32.1/migration.yaml`. The summary, `v32.1/summary.md`, is written by people; this report is generated.

`python report.py --project v32.1`, in cbom-tools, writes it from `v32.1/cbom.cdx.json` and `v32.1/migration.yaml`; `check.py` fails when it is out of date. The levels are `levels.yaml`'s, each cited there to its sources, NIST's first; the evidence is the CBOM's; the items, the reasons for what isn't measured and the terms are `migration.yaml`'s, which people review.
