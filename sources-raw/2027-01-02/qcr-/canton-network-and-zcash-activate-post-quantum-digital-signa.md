---
source: "Quantum Computing Report"
prefix: qcr-
title: "Canton Network and Zcash Activate Post-Quantum Digital Signatures on Mainnet"
url: "https://quantumcomputingreport.com/canton-network-and-zcash-activate-post-quantum-digital-signatures-on-mainnet/"
published: 2026-12-31
chars: 2854
truncated: false
extraction: full
---

Two major blockchain networks moved post-quantum cryptography (PQC) from testing into live production in December 2026, activating quantum-resistant digital signature schemes on their mainnets to guard against future quantum computing threats. On December 19, institutional tokenization network Canton Network activated NIST-standardized ML-DSA-65 signatures via Splice 0.10.6, two days after privacy-focused cryptocurrency Zcash launched its NU8 mainnet upgrade featuring custom hash-based Bonsai signatures.
| December 2026 Blockchain Mainnet Post-Quantum Signature Activations |  |  |  | 
|---|---|---|---|
| Network | Mainnet Activation | PQC Signature Scheme | Next Roadmap Milestone | 
| Canton Network (CC) | Dec. 19, 2026 (Splice 0.10.6 / LSU) | ML-DSA-65 (NIST FIPS 204), coexisting with elliptic-curve keys | Q1 2027 key rotation; ML-DSA-87, SLH-DSA, X-Wing/ML-KEM-1024 & AES-256 by July 2027 | 
| Zcash (ZEC) | Dec. 17, 2026 (Block 3,685,000 / Zebra 8.0.0) | Bonsai (ZIP 274, custom 7,812-byte SPHINCS+-family hash scheme) | Voluntary address migration; proposed Hinoki / NU9 upgrade for Ironwood shielded pool | 
Designed for institutional financial infrastructure, Canton Network accelerated its deployment just 11 days after publishing its updated PQC roadmap, using a Logical Synchronizer Upgrade to enable side-by-side operation of classical elliptic-curve and lattice-based ML-DSA-65 keys. This dual-mode architecture allows banks, custodians, and validators to adopt post-quantum transaction authorization in stages without disrupting settlement continuity, backed by 15.25 million CC in governance-approved funding for PQC initiatives.
Zcash’s NU8 upgrade introduces an extensible Version 7 transaction format alongside Bonsai signatures for transparent addresses, lowering the minimum relay fee for single-key post-quantum transactions from 20,000 to 4,000 zatoshis while closing the legacy Sapling shielded pool to new deposits. Because existing funds held in conventional transparent addresses—representing roughly 70.6% of issued ZEC supply—are not automatically upgraded, holders must voluntarily migrate balances to compatible post-quantum addresses once wallet support is deployed.
Both deployments underscore a broader cryptographic distinction separating transaction authorization from end-to-end confidentiality. While live post-quantum signatures protect against forgery by future quantum computers, neither network has completed full-stack post-quantum encryption or shielded-pool privacy protection yet—making upcoming 2027 milestones such as Canton’s hybrid key-encapsulation rollout and Zcash’s proposed Ironwood upgrades central to achieving comprehensive resilience against harvest-now-decrypt-later threats.
Read the Canton Foundation activation announcement here and review Zcash’s NU8 mainnet release coverage here.
