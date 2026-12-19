---
source: "Quantum Computing Report"
prefix: qcr-
title: "Alice & Bob Estimates 6,808 Physical Cat Qubits Can Compute FeMoco-54 Ground-State Energy in Under a Day"
url: "https://quantumcomputingreport.com/alice-bob-estimates-6808-physical-cat-qubits-can-compute-femoco-54-ground-state-energy-in-under-a-day/"
published: 2026-12-19
chars: 2608
truncated: false
extraction: full
---

Alice & Bob, alongside co-authors from Université Paris-Saclay and the University of Edinburgh, has published a full-stack compilation study (arXiv:2610.37840) estimating that an LDPC-cat quantum processor could compute the ground-state energy of FeMoco-54 in 23.6 hours using 6,808 physical qubits, and the larger FeMoco-76 model in 3.3 days using 7,462 physical qubits. Compared against Low et al.’s 2026 planar surface-code estimate for the same algorithm (roughly 200,000 physical qubits for FeMoco-54 at matched runtime), the LDPC-cat architecture cuts physical qubit requirements by a factor of 15 to 39 across the studied configurations.
| FeMoco-54 Single-Run Resource Estimates on Cat-Qubit Architectures |  |  |  |  | 
|---|---|---|---|---|
| Architecture | Physical Qubits | Expected Runtime | Bit-Flip Rate (pX) | Phase-Flip Rate (pZ) | 
| LDPC-cat | 6,808 | 0.98 days (23.6 hrs) | Negligible (≈10−16) | 5 × 10−4 | 
| LDPC-cat | 7,280 | 1.32 days | Negligible (≈10−16) | 10−3 | 
| LDPC-cat + Elevator Codes | 12,051 | Matched* | 10−11 | 5 × 10−4 | 
| Repetition-cat | 11,192 | 0.95 days | Negligible (≈10−16) | 5 × 10−4 | 
| Repetition-cat + Elevator Codes | 19,830 | Matched* | 10−11 | 5 × 10−4 | 
Rather than adapting circuits designed for symmetric-noise qubits, the team compiled every dominant subroutine directly for biased-noise cat qubits, including QROM data loaders, a phase fixup, the first cat-qubit swap network, a 196-qubit stabilizer ∣i⟩-state factory, and a two-stage Toffoli magic-state factory producing a high-quality state every 21 error-correction cycles using 1,566 physical qubits. The analysis highlights architectural coupling beyond raw gate counts: because LDPC codes require routing-layer access to Z operators in a flip-chip layout, a 30% Toffoli-count reduction yields only a 10% speedup on LDPC-cat versus 29% on a repetition-cat code.
Even under a more conservative bit-flip error rate of 10−11 per operation mitigated via concatenated elevator codes, the FeMoco-54 footprint rises to 12,051 physical qubits, still 8 to 22 times smaller than surface-code baselines. While classical tensor-network methods have recently approached chemical accuracy for isolated FeMoco ground states, quantum algorithms retain provable error bounds and broader applicability across multi-step reaction pathways and strongly correlated catalysts. The results directly anchor Alice & Bob’s Oxygen roadmap target of 40,000 physical (1,024 logical) qubits planned for 2032.
Read Alice & Bob’s announcement here, explore the technical blog post here, and view the preprint on arXiv here.
