---
source: "Quantum Computing Report"
prefix: qcr-
title: "Quantum eMotion Lists eShield-Q Post-Quantum VPN Gateway on AWS Marketplace and Google Cloud Marketplace"
url: "https://quantumcomputingreport.com/quantum-emotion-lists-eshield-q-post-quantum-vpn-gateway-on-aws-marketplace-and-google-cloud-marketplace/"
published: 2026-12-11
chars: 3730
truncated: false
extraction: full
---

Montreal-based cybersecurity provider Quantum eMotion Corp. (QeM) (NYSE American: QNC; TSXV: QNC; FSE: 34Q0) has announced the commercial availability of its eShield-Q VPN Gateway on both AWS Marketplace and Google Cloud Marketplace, with a Microsoft Azure Marketplace listing expected to follow. First introduced on November 10, 2026 as a network-boundary extension to Quantum eMotion’s eShield-Q Hardened Container Images and SecureKey Crypto Library, the virtual appliance provides post-quantum IPsec VPN and stateful/stateless Layer 2 to 4 firewall capabilities for site-to-site, remote-access, and multi-cloud environments without requiring application code modifications.
| Quantum eMotion eShield-Q VPN Gateway: Cryptographic & Cloud Marketplace Specifications |  |  | 
|---|---|---|
| Capability Dimension | Technical & Cryptographic Implementation | Deployment & Licensing Details | 
| Post-Quantum Key Exchange & Authentication | Hybrid post-quantum IKEv2 using NIST ML-KEM (up to ML-KEM-1024), Post-Quantum Preshared Keys (PPK), and ML-DSA-87 / SLH-DSA peer certificates for CNSA 2.0 alignment | Protects site-to-site IPsec tunnels and EAP-TLS/RADIUS remote-access connections against harvest-now, decrypt-later interception | 
| Runtime Key & Entropy Architecture | SecureKey in-memory key encryption (OpenSSL 3 provider listed under NIST FIPS 140-3 Implementation Under Test since July 2026), confidential computing isolation, and optional eFlux-Q entropy | Secures active session keys in memory alongside separated management, WAN, and LAN interfaces with deny-by-default traffic policy | 
| AWS Marketplace Listing | 64-bit x86 Amazon Machine Image (AMI, version 3.1) deployed on Amazon EC2 instances (c-, m-, r-, d-, and g-series) | Hourly usage-based billing starting at $0.16/hour (c5.2xlarge) and $0.32/hour (recommended c6i.4xlarge), plus AWS infrastructure charges | 
| Google Cloud Marketplace Listing | x86_64 Google Compute Engine single-VM deployment with Terraform modules, web console, OpenAPI REST API, Python SDK, and SSH/serial CLI | Default software usage fee of $116.80/month (~$316.61/month estimated total with an 8-vCPU n2d-standard-8 VM and 20 GB SSD) | 
Whereas conventional VPN gateways leave active session keys exposed in system memory during packet processing, eShield-Q VPN Gateway pairs network-layer post-quantum cryptography with Quantum eMotion’s SecureKey runtime protection and confidential computing support to isolate cryptographic material while in use. Organizations can optionally connect the gateway under a separate license to Quantum eMotion’s Quantum Entropy Service (powered by its eFlux-Q entropy source) to seed cryptographic keys and protocol nonces, while managing fleet policies through role-based access control, multi-factor authentication, mutual-TLS APIs, and cryptographically verified updates.
The marketplace listings follow November 5, 2026 joint vendor-assessment guidance from the U.S. Cybersecurity and Infrastructure Security Agency (CISA), the National Security Agency (NSA), and the Australian Signals Directorate’s Australian Cyber Security Centre (ASD’s ACSC) advising procurement teams to verify post-quantum readiness in network infrastructure.
Read Quantum eMotion’s December 10 marketplace announcement here, its November 10 eShield-Q Gateway introduction here, and view the product listings on AWS Marketplace here and Google Cloud Marketplace here.
Related QCR coverage includes our reports on Quantum eMotion’s Post-Quantum Cryptography Modernization Practice following its Plurilock acquisition here, NIST SP 800-90B entropy source validation submission here, and initial launch of the eShield-Q runtime cryptographic protection platform here.
