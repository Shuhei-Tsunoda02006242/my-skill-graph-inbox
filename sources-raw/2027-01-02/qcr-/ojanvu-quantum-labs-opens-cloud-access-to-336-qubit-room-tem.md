---
source: "Quantum Computing Report"
prefix: qcr-
title: "Ojanvu Quantum Labs Opens Cloud Access to 336-Qubit Room-Temperature Photonic System Planck 2"
url: "https://quantumcomputingreport.com/ojanvu-quantum-labs-opens-cloud-access-to-336-qubit-room-temperature-photonic-system-planck-2/"
published: 2026-12-31
chars: 2786
truncated: false
extraction: full
---

Hyderabad-based Ojanvu Quantum Labs has launched public cloud access to Planck 2 via cloud.ojanvu.com, a room-temperature continuous-variable photonic hybrid processor operating in a 1U rack enclosure on approximately 50 W AC without cryogenics or vacuum chambers. The system exposes 336 programmable qubits (built from 1,008 optical qumodes), 512 native all-to-all dense QUBO variables (130,816 simultaneous couplings), up to 8,192 native sparse Ising spins (scaling to 1,000,000 sparse Cloud BQM variables via boundary-field partitioning), and a 64×64 linear solver.
Developer tooling includes OpenQASM 2.0/3.0, Python (pip install ojanvu) and JavaScript/TypeScript (npm install ojanvu) SDKs, a Qiskit BackendV2 provider listed in the Qiskit Ecosystem (qiskit-ojanvu), a free preflight analyzer (/v1/analyze) reporting circuit-cutting overhead before execution, and SHA-256 receipts for every job.
| Ojanvu Planck 2: Disclosed Specifications & External Benchmark Status |  |  | 
|---|---|---|
| Category / Suite | Execution Mode | Reported Result / Limitation | 
| Gate Circuits (Clifford) | NATIVE_CLIFFORD_MBQC (classical stabilizer Pauli frame + optical phase readout) | 1.000 fidelity up to 336Q (GHZ, BV, DJ); no non-classical speedup claimed | 
| Gate Circuits (Non-Clifford) | HYBRID_CIRCUIT_CUT (operator-Schmidt quasiprobability) | QV 16 verified (HOP 0.954, LCB 0.914); deeper non-Clifford circuits bounded by cutting overhead (γ) | 
| QED-C v2.1.1 / SupermarQ | Merged backend ( run_all -b ojanvu) & qiskit-ojanvu v0.3.0 | 70/91 QED-C volumetric pass (≥1/e); Core-4 #AQ = 22, strict all-8 #AQ = 3 | 
| QOBLIB / QPLIB / TNO / QUARK | Native 512 dense core & 8,192 sparse core (public PR submissions) | TNO Max-Cut Q-Score = 512; QPLIB 18/26 wins vs. D-Wave Advantage (0 vs. 4 embedding failures) | 
| Independent Audits (QOSys & SITAM) | 240+ remote live cloud jobs (PTIT & SITAM Vizianagaram) | 100% energy recomputation match; 0% quantum advantage (8–57× slower than 2-core C solver on 512v dense) | 
Ojanvu’s documentation separates current hybrid capabilities from its roadmap. Earlier technical posts state that Planck 2 respects the classical optical Bell bound (CHSH |S| ≤ 2.0), whereas its December whitepaper reports CHSH |S| = 2.735 ± 0.073 under parallel-packed gate-cutting reconstruction; deterministic non-Gaussian optical entanglement and fault-tolerant GKP qubits are targeted for Planck 3 in Q4 2027. No peer-reviewed paper disclosing optical squeezing parameters, loss budgets, non-Clifford gate fidelities, or the split between optical execution and classical pre- or post-processing has been published.
Access the Ojanvu benchmark hub here, cloud platform here, third-party audit report here, GitHub organization here, and the QED-C benchmark suite here.
