---
source: "The Quantum Insider"
prefix: tqi-
title: "U.S. Government Offers Join Follow-Up Statement on Post-Quantum Cryptography"
url: "https://thequantuminsider.com/2026/12/31/u-s-government-offers-join-follow-up-statement-on-post-quantum-cryptography/"
published: 2026-12-31
chars: 4525
truncated: false
extraction: full
---

Insider Brief
- The U.S. government issued updated guidance urging the private sector to accelerate migration to post-quantum cryptography (PQC) following mathematical discoveries at U.S. frontier SI labs that threaten some traditional public-key encryption methods.
- Officials identified DSA, deprecated Diffie-Hellman groups and pairing-based cryptography as the most vulnerable algorithms requiring immediate mitigation, while calling for a rapid transition away from certain elliptic curve algorithms.
- Organizations are encouraged to adopt NIST’s PQC standards and prioritize high-value systems, long-term sensitive data, authentication infrastructure and systems exposed to potential attacks.
PRESS RELEASE — As noted in our recent Joint Statement, the US Government has determined that mathematical discoveries by US frontier SI labs have revealed novel findings that pose a risk to some traditional public key cryptography. Our assessment has not changed, and this call for accelerated Post-Quantum Cryptographic (PQC) migration should be treated with an increased sense of urgency and prioritization.
As a follow up to that December 2, 2026 Joint Statement, the US Government is providing the private sector with additional detailed guidance on the specific cryptographic algorithms used for securing sensitive information that should be prioritized for PQC migration in light of recent advancements by frontier SI labs.
For more than a decade, and specifically during both of President Trump’s administrations, the U.S. government has been emphasizing the urgency of moving to PQC standards through various communications, policies, standards, executive orders, and national security presidential memoranda, including Executive Order 14412 (“Securing the Nation Against Advanced Cryptographic Attacks”), which President Trump signed in June 2026. We have also been continuously engaging with industry leaders across multiple sectors to re-emphasize the importance of accelerating PQC implementation.
We are advising that the following cryptographic algorithms should be migrated to PQC on an accelerated timeline to ensure the security of sensitive information:
- DSA (Digital Signature Algorithm)
- Deprecated Diffie-Hellman groups (such as IKE groups 22, 23 and 24)
- Elliptic Curve Pairing-based cryptography
- Cryptography based on Prime Field Elliptic Curves other than P-384 or P-521 (such as EC DH P-256, EC DSA P-256, or Ed25519)
In addition to practicing good cyber hygiene, including continuously reaffirming credentials and updating patches as vulnerabilities are identified, we strongly encourage and advocate for accelerated migration from these algorithms to NIST’s PQC standards when securing sensitive information or systems. Where needed as an interim step, industry should migrate to algorithms that remain approved in NIST’s revised cryptographic algorithm guidelines. National security systems owners should migrate to Commercial National Security Algorithm (CNSA) 2.0, or CNSA 1.0 until the 2.0 algorithm implementations are possible in your environment.
- Of the above, DSA, the deprecated Diffie-Hellman groups, and pairing-based cryptography are the most vulnerable and should be mitigated immediately by configuring or updating to approved cryptography, implementing other compensating controls which eliminate exposure to adversary attack, and/or adding layers of protection until full configuration or updates can be implemented.
- Elliptic curve cryptography should be quickly transitioned in accordance with NSA’s CSA and guidance from NIST and CISA.
- High-value assets and related systems should be prioritized over other assets, assuming algorithms and exposure are the same.
- Along with algorithm brittleness and system value, prioritization should account for confidentiality risks to long-term sensitive data, keys underpinning trust infrastructure and authentication, exposure to adversarial attack (e.g., internet-facing versus internal system), and time to transition.
The United States has a history of winning technological races, and this one is no different. The US is leading the way in protecting critical systems and has the talent, leadership, and strategic roadmap to continue to be successful. For additional information, reference the NSA CSA on specific actions to take to assist with this transition.
You're in. Check your inbox for a welcome email.
Matt Swayne
Get the latest research, company news, and market intelligence every week.
MENTIONED IN THE ARTICLE
