---
source: "Quantum Computing Report"
prefix: qcr-
title: "IBM Research Cuts Logical Qubit and Toffoli Gate Costs by Over 50% for Structured Integer Factoring"
url: "https://quantumcomputingreport.com/ibm-research-cuts-logical-qubit-and-toffoli-gate-costs-by-over-50-for-structured-integer-factoring/"
published: 2026-12-05
chars: 2464
truncated: false
extraction: full
---

Researchers at IBM Research (NYSE: IBM) in Cambridge, Massachusetts, and Zurich, Switzerland, have published a fault-tolerant quantum factoring algorithm for square-free integer decomposition (N = A2B) that reduces logical qubit and Toffoli gate counts by more than 50% compared to prior Jacobi-symbol factoring constructions. Detailed in a technical preprint, the algorithm targets structured integers whose prime factorizations contain squared components, a problem class underlying several number-theoretic cryptosystems and elliptic-curve endomorphism calculations.
| Resource & Runtime Estimates for 960-Bit Structured Factoring (N = A2B, 320-Bit Square-Free Part) |  |  |  | 
|---|---|---|---|
| Method / Architecture | Logical Qubits | Toffoli / CCZ Count | Estimated Wall-Clock Runtime | 
| Classical Baseline (Mulder’s Class-Group Algorithm) | N/A (Classical) | N/A (Classical) | ~25.2 years (extrapolated) | 
| IBM Rigorous Circuit (Surface Code / Bivariate Bicycle) | 1,927 | 5.01 × 107 total CCZ (8 shots) | 47.6 minutes (Surface Code) / 17.1 hours (Bicycle) | 
| IBM Heuristic Circuit (Register Sharing, citer=2.4, cpad=2.3) | 958 | 3.26 × 106 per shot (2.93 × 107 total) | 28 minutes (Surface Code) / 10 hours (Bicycle) | 
To compress per-shot quantum circuit footprints, the IBM Research team introduces two algorithmic modifications. First, a modular-reduction preprocessing step utilizing odd-divisor non-restoring quantum division reduces the Jacobi symbol numerator to the bit-length of the denominator rather than the full input integer. Second, instead of relying on single-shot continued fractions, the protocol samples a uniform superposition of odd integers across multiple independent runs and reconstructs the square-free factor classically using Lenstra–Lenstra–Lovász (LLL) lattice reduction for simultaneous Diophantine approximation.
The study benchmarks physical execution timelines under serial magic-state consumption across distance-19 surface codes (57 µs per CCZ, requiring ~26,000 physical qubits for three distillation factories) and distance-18 bivariate bicycle codes (1.23 ms per CCZ). Incorporating register-sharing and iteration-bound heuristics verified across 600,000 numerical trajectories reduces logical qubit requirements by up to 50% and Toffoli counts by roughly 40%, establishing a concrete fault-tolerant resource baseline for structured integer factorization.
Read the full IBM Research preprint on arXiv here.
