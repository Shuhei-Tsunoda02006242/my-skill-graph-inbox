---
source: "The Quantum Insider"
prefix: tqi-
title: "Quobly Details a Full CMOS Platform For Silicon Quantum Processors"
url: "https://thequantuminsider.com/2026/12/18/quobly-details-a-full-cmos-platform-for-silicon-quantum-processors/"
published: 2026-12-18
chars: 6151
truncated: false
extraction: full
---

Insider Brief
- Quobly and STMicroelectronics presented a joint paper at IEDM 2026 detailing a platform that integrates silicon spin qubits and their control and readout electronics using a commercial semiconductor manufacturing process.
- The QSOI platform, built on STMicroelectronics’ 28-nanometer FD-SOI process, enabled Quobly to demonstrate qubit readout and single- and two-qubit gates on a single chip in September 2026.
- The paper outlines a dedicated cryogenic design kit and a pathway to adopting superconducting interconnects to reduce heat generation without redesigning the chip’s circuitry.
PRESS RELEASE — Quobly, a French quantum computing company developing industrially scalable quantum computers based on silicon spin qubits, presented a joint invited paper at the IEEE International Electron Devices Meeting (IEDM 2026) in San Francisco; co-signed with STMicroelectronics.
Co-authored with CEA-Leti and CROMA, presented by Franck Arnaud, Fellow, R&D Director and Quantum Technology Architect at STMicroelectronics, the paper is entitled “28FDSOI-Based Qubit/Logic Architecture for Quantum Chip Compatible with 300mm-Fab”.
The paper builds on Quobly’s results and details the platform behind them:
- QSOI®, Quobly’s quantum technology developed with STMicroelectronics on ST’s commercial 28nm FD-SOI process: a full CMOS platform for quantum processor unit (QPU) design, manufactured on 300mm wafers.
- September 2026 results: Quobly demonstrated the three fundamental operations of a silicon spin-qubit quantum computer, namely qubit readout, single-qubit gates and two-qubit gates, on a single QSOI® chip manufactured in STMicroelectronics’ Crolles fab (Grenoble, France).
- IEDM paper: co-integration of qubits and CMOS electronics, a cryogenic design kit and a path to superconducting interconnects.
QSOI® adapts a commercial process to silicon qubits and their control electronics
QSOI® builds on STMicroelectronics’ commercial 28nm FD-SOI manufacturing process. Three process adaptations were introduced so that quantum dots can be fabricated alongside CMOS logic devices: triple gate oxide, dual contacted poly pitch, and a dedicated contact forming the exchange gate between quantum dots, which controls the coupling between neighbouring qubits used for two-qubit operations. The platform uses purified silicon-28 wafers.
The paper reports a single-qubit demonstration on the platform: Rabi oscillations were observed on individual electron spins, driven by an RF antenna integrated on the chip. FD-SOI back-bias also improves the contrast of the qubit readout signal.
A dedicated cryogenic design kit, covering all required devices including passives, was used to design a QPU circuit integrating multiplexed qubit control, an RF antenna for spin manipulation and readout.
The platform prepares the move to superconducting interconnects
High-frequency signals running through copper interconnects, including those driving the qubits through the integrated RF antenna, generate heat, while qubits must operate at extremely low temperatures. Superconducting interconnects would limit this dissipation. According to the paper, QSOI®’s single-chip architecture means this transition would not require changes to circuit schematics, layout or device models: only the parasitic parameters of the interconnect layers would need to be redefined. Multi-die architectures would instead require additional superconducting processes, including hybrid bonding, interposers and through-silicon vias.
“With QSOI®, we are bringing together silicon spin qubits and their control and readout electronics on a platform built on ST’s commercial 28nm FD-SOI technology and manufactured on 300mm wafers. By combining device co-integration with a dedicated cryogenic design kit, we are establishing a semiconductor technology foundation for increasingly complex quantum processors. This work illustrates how ST’s technology and manufacturing capabilities can help address one of quantum computing’s key challenges: moving from individual quantum devices toward integrated architectures designed for scale,” said Franck Arnaud, Fellow, R&D Director and Quantum Technology Architect at STMicroelectronics.
“Scaling silicon spin qubit processors means developing the qubits and the electronics around them as one architecture. This paper shows these functions can be co-integrated on a commercial semiconductor platform, and that the architecture is ready for the next steps in interconnect technology,” said Tristan Meunier, co-founder and Chief Scientific Officer of Quobly.
You're in. Check your inbox for a welcome email.
Matt Swayne
Get the latest research, company news, and market intelligence every week.
MENTIONED IN THE ARTICLE
Quobly, formerly Siquance, was founded in 2022 to develop and commercialize a universal large-scale quantum computer using proven semiconductor-industry processes. Quobly specializes in silicon-based quantum computing, focusing on scalable quantum processors. It develops silicon spin qubit QPUs using FD‑SOI semiconductor manufacturing to address challenges such as high‑complexity simulations in energy systems, drug discovery, and materials. It emphasizes industrial manufacturability and cost efficiency, working with RTOs and semiconductor partners (e.g., CEA‑Leti, CNRS, STMicroelectronics) to deliver fault-tolerant quantum systems capable of tackling real-world problems now intractable for classical supercomputers.
STMicroelectronics, founded in 1987, is a global integrated device manufacturer acting as a component supplier for aerospace, data center, and automotive applications. Leveraging radiation-hardened BiCMOS technology, ST supplies custom-made chips and phased-array antennas enabling global low-Earth orbit (LEO) satellite communications. They are also pioneering optical photonics tech for next-generation orbital data centers and cloud computing.
CEA-Leti is a French public applied-research lab (under CEA Tech) in Grenoble, specializing in micro/nanotechnologies, electronics, photonics, and integration, operating as a bridge between fundamental research and industrial deployment.
