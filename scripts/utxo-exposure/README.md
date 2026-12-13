# UTXO public-key exposure analysis

Planned: export the UTXO set from a synced node (`bitcoin-cli dumptxoutset`) and measure how much
value sits in outputs whose public key is already visible on-chain (P2PK, reused addresses,
Taproot key-path outputs), compared with outputs whose key stays hidden behind a hash until spent.

Scripts and method to be added. Results must be reproducible from a stated block height.
