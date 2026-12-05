---
source: "Quantum Computing Report"
prefix: qcr-
title: "Cornell and Harvard Demonstrate Quantum Displacement Sensing Inside a Superconducting Cavity Exceeding 1,000 Thermal Photons"
url: "https://quantumcomputingreport.com/cornell-and-harvard-demonstrate-quantum-displacement-sensing-inside-a-superconducting-cavity-exceeding-1000-thermal-photons/"
published: 2026-12-05
chars: 2525
truncated: false
extraction: full
---

An experimental collaboration between Cornell University and Harvard University has demonstrated a quantum displacement sensing protocol capable of operating inside a superconducting microwave cavity populated by up to 1,400 thermal photons—corresponding to an effective noise temperature exceeding 300 K—while continuously coupled to a thermal bath. Inspired by the deterministic quantum computing with one clean qubit (DQC1) framework, the architecture eliminates the requirement to cool a bosonic sensor mode to its vacuum ground state prior to measurement.
| Experimental Quantum Displacement Sensing Benchmarks in Thermal Cavity |  |  | 
|---|---|---|
| Sensing Task & Protocol | Operating Thermal Occupation (nth) | Experimental Advantage Over Ideal Classical Baseline | 
| Single-Quadrature Estimation (Cat-state ECD protocol) | Up to nth ≈ 1,400 (>300 K); benchmarked at nth ≈ 300 | Matches ideal homodyne detection using 130× fewer sensing rounds (equivalent to >20 dB squeezing). | 
| Random-Phase Intensity Estimation (Trainable depth-10 circuit, ncutoff=0.1) | Benchmarked at nth ≈ 70 | Matches ideal photon-number-resolving and heterodyne detection with 200× fewer samples (>500× at ncutoff=1). | 
| Single-Shot Threshold Classification (Depth-3 quantum computational sensing) | Benchmarked at nth ≈ 70 and nth ≈ 300 | Matches ideal heterodyne classification accuracy at 5× weaker signal amplitude (8× weaker at nth ≈ 300). | 
The experimental apparatus couples a 6.072 GHz high-purity 3D aluminum cavity (lifetime T1c = 250 µs) weakly and dispersively (χ = 2π × 15.2 kHz) to a single transmon ancilla qubit initialized in its ground state. By applying programmable sequences of single-qubit rotations and echoed conditional displacement (ECD) gates before and after the unknown displacement, the interferometric protocol cancels phase shifts induced by the cavity’s initial thermal state and maps displacement information directly onto the transmon readout basis.
By demonstrating robust quantum-enhanced metrology in low-frequency, thermally excited bosonic modes without active ground-state cooling, the technique offers an experimental pathway for accelerating microwave dark-matter axion scans and coupling quantum sensors to mechanical or acoustic resonators. The authors also note that the weak-dispersive echoed protocol could be extended to mediate high-fidelity multi-qubit gates between qubits coupled through thermally populated resonator buses.
Access the Cornell and Harvard preprint on arXiv here.
