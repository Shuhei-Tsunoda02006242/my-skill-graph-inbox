---
source: "Quantum Computing Report"
prefix: qcr-
title: "Moth Benchmarks Quantum-Powered Go Feature Layer Across Quantinuum’s Helios and IBM’s Nighthawk r2"
url: "https://quantumcomputingreport.com/moth-benchmarks-quantum-powered-go-feature-layer-across-quantinuums-helios-and-ibms-nighthawk-r2/"
published: 2026-12-19
chars: 2454
truncated: false
extraction: full
---

Moth, a London-based developer of quantum applications for the creative industries, has executed its hybrid Go-playing system MothGo on Quantinuum’s 98-qubit trapped-ion Helios and IBM’s 120-qubit Nighthawk r2, while opening a public web interface for interactive play. Playing at roughly 6 to 8 kyu amateur club strength, MothGo feeds four quantum-generated board-influence maps alongside standard classical features into a neural network trained on more than 144,000 positions from 727 games. To deliver instant responses without live queue latency, Moth divides the board into patches, caches precomputed QPU results for matched configurations, and falls back to classical quantum simulation for uncached board states.
Technically, Moth encodes each board patch as a transverse-field Ising model (TFIM), assigning one qubit per intersection and initializing spins from current stone positions before evolving the system over time (t) so local influence propagates and interferes across neighbors. In a calibration benchmark on Quantinuum’s Helios, a 9×9 board mapped onto 81 qubits and evolved to t = 4 (2,464 two-qubit gates, 400 shots) achieved a fidelity score of 0.93 against an exact classical tensor-network simulation (compared to 0.27 for an unevolved baseline), with an RMS per-qubit probability error of 0.034 versus 0.089 for a classical mean-field product-state twin; on a 4×4 tile evolved to t = 8 (16 qubits, 1,000 shots), Helios finished at 1.02, outperforming the 0.87 prediction from Quantinuum’s emulator.
Developed by Moth researchers Ali Hussein, Shashvat Shukla, Daniel Bultrini, Simone Cantori, James Wootton, and CTO Spencer Topel, the intentionally simplified architecture isolates the contribution of the quantum feature layer while keeping circuits within classical tensor-network simulability for exact verification. The team explicitly notes that the quantum maps do not yet improve playing strength or constitute quantum advantage, framing MothGo instead as a repeatable multi-generation calibration benchmark tied to the same TFIM physics used in materials science—and as a public on-ramp alongside Moth’s Atlas developer platform.
Read Moth’s announcement here, view the Quantinuum Helios technical write-up here, and try the live MothGo interface here. For QCR’s related coverage, see our reports on Moth’s 120-qubit topology-aware quantum data encoding here and Quantinuum’s bidirectional AI-quantum architecture here.
