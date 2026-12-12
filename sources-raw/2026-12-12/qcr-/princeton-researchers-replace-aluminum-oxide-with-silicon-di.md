---
source: "Quantum Computing Report"
prefix: qcr-
title: "Princeton Researchers Replace Aluminum Oxide With Silicon Dioxide in Superconducting Josephson Junctions, Reaching 3.4 ms Lifetimes"
url: "https://quantumcomputingreport.com/princeton-researchers-replace-aluminum-oxide-with-silicon-dioxide-in-superconducting-josephson-junctions-reaching-3-4-ms-lifetimes/"
published: 2026-12-12
chars: 3227
truncated: false
extraction: full
---

Researchers at Princeton University have published a study (arXiv:2612.10230) demonstrating superconducting transmon qubits that replace conventional aluminum oxide (Al2O3) tunnel barriers and electrode surface oxides with silicon dioxide (SiO2). While Al2O3 native oxides host two-level system (TLS) defects that cause frequency dropouts and temporal coherence fluctuations near the Josephson junction, electron-beam-evaporated SiO2 in ultra-high vacuum (UHV) provides 30 times lower surface dielectric loss per nanometer than Al2O3 while preserving compatible junction transport characteristics and ambient air stability.
| Princeton SiO2 Josephson Junctions: Dielectric Loss, Qubit Coherence & TLS Metrics |  |  | 
|---|---|---|
| Evaluation Metric | Al-SiO2-Al / UHV SiO2 Result | Comparison / Baseline Benchmark | 
| Surface Dielectric Loss | 30x lower surface loss per nm than Al2O3 (1.1 × 10-4 loss tangent per 2.5 nm for UHV e-beam SiO2) | ~8x lower than Ta2O5 at 2.5 nm; PECVD SiO2 in HV shows ~1.6x higher C-O hydrocarbon signal and higher loss | 
| 12-Qubit Transmon Lifetime & Quality Factor | 1.5 × 107 mean Q (up to 2.1 × 107 single-qubit mean); 0.86 ms mean T1 and 3.42 ms peak T1 (Q = 2.8 × 107) | Maintains Q > 2.99 × 106 across all devices and times (vs. 51 Al2O3 transmons dropping below that level 2.4% of the time) | 
| Coherence Times & Junction Transport | 0.53 ms mean T2E (1.6 ms peak) and 0.23 ms mean T2R (0.66 ms peak); 105 nA critical current (347 nA/μm2) at 550 × 550 nm | 62 nA critical current (205 nA/μm2) for matched Al2O3 control junction; T2R independent of EJ/EC across 30 to 90 | 
| Flux-Tunable TLS Density (2 to 5 GHz) | 18.6 TLSs/GHz mean density; 3.2 TLSs/GHz above 1 kHz/μm2 (and <10-3 h-1 collision rate at 2 kHz/μV2 on qubit 5) | 3.1x lower than Al2O3 (58.1 TLSs/GHz); 8.2x lower above 1 kHz/μV2 (26.4 TLSs/GHz) and ~16x lower above 2 kHz/μV2 | 
In fabrication, the team deposited aluminum and SiO2 via shadow evaporation on tantalum-on-silicon (Ta-on-Si) transmons, incorporating a 50 mbar oxygen flow step to eliminate pinholes in the SiO2 layer and encapsulating the top electrodes with SiO2. Transmission electron microscopy (TEM), energy-dispersive X-ray spectroscopy (EDS), and X-ray photoelectron spectroscopy (XPS) confirmed replacement of the barrier oxide with SiO2, while current-voltage measurements across varying SiO2 thicknesses (1.5 to 3 nm) and overlap areas showed critical current densities compatible with standard transmon designs.
Swap spectroscopy across five flux-tunable transmons (two with Al2O3 junctions and three with SiO2 junctions) and six fixed-frequency transmons demonstrated lower TLS densities and reduced TLS collision rates in SiO2-junction devices, particularly for high-impact resonances that induce severe relaxation-rate excursions. Because the fabrication workflow replaces the junction oxidation step using standard vacuum deposition without requiring epitaxial lattice matching to exotic dielectrics, the authors note that SiO2 junctions can be integrated into existing superconducting processor manufacturing lines and paired with future materials such as alternative barrier dielectrics or metals.
Read the full preprint on arXiv here.
