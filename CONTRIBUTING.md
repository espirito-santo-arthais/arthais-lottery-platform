# Contributing to Arthais Lottery

Thank you for your interest in contributing to the **Arthais Lottery** project.  
This document defines the standards, processes, and expectations for contributing to this monorepo.

By participating, you agree to follow these guidelines to ensure a healthy, secure, and sustainable open-source ecosystem.

---

## Project Philosophy

Arthais Lottery is designed as a **global, decentralized, and auditable lottery reference protocol**, combining Solana smart contracts, event-driven off-chain microservices, multi-jurisdiction compliance rules, and modern Web/Mobile interfaces.

Our priorities are:

* Transparency and cryptographic auditability
* Security-first engineering
* Technical excellence across all stacks
* Deterministic financial and tax-withholding logic
* Clear, open governance

---

## Official Language

**English is the official working language** of the Arthais Lottery project.

All of the following must be conducted in English:

* Documentation and Architecture Decision Records (ADRs)
* Issues and pull requests
* Commit messages and code comments
* Technical discussions

This ensures inclusivity and consistency across a global contributor base.

---

## Types of Contributions

We welcome contributions across all layers of the monorepo:

* **On-Chain (`contracts/`):** Solana smart contracts (Rust / Anchor) and program tests
* **Backend Services (`services/`):** Java (Spring Boot), Go, Python, and Node.js microservices
* **Frontend Applications (`apps/`):** Web (Next.js) and Mobile (React Native / Expo) clients
* **Shared Packages (`packages/`):** Event schemas (Kafka), SDKs, and shared types
* **Infrastructure (`infra/`):** Docker Compose, Kubernetes manifests, CI/CD pipelines, and observability dashboards
* **Documentation (`docs/`):** Guides, API specifications, and security reviews

---

## Contribution Workflow

1. Fork the repository
2. Create a feature or fix branch from `main` (e.g., `feat/solana-tax-vault`, `fix/kafka-consumer-offset`)
3. Make your changes following the standards of the affected stack
4. Add or update unit and integration tests
5. Ensure all local checks, linters, and test suites pass
6. Open a Pull Request with a clear description of the changes and motivation
7. Address review feedback promptly

Pull requests that do not follow this workflow may be rejected.

---

## Code Quality & Standards

All contributions must:

* Follow the idiomatic coding conventions for each language (Rust, Java, Go, Python, TypeScript)
* Include automated tests for new features and bug fixes
* Maintain deterministic and auditable behavior (especially for smart contracts, ledger entries, and tax calculation logic)
* Avoid breaking backward compatibility in Kafka event schemas or public APIs without explicit discussion
* Never commit secrets, private keys, wallet seed phrases, or real user data

Automated CI checks must pass before a pull request can be merged.

---

## Core Contributors & Maintainer Authority

Consistent, high-quality contributors may be invited to become **Core Contributors**, gaining broader repository access and participation in architectural decisions.

Project maintainers review pull requests, define technical priorities, enforce contribution standards, and reserve the right to limit or revoke contribution privileges in cases of Code of Conduct violations, security risks, or repeated low-quality submissions.

---

## Conduct & Community Standards

All contributors must adhere to the rules defined in [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).  
Harassment, abusive behavior, or bad-faith participation will not be tolerated.

---

## License

By contributing to Arthais Lottery, you agree that your contributions will be licensed under the project's **MIT License** (see [`LICENSE`](LICENSE)).

---

## Security Issues

Security vulnerabilities must **not** be reported via public issues or pull requests.  
Please follow the responsible disclosure instructions in [`SECURITY.md`](SECURITY.md).

---

## Final Notes

We value contributors who act with professionalism, rigor, and respect for open-source collaboration.  
Thank you for helping build Arthais Lottery.
