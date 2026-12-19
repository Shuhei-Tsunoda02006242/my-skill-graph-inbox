---
source: "Quantum Computing Report"
prefix: qcr-
title: "Alice & Bob’s “Shor Cuts” Paper Trims Logical Qubits, Toffoli Gates, and Shots for Factoring RSA-2048"
url: "https://quantumcomputingreport.com/alice-bobs-shor-cuts-paper-trims-logical-qubits-toffoli-gates-and-shots-for-factoring-rsa-2048/"
published: 2026-12-19
chars: 2776
truncated: false
extraction: full
---

Alice & Bob, in collaboration with Antoine Joux of the CISPA Helmholtz Center for Information Security and Université Paris-Saclay, has released Shor Cuts: Factoring RSA-2048 with Fewer Logical Qubits and Fewer Shots (arXiv:2612.28634), reducing the logical resources required for Shor’s algorithm across all three pipeline stages. Classical pre-processing (PRE+) exploits real-world RSA prime-size constraints and residues modulo 8 and 3 to narrow the search window, removing 7 to 11 logical qubits across FIPS 186-5 keys and an average of 11.2 qubits across 300,009 RSA-2048 moduli sampled from Certificate Transparency logs; the quantum core replaces the 33-qubit residue accumulator with phase accumulation, saving 34 qubits while cutting shot deviation from 1.25% to roughly 10−4 (at a cost of 9.4 × 106 T gates per shot); and classical post-processing recasts lattice enumeration as a small-exponent multi-logarithm problem (~230 classical operations) to lower average shots from 9.2 to 8.03.
| Logical Resource Comparison for Factoring RSA-2048 |  |  |  | 
|---|---|---|---|
| Metric | Prior State of the Art (Gidney 2025) | Shor Cuts (Time-Efficient, s=8) | Shor Cuts (Space-Efficient, s=31) | 
| Logical Qubits | 1,432 | 1,388 (1,391 if N ≡ 1 mod 12) | 1,200 | 
| Toffoli Gates per Shot | 713 million | 690 million | 540 million | 
| Average Number of Shots | 9.2 | 8.03 | 44.4 | 
| Expected Total Toffoli Gates | 6.56 billion | 5.54 billion | 24.02 billion | 
| Expected Total T Gates | — | 0.08 billion | 0.36 billion | 
Tuned for runtime parity with prior work, Shor Cuts reduces expected Toffoli gates by up to 20% at matched logical-qubit counts, or requires roughly 100 fewer logical qubits at matched Toffoli counts. Pushing the space-time trade-off further compresses the footprint to 1,200 logical qubits. The paper also proves that a single random base suffices for the entire computation with negligible failure probability, avoiding table recomputation on retries, and demonstrates direct composability with LLM-optimized circuits (Sharma & Lau, 2026) via an 18-qubit phase gradient register, trimming 25 to 26 logical qubits and 11% to 16% of expected Toffoli gates (31% on the smallest 1,245-qubit design).
These hardware-agnostic logical reductions tighten the baseline underlying physical-qubit estimates such as Alice & Bob’s earlier 2026 cat-qubit projection (22,593 physical qubits to break RSA-2048 in 3.14 days). While fault-tolerant quantum computers remain well short of executing circuits at this scale, steady compression of qubit counts, gate overhead, and shot requirements continues to narrow the gap between theoretical cryptanalysis and future machine roadmaps.
Read Alice & Bob’s release here and access the full preprint on arXiv here.
