---
source: "Quantum Computing Report"
prefix: qcr-
title: "Université de Sherbrooke Researchers Scale Free-Fermion Quantum Surrogates to 100,000 Qubits for Optimization and Machine Learning Benchmarks"
url: "https://quantumcomputingreport.com/universite-de-sherbrooke-researchers-scale-free-fermion-quantum-surrogates-to-100000-qubits-for-optimization-and-machine-learning-benchmarks/"
published: 2026-12-05
chars: 2558
truncated: false
extraction: full
---

Researchers at the Institut quantique at Université de Sherbrooke, alongside collaborators at Mila and Ericsson Research, have released two complementary studies leveraging classically simulable matchgate (free-fermion) quantum circuits to benchmark quantum optimization and quantum machine learning (QML) at industrial scales. Built on the group’s MatchCake and TorchPfaffian simulation libraries, the frameworks establish polynomial-time classical baselines capable of evaluating circuit architectures well into the MegaQuOp regime.
| Université de Sherbrooke Free-Fermion Benchmarking Frameworks |  |  | 
|---|---|---|
| Domain & Paper | Algorithms & Software | Scale & Benchmark Performance | 
| Combinatorial Optimization ( arXiv:2612.04502) | Majorana QAOA (γQAOA) & Majorana Mean Field (γMF) | MaxCut up to 105 vertices (2.5 × 109 gates); γMF leads Goemans-Williamson (GW) by up to 6.8% on dense graphs before local search, while GW leads after local-search post-processing. | 
| Quantum Machine Learning ( arXiv:2611.31458) | FermiML, NIF-Ising classifier, & MajoranaKaraoke translator | 31 classification configs, 16 regression configs, and 92-qubit text/image tasks (IMDb, AG News, CIFAR2, Fashion-MNIST); fermionic surrogates match or beat unrestricted QML baselines. | 
In the combinatorial optimization study, the Université de Sherbrooke team maps QAOA circuits into the Majorana fermion representation via a Jordan-Wigner transformation. Nearest-neighbor interactions execute as polynomial-time Gaussian matchgates, while non-local graph chords branch the state into a bounded superposition of fermionic Gaussian states. Using hyperplane rounding for readout, γQAOA reproduces exact QAOA on sparse small-world graphs, while γMF directly optimizes over Slater determinants to provide a scalable classical yardstick.
In the machine learning study, the researchers introduce an automated PennyLane plugin named MajoranaKaraoke that translates generic QML circuits into nearest-neighbor matchgate surrogates, alongside a trainable energy-based classifier (NIF-Ising) that avoids quadratic kernel-matrix scaling. Because fermionic counterparts tied or outperformed unrestricted parameterized quantum circuits (PQC) and quantum kitchen sinks (QKS) across standard benchmarks, the study concludes that empirical claims of quantum advantage must surpass matched free-fermion surrogates to prove reliance on classically intractable quantum resources.
Access the combinatorial optimization preprint here and the fermionic QML benchmarking preprint here.
