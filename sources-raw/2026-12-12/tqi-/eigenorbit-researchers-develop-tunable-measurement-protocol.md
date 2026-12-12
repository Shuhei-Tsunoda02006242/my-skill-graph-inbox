---
source: "The Quantum Insider"
prefix: tqi-
title: "EigenOrbit Researchers Develop Tunable Measurement Protocol for Quantum Reservoir Computing"
url: "https://thequantuminsider.com/2026/12/11/eigenorbit-tunable-measurement-protocol-quantum-reservoir-computing/"
published: 2026-12-11
chars: 5526
truncated: false
extraction: full
---

Insider Brief
- EigenOrbit researchers have introduced a tunable measurement protocol for online quantum reservoir computing that adjusts measurement back-action to improve how quantum reservoirs retain information.
- In simulations, the tilted-reset protocol at φ = π/2 achieved a short-term memory capacity of 2.36, compared with 1.62 for amplitude damping and 0.96 for phase damping.
- Tests on IBM‘s ibm_marrakesh processor also showed higher measured memory capacity for tilted resets, although the hardware results fell below the team’s calibration-based noise model.
PRESS RELEASE — Researchers at EigenOrbit have published a measurement protocol for online quantum reservoir computing that turns measurement back-action into a setting that can be tuned. The paper, Shaping measurement back-action in online quantum reservoir computing, by Laia Domingo, Olga Tsurkan and Asel Sagingalieva, is available on arXiv at https://arxiv.org/abs/2612.15267, and the code, numerical results and raw hardware records are open source.
In quantum reservoir computing, a quantum system processes a stream of inputs through its natural dynamics, and only a linear model on its outputs is trained. In the online version the reservoir keeps running between inputs and is measured at every step, so each readout also changes the state that holds the memory of earlier inputs. Weak measurements through ancilla qubits leave phase damping behind, which drives the memory qubits towards a fully mixed state, and resetting the qubits that click (amplitude damping) keeps them purer while erasing part of the stored information.
In the EigenOrbit protocol, a reservoir qubit is rotated by an angle φ whenever its ancilla returns 1. The rotation is unitary, so the outcome probabilities of that measurement are the same for every φ, and what changes is the state the reservoir carries into the next step. At φ = 0 the protocol gives phase damping, at φ = π amplitude damping, and the angles in between give what the authors call tilted resets. The rotation can be applied through classical feed-forward or coherently, with the ancilla acting as a control before it is measured.
The paper derives the resulting quantum channel and its effect on purity, and introduces a measure of Pauli spreading, which tracks how back-action redistributes information between components of the qubit state. The authors compare it with population forgetting, the share by which one read reduces the stored population signal, and their results suggest that the most memory comes from a balance of the two.
Results in simulation
The results are for a six-qubit Ising reservoir at 10 000 shots per measurement basis, averaged over 10 random reservoir instances.
- The tilted reset at φ = π/2 reached a short-term memory capacity of 2.36, against 1.62 for amplitude damping and 0.96 for phase damping.
- Amplitude damping needs an estimated 4 to 7 times more shots to match the tilted reset on four tasks: short-term memory, the NARMA-10 benchmark, Santa Fe laser forecasting and a human respiration signal.
- The tilted reset scored highest of the tested readouts on all four tasks; on NARMA-10 the gain is modest and comparable to phase damping within the uncertainty.
- A six-node classical echo state network still scores higher on all four tasks at 10 000 shots, and the tilted reset reaches or exceeds it with 100 000 to 1 000 000 shots.
- An analog Ising reservoir and its Trotterized circuit reached nearly the same memory, while random circuits kept less than a third of it at 10 000 shots and 60 to 70% of it with exact features. The authors relate this to scrambling, which moves information into more complex correlations that are harder to recover through local measurements.
Results on IBM hardware
On IBM‘s ibm_marrakesh, a Heron r2 processor, the team ran the short-term memory task on one reservoir instance at 10 000 shots, with three memory qubits read through ancillas. The measured memory capacity was 0.90 for the tilted reset, 0.71 for amplitude damping and 0.01 for phase damping. The advantage of the tilted reset over amplitude damping, 0.19 ± 0.06, was positive in 299 of 300 bootstrap resamples of the recorded shots. The measured values came in below a noise model built from that day’s calibration (1.61 for the tilted reset, 1.10 for amplitude damping), and the authors name extra dephasing from repeated mid-circuit measurements and resets, leakage and time-dependent fluctuations as possible causes.
Next steps
The protocol adds control without changing the reservoir’s evolution or what the measurements read, so it fits hybrid digital-analog reservoirs, in which native analog dynamics are combined with simple digital operations around the measurements. The authors point to time-series problems such as energy and market forecasting and predictive maintenance.
Code and library
The weak readout with tilted resets is part of eigenkit 1.4.0, EigenOrbit’s open-source Python library (Apache 2.0): a tilted reset is set with a single phi parameter, and the same code runs in simulation or on IBM hardware. A notebook in the paper’s repository reproduces its figures and tables in about a minute.
Links
- eigenkit: https://go.eigenorbit.com/kit-n1211
- Paper: https://arxiv.org/abs/2612.15267
- Code, data and hardware records: https://github.com/eigenorbit/conditional-backaction-qrc
You're in. Check your inbox for a welcome email.
Topics
Mohib Ur Rehman
Get the latest research, company news, and market intelligence every week.
