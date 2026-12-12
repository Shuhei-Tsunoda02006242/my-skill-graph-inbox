---
source: "Quantum Computing Report"
prefix: qcr-
title: "EigenOrbit Introduces Outcome-Conditioned Tilted Resets to Improve Memory in Online Quantum Reservoir Computing"
url: "https://quantumcomputingreport.com/eigenorbit-introduces-outcome-conditioned-tilted-resets-to-improve-memory-in-online-quantum-reservoir-computing/"
published: 2026-12-12
chars: 3023
truncated: false
extraction: full
---

Luxembourg-based quantum software firm EigenOrbit has published a new research paper introducing a measurement protocol for online quantum reservoir computing (QRC) that treats measurement back-action as a tunable control parameter. In online QRC, a quantum reservoir processes streaming time-series inputs continuously without resetting its internal state, meaning ancilla readouts at each time step disturb the quantum state storing past input history. By applying a conditional single-qubit rotation Ry(φ) to a reservoir qubit whenever its coupled ancilla returns a measurement click (outcome 1), the protocol modifies the post-measurement state carried into the next step without altering immediate readout probabilities.
| EigenOrbit Online QRC Readout Benchmark: Short-Term Memory (STM) Capacity at 10,000 Shots |  |  |  | 
|---|---|---|---|
| Measurement Back-Action Protocol | Reset Angle (φ) | 6-Qubit Ising Simulation (10-Instance Mean) | IBM ibm_marrakesh (Heron r2) Hardware Run | 
| Phase Damping (Plain Weak Readout) | φ = 0 | 0.96 | 0.01 | 
| Amplitude Damping (Measure-and-Reset) | φ = π | 1.62 | 0.71 | 
| Tilted Reset (Outcome-Conditioned Rotation) | φ = π/2 | 2.36 | 0.90 | 
Whereas φ = 0 corresponds to standard phase damping (which preserves computational-basis populations but drives memory qubits toward a maximally mixed state) and φ = π corresponds to amplitude damping (which restores purity while erasing stored population information), intermediate angles create coherent superpositions that balance purity retention with Pauli spreading across qubit observables. Across four benchmark tasks (short-term memory, NARMA-10, Santa Fe chaotic laser forecasting, and human respiration forecasting) on a six-qubit Ising reservoir at 10,000 shots, amplitude damping required an estimated four to seven times more measurement shots to match the tilted reset. Against a six-node classical echo-state network baseline, the tilted reset trailed at 10,000 shots but reached or exceeded classical accuracy at 100,000 to 1,000,000 shots.
In hardware validation on IBM’s Heron r2 superconducting processor (ibm_marrakesh) using a six-qubit nearest-neighbor Ising chain with three ancilla-monitored memory qubits at 10,000 shots, the tilted reset maintained a +0.19 ± 0.06 memory capacity advantage over amplitude damping (positive in 299 of 300 bootstrap resamples), though hardware scores fell below calibrated noise-model estimates (1.61 for tilted reset and 1.10 for amplitude damping) due to mid-circuit measurement dephasing and leakage. EigenOrbit has integrated the tilted-reset readout parameter into version 1.4.0 of its open-source Apache 2.0 Python library, eigenkit.
Read the technical preprint on arXiv here, access the open-source code, numerical datasets, and hardware records on GitHub here, explore the eigenkit library here, and view EigenOrbit’s quantum threat benchmark tracker here. Related QCR coverage includes our report on EigenOrbit’s initial release of open-source eigenkit 1.0 here.
