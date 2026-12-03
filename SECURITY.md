# Security Policy

## Overview

**Arthais Lottery** is a multi-language decentralized lottery protocol and distributed systems architecture comprising Solana smart contracts, off-chain backend microservices, event streaming infrastructure, and Web/Mobile client applications.  

Security is a **top priority**, especially given the cryptographic, deterministic, and cross-border financial logic implemented across the platform.

This document outlines supported versions, security boundaries, and responsible vulnerability disclosure procedures.

---

## Reporting a Vulnerability

**Do NOT report security vulnerabilities through public GitHub issues, pull requests, or discussions.**

If you discover a potential security issue, please report it privately using GitHub's **Private Vulnerability Reporting** feature (under the **Security** tab of this repository) or by contacting the repository maintainer directly.

Please include as much of the following information as possible:

* A clear description of the vulnerability and its potential impact
* Affected components, packages, or services (e.g., `contracts/`, `services/core-ledger-java`, `apps/mobile`)
* Step-by-step instructions or a proof-of-concept (PoC) to reproduce the issue
* Any suggested mitigations or patches (optional)

---

## Scope of Security Issues

Security issues within the scope of this repository include, but are not limited to:

### On-Chain / Solana Smart Contracts (`contracts/`)

* Reentrancy, cross-program invocation (CPI) exploits, or PDA seed collisions
* Integer overflows, underflows, or precision loss in prize/tax calculations
* Missing signer or owner validation checks
* VRF / randomness oracle manipulation
* Unauthorized access to treasury or tax-escrow vaults

### Off-Chain Microservices & Messaging (`services/` & `packages/`)

* Authentication, authorization, or wallet signature verification flaws
* Ledger reconciliation discrepancies or non-deterministic state transitions
* Kafka event spoofing, replay attacks, or schema injection
* SQL/NoSQL injection vulnerabilities
* Unauthorized data exposure or integrity tampering in the statistical audit engine

### Client Applications (`apps/web` & `apps/mobile`)

* Insecure wallet connection handling (Wallet Adapter / Mobile Wallet Adapter)
* Transaction payload tampering before signing
* Cross-Site Scripting (XSS) or sensitive data leakage in local storage

### Infrastructure & Supply Chain (`infra/` & `.github/`)

* Secrets, API keys, or private key exposure
* Container, Kubernetes, or CI/CD pipeline misconfigurations
* Malicious or vulnerable third-party dependencies

---

## Response Process

Once a private security report is received:

1. **Acknowledgment:** The maintainer will acknowledge receipt of your report within **72 hours**.
2. **Triage & Assessment:** The issue will be reproduced, evaluated for severity, and assigned a remediation plan.
3. **Remediation:** A fix or mitigation will be developed and tested privately.
4. **Disclosure:** A patch will be released, and public disclosure will occur only **after** remediation is complete.

---

## Coordinated Disclosure & Safe Harbor

We strongly encourage **coordinated disclosure**. Please allow reasonable time to investigate and resolve the issue before making any public statements.

We consider security research conducted in good faith against local environments or public testnets (Solana Devnet/Testnet) in accordance with this policy to be authorized, and we will not pursue legal action against researchers who follow these guidelines.

---

## Final Notes

If you are unsure whether an issue constitutes a security vulnerability, **err on the side of caution and report it privately**.

Thank you for helping keep the Arthais Lottery ecosystem secure.
