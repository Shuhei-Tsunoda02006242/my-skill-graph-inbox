---
source: "Quantum Computing Report"
prefix: qcr-
title: "Quantinuum’s Three Helios Preprints Signal Shift From 2D Benchmarking to 3D Physics and Adaptive Execution"
url: "https://quantumcomputingreport.com/quantinuums-three-helios-preprints-signal-shift-from-2d-benchmarking-to-3d-physics-and-adaptive-execution/"
published: 2026-12-19
chars: 2846
truncated: false
extraction: full
---

Rather than treating circuit depth and qubit count as static hardware constraints, three December 2026 preprints on Quantinuum’s 98-qubit trapped-ion Helios processor demonstrate how native all-to-all connectivity and real-time mid-circuit measurement are being deployed to overcome architectural bottlenecks ahead of full fault tolerance. Two studies eliminate the SWAP-gate overhead that restricts planar processors when simulating three spatial dimensions, while the third replaces static unitary scheduling with tunable, ancilla-driven adaptivity.
| Technical Parameters: December 2026 Quantinuum Helios Preprints |  |  |  | 
|---|---|---|---|
| Preprint & Collaborators | Scale / Topology | Compilation / Mitigation | Core Architectural Advance | 
| 3D Spin Ice (arXiv:2612.27222) TUM, MCQST | 96 qubits (2×3×4 pyrochlore); 95 qubits (kagome slab) | 2nd-order Trotter (Δt = 0.4/J), Guppy per-shot randomization, leakage post-selection | First digital simulation of emergent U(1) monopole dynamics in 3D without direct gauge-boson registers | 
| 3+1D Lattice Gauge Theory (arXiv:2612.25299) LMU, MPQ, RIKEN | 96 link qubits (4×4×2 periodic); 64 qubits (open) | Fused 6-body star / 4-body plaquette layers; ZNE + heralded leakage regression | Volume-independent depth (16 layers, 512 2Q gates/step); resolves 3D electric-magnetic asymmetry and membrane puncturing | 
| QUACs (arXiv:2612.27216) NIST/UMD, ETH Zürich | 64 data + 8 ancilla; 98 qubits (compressed) | Graph decimation, Pauli-gadget reordering, hybrid quantum-classical compression | Halves runtime and per-step infidelity (0.0332 vs. 0.070); samples 500-qubit, 100-T-gate circuit at XEB = 0.36(7) | 
The strategic divider in the two physics studies is dimensionality: in 2+1D, electric and magnetic excitations remain dual and point-like, whereas 3+1D introduces closed magnetic flux loops bounding two-dimensional membranes alongside electric strings that fluctuate in two transverse directions. Because trapped-ion shuttling removes nearest-neighbor routing penalties, fusing multi-body stabilizers holds per-step depth flat as volume grows, pushing both continuous-time tensor-network convergence and matrix product state tracking toward their practical limits.
More broadly, QUACs decouples a workload’s logical footprint from the host device’s physical register count. By proving that eight spare ancillas can halve runtime and error rates on structured 64-qubit workloads, and that hybrid Clifford-stabilizer compression can execute 500-qubit brickwork circuits (249,500 CZ gates) with up to 100 T/T† gates inside 98 qubits, Quantinuum is positioning adaptive compilation as a direct multiplier on hardware utility prior to large-scale error correction.
Read Quantinuum’s overview here, and access the preprints for 3D spin ice, 3+1D lattice gauge theory, and QUACs on arXiv.
