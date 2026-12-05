---
source: "Quantum Computing Report"
prefix: qcr-
title: "Xanadu, Rolls-Royce, and AMD Simulate 40-Qubit Aerospace Fluid Dynamics Block Encoding on ORNL’s Lux Supercomputer"
url: "https://quantumcomputingreport.com/xanadu-rolls-royce-and-amd-simulate-40-qubit-aerospace-fluid-dynamics-block-encoding-on-ornls-lux-supercomputer/"
published: 2026-12-05
chars: 2976
truncated: false
extraction: full
---

Xanadu (Nasdaq: XNDU), in collaboration with Rolls-Royce and AMD (NASDAQ: AMD), has executed the largest known quantum block-encoding simulation of a computational fluid dynamics (CFD) matrix on the Lux supercomputer at Oak Ridge National Laboratory (ORNL). Using the PennyLane software stack, the Catalyst just-in-time compiler, and the MPI-enabled  simulator, the teams modeled a 2D lid-driven cavity benchmark to evaluate fault-tolerant linear solvers for next-generation aircraft engine design.lightning.amdgpu
| Xanadu, Rolls-Royce & AMD Aerospace CFD Quantum Simulation Progression |  |  | 
|---|---|---|
| Metric | March 2026 Baseline | November 2026 Lux Milestone | 
| Problem Mesh & Qubit Count | 256 × 256 mesh (20 qubits) | 2,048 × 2,048 mesh (40 qubits) | 
| Quantum State Vector Footprint | ~17 MB | ~18 TB (240 complex amplitudes) | 
| Hardware & Execution Time | 1× AMD Instinct MI300X GPU (<2 hours) | 64× AMD Instinct MI355X GPUs across 8 Lux nodes (<18 hours; 5-second compile) | 
| Block-Encoding Gate Efficiency | >99% multi-controlled gates (~21M gates projected at 20482) | ~716,050 total gates (13% multi-controlled; >220× fewer non-Clifford gates) | 
Resource estimation on earlier Quantum Singular Value Transformation (QSVT) linear solvers revealed that loading matrix entries via multiplexed rotations and adders dominated fault-tolerant gate costs. To overcome this bottleneck, the researchers replaced direct rotation synthesis with a phase-gradient quantum read-only memory (QROM) decomposed as a zero-ancilla multiplexer, while applying prefix merging, Gray-code ordering, and default-value loading. This compiler-native optimization reduced T-gate estimates by 450× to 570× and shifted the remaining workload predominantly onto Pauli-X operations, which carry zero runtime cost on fault-tolerant hardware via classical Pauli-frame tracking.
At the compilation layer, Xanadu upgraded its Catalyst compiler to preserve nested loops and subroutines as structured control flow within Multi-Level Intermediate Representation (MLIR) rather than unrolling every gate in Python. Consequently, QSVT circuits with up to 100,000 phase angles compile in roughly the same time as two-angle circuits, allowing full-scale programs up to 100 qubits to compile in roughly one minute on a single AMD EPYC processor.
To execute the distributed simulation across a single rack of ORNL’s Lux cluster, the team added MPI-based multi-node support to the  backend and reordered qubit assignments to cut cross-node interconnect traffic by 90%. Strong-scaling benchmarks on a 35-qubit mesh demonstrated a 30× speedup, exceeding 90% parallel efficiency, when scaling from 2 to 64 Instinct MI355X GPUs, validating an end-to-end workflow for benchmarking fault-tolerant aerospace algorithms prior to hardware availability.lightning.amdgpu
Read the technical walkthrough on the PennyLane blog here, view Xanadu’s announcement here, and read AMD’s Lux architecture post here.
