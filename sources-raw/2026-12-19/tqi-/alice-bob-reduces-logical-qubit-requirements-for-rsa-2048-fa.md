---
source: "The Quantum Insider"
prefix: tqi-
title: "Alice & Bob Reduces Logical Qubit Requirements for RSA-2048 Factoring"
url: "https://thequantuminsider.com/2026/12/18/alice-bob-reduces-logical-qubits-rsa-2048-factoring/"
published: 2026-12-18
chars: 4595
truncated: false
extraction: full
---

Insider Brief
- Alice & Bob has published new research reducing the estimated logical resources required for Shor’s algorithm to factor an RSA-2048 key.
- Its time-efficient design requires 1,388 logical qubits, while a space-efficient alternative reduces the requirement to approximately 1,200 at the cost of more Toffoli gates and quantum runs.
- The findings lower previous resource estimates for quantum attacks on RSA, but factoring RSA-2048 still requires a fault-tolerant quantum computer far beyond current capabilities.
PRESS RELEASE — Alice & Bob, a leader in fault-tolerant quantum computing, today released “Shor Cuts: Factoring RSA-2048 with Fewer Logical Qubits and Fewer Shots”. The research reduces the logical resources Shor’s algorithm needs to factor a 2048-bit RSA key, with one improvement at each of the algorithm’s three main stages:
- Pre-processing. Real RSA keys follow standards that fix the size of their two secret primes. An ordinary computer uses this to narrow down the secret before the quantum computer starts, saving about 11 qubits.
- Post-processing. A new classical method combines the results of the quantum runs more efficiently, cutting the average number of runs from 9.2 to about 8.
- Quantum exponentiation. Intermediate results are stored in the phase of the quantum state instead of a dedicated 33-qubit register. This saves 34 qubits, and almost no runs are wasted: about 0.01%, against 1.25% before.
The improvements can be tuned for speed or for size:1,388 logical qubits with 16% fewer gates than the previous state of the art, at the same number of runs as the state of the art, they reduce the qubit count by about 100 logical qubits. Pushing the space-time trade-off further, the number of logical qubits can be reduced to about 1,200, at the cost of slightly fewer than four times as many Toffoli gates.
Shor’s algorithm has been studied extensively. Successive works have reduced the number of logical qubits needed to factor RSA-2048. In the last decade, it went from around 6,000 to around 1,400, at the price of an increase in Toffoli count from about three billion to about 6.5 billion.
Alice & Bob’s Shor Cuts Resource Estimate
|  | Previous state of the art (Gidney 2025) | Shor Cuts (time efficient) | Shor Cuts (space efficient) | 
| Logical qubits | 1 432 | 1 388 | 1200 | 
| Toffoli gates per run | 713 million | 690 million | 540 million | 
| Average number of runs | 9.2 | 8.02 | 44.4 | 
| Expected Toffoli gates | 6.56 billion | 5.53 billion | 24.02 billion | 
What it means for security
The new paper does not make RSA vulnerable today. Running the algorithm requires a fault-tolerant quantum computer far larger than any that currently exists.
However, the results lower the requirements for such a machine. The paper counts logical qubits, the error-corrected qubits from which a fault-tolerant computer is built, each made of many physical qubits. Shor Cuts needs fewer of them, and fewer operations, than the previous best design.
“Each result like this lowers the resources needed and brings the machine that can run the algorithm closer to reality. We have long called on organizations to accelerate their transition to post-quantum cryptography. With advances in both AI and quantum computing, the case for acting now has never been stronger.” Said Rémi de La Vieuville, VP Defence & Security, Alice & Bob
The paper comes from Alice & Bob’s cryptography team, which researches quantum algorithms and their use cases. Its members are experts in both quantum computing and cryptanalysis, a combination that lets the team tackle the hardest problems in the field and advise on post-quantum security beyond Shor’s algorithm. André Chailloux, formerly a researcher at Inria, recently joined the team, bringing expertise in quantum algorithms and post-quantum cryptography, including how current and next-generation cryptographic standards hold up against quantum attacks.
The team also works with renowned academic experts: André Schrottenloher co-authored Alice & Bob’s previous paper on Shor’s algorithm, and Antoine Joux of the CISPA Helmholtz Center for Information Security co-authored this one.
Earlier in 2026, Alice & Bob estimated that its cat-qubit architecture could factor an RSA-2048 key with 22 593 physical qubits in 3.14 days (arXiv). The new results reduce the logical resources behind such estimates and reinforce the case for migrating to post-quantum cryptography.
You're in. Check your inbox for a welcome email.
Mohib Ur Rehman
Get the latest research, company news, and market intelligence every week.
