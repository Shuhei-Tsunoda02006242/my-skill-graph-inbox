---
source: "Quantum Computing Report"
prefix: qcr-
title: "German Industry Association DIVQSec Publishes Position Paper Advocating Phased Hybrid PQC and QKD Deployment"
url: "https://quantumcomputingreport.com/german-industry-association-divqsec-publishes-position-paper-advocating-phased-hybrid-pqc-and-qkd-deployment/"
published: 2026-12-19
chars: 2319
truncated: false
extraction: full
---

The German Industry Association for Quantum Security (DIVQSec) has released a 12-page position paper, PQC und QKD im hybriden Verbund: der nächste Schritt für quantensichere Kommunikation, recommending a phased, crypto-agile hybrid deployment of classical cryptography, post-quantum cryptography (PQC), and quantum key distribution (QKD) to safeguard long-term communications. Authored by specialists from Adva Network Security, BearingPoint, Bundesdruckerei, BWI, dacoso, evolutionQ, KEEQuant, OHB System, Quantum Optics Jena, Rohde & Schwarz, and TÜV Informationstechnik, the assessment frames PQC and QKD as complementary rather than competing layers grounded in distinct security assumptions.
As an immediate baseline against harvest-now, decrypt-later attacks, DIVQSec advises organizations to migrate urgently to standardized PQC algorithms, referencing NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA), and ISO/IEC 18033-2 (FrodoKEM) alongside AES-256 symmetric encryption and German BSI TR-02102-1 guidelines. Because QKD provides physical-layer key exchange based on the no-cloning theorem rather than computational hardness, the paper notes that QKD should always be deployed in tandem with PQC for authentication and combined via hybrid key derivation so that an attacker would have to compromise both a mathematical assumption and a physical implementation simultaneously.
Addressing practical deployment trade-offs, the consortium notes that while PQC integrates broadly into software and application layers using existing classical side-channel protections and certification frameworks, QKD requires dedicated optical hardware, trusted-node security controls over long distances, and ongoing standardization under initiatives such as ISO/IEC 23837 and European certification projects including QuNET+BlueCert and NOSTRADAMUS. For high-assurance backbone and data center interconnects carrying long-lived confidential data, DIVQSec concludes that modern QKD networks offer an independent secondary defense layer complementing mandatory PQC adoption.
Read DIVQSec’s announcement here and download the full German-language position paper (PDF) here. For QCR’s related coverage of Germany’s quantum communication ecosystem, see our report on Germany’s €9.08 million OrQa umbrella consortium here.
