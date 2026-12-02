# Arthais Lottery

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Solana](https://img.shields.io/badge/Blockchain-Solana%20(Anchor)-14F195?logo=solana&logoColor=black)](contracts/)
[![Java](https://img.shields.io/badge/Core%20Ledger-Java%2021%20%7C%20Spring%20Boot-ED8B00?logo=openjdk&logoColor=white)](services/core-ledger-java/)
[![Go](https://img.shields.io/badge/Indexer-Go%201.22+-00ADD8?logo=go&logoColor=white)](services/chain-indexer-go/)
[![Python](https://img.shields.io/badge/Audit%20%26%20RAG-Python%203.11+-3776AB?logo=python&logoColor=white)](services/audit-analytics-python/)
[![Node.js](https://img.shields.io/badge/API%20Gateway-Node.js%20%7C%20TypeScript-339933?logo=nodedotjs&logoColor=white)](services/api-gateway-node/)
[![Kafka](https://img.shields.io/badge/Event%20Streaming-Apache%20Kafka-231F20?logo=apachekafka&logoColor=white)](infra/)
[![Web3](https://img.shields.io/badge/Web3-Metaplex%20%7C%20IPFS%20%7C%20VRF-9945FF?logo=web3dotjs&logoColor=white)](contracts/)


**Arthais Lottery** is a global, open-source, decentralized lottery protocol and distributed systems reference architecture built on the **Solana** blockchain (Devnet/Testnet).

Designed as a production-grade polyglot monorepo, the platform bridges deterministic on-chain execution with an event-driven off-chain microservices ecosystem—featuring multi-jurisdiction programmable tax withholding, cryptographic draw auditability, combinatorial ticket generation, conversational RAG transparency, and cross-platform Web and Mobile clients.

> **Note:** This project is an open-source reference implementation designed for local development and public test networks (Solana Devnet/Testnet). It does not process real-world fiat currency, custody user funds, or store personally identifiable information (PII).

---

## Table of Contents

- [Core Features](#core-features)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Monorepo Structure](#monorepo-structure)
- [Event-Driven Data Flow](#event-driven-data-flow)
- [Getting Started](#getting-started)
- [Governance & Security](#governance--security)
- [License](#license)

---

## Core Features

### On-Chain Protocol (`contracts/`)
* **Automated Draw Pools:** Immutable Solana smart contracts (Rust / Anchor) managing pool lifecycles, ticket pricing, entry windows, and prize distribution in native SOL or SPL Tokens.
* **Verifiable Randomness (VRF):** Cryptographically verifiable random number generation ensuring tamper-proof, auditable draw outcomes.
* **Multi-Jurisdiction Programmable Tax Withholding:** Atomic on-chain settlement during prize claims (`claim_prize`). Based on configurable jurisdiction policies (`ISO 3166-1 alpha-2` codes, exemption thresholds, and basis-point rates), smart contracts automatically split payouts between the winner's wallet and a segregated jurisdiction tax-escrow vault PDA.
* **Non-Custodial Execution:** Zero human custody of pool funds; all prize claims and protocol fees are settled directly via Program Derived Addresses (PDAs).

### Off-Chain Microservices & Intelligence (`services/`)
* **High-Throughput On-Chain Indexer (`chain-indexer-go`):** Real-time Solana RPC/WebSocket listener built in Go that ingests confirmed program logs, deduplicates events via Redis, and publishes normalized domain events to Apache Kafka.
* **Core Ledger & Multi-Jurisdiction Governance (`core-ledger-java`):** Enterprise Java 21 / Spring Boot service backed by PostgreSQL. Maintains a double-entry deterministic ledger reconciling on-chain state with off-chain records, enforces anti-sybil/rate-limiting compliance policies, and manages jurisdiction tax parameters.
* **Statistical Audit, Combinatorics & RAG Engine (`audit-analytics-python`):**
  * **Cryptographic Audit Receipts:** Generates signed JSON/PDF draw and tax-withholding verification receipts stored in MinIO (S3-compatible object storage) with searchable metadata in MongoDB.
  * **Statistical Fairness Verification:** Executes classical statistical distribution tests (e.g., Chi-Square uniformity checks) across historical draw results.
  * **Combinatorial Wheel Generator:** Mathematical covering-design engine allowing players to input preferred numbers and generate optimized ticket combinations under statistical balance constraints.
  * **Transparency & Audit RAG Assistant:** Retrieval-Augmented Generation interface (LangChain + `pgvector`) indexed over protocol rules and public draw receipts, enabling users to query draw proofs and tax calculations in natural language.
* **Real-Time API Gateway (`api-gateway-node`):** Node.js / TypeScript BFF (Backend-for-Frontend) exposing REST/GraphQL endpoints and WebSocket streams for live pool updates, backed by Redis caching.

### Client Applications (`apps/`)
* **Web Application (`apps/web`):** Built with Next.js (App Router), TypeScript, Tailwind CSS, and Solana Wallet Adapter (supporting Phantom, Solflare, and Backpack).
* **Mobile Application (`apps/mobile`):** Built with React Native and Expo, integrating the **Solana Mobile Stack (Mobile Wallet Adapter)** and deep-linking protocols for native mobile wallet signing.

---

## System Architecture

```text
+-----------------------------------------------------------------------------------+
|                                CLIENT APPLICATIONS                                |
|           Web App (Next.js + Wallet Adapter) / Mobile App (Expo + MWA)            |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          |
                     +--------------------+--------------------+
                     |                                         |
                     | (Direct Tx Signing)                     | (REST / WebSockets)
                     v                                         v
+-----------------------------------------+   +-------------------------------------+
|        SOLANA BLOCKCHAIN (Devnet)       |   |      API GATEWAY (Node.js / TS)     |
|  - Lottery Pool & Ticket PDAs           |   |      - Redis Cache & Rate Limit     |
|  - VRF Oracle Integration               |   +------------------+------------------+
|  - Atomic Tax Withholding Vault PDAs    |                      |
+--------------------+--------------------+                      |
                     |                                           |
                     | (RPC / WebSocket Logs)                    |
                     v                                           |
+-----------------------------------------+                      |
|      CHAIN INDEXER (Go + Redis)         |                      |
+--------------------+--------------------+                      |
                     |                                           |
                     | (Domain Events)                           |
                     v                                           v
+-----------------------------------------------------------------------------------+
|                          APACHE KAFKA (Event Backbone)                            |
|     Topics: ticket.purchased / draw.settled / prize.claimed | tax.withheld        |
+--------------------+-------------------------------------------+------------------+
                     |                                           |
                     |                                           |
                     v                                           v
+-----------------------------------------+   +-------------------------------------+
|   CORE LEDGER & COMPLIANCE (Java 21)    |   |  AUDIT, COMBINATORICS & RAG (Python)|
|   - Spring Boot + PostgreSQL (Ledger)   |   |  - MongoDB (Draw Metadata)          |
|   - Jurisdiction Tax Rules & Policies   |   |  - MinIO / S3 (Signed Receipts)     |
|   - pgvector (Embeddings Store)         |   |  - Combinatorial Wheel & RAG Engine |
+--------------------+--------------------+   +------------------+------------------+
                     |                                           |
                     |                                           |
                     +--------------------+----------------------+
                                          |
                                          |
                                          v
                     +-------------------------------------------+
                     |               OBSERVABILITY               |
                     |   OpenTelemetry -> Prometheus -> Grafana  |
                     +-------------------------------------------+
```

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Blockchain / Smart Contracts** | Solana, Rust, Anchor Framework, SPL Token |
| **Backend Services** | Java 21 (Spring Boot 3), Go 1.22+, Python 3.11+ (FastAPI), Node.js 20+ (TypeScript) |
| **Event Streaming** | Apache Kafka, Avro / JSON Schema |
| **Databases & Storage** | PostgreSQL (+ `pgvector`), MongoDB, Redis, MinIO (S3-Compatible Object Storage) |
| **AI / Audit Retrieval** | LangChain, Classical Statistical Analysis (`SciPy`, `NumPy`) |
| **Frontend (Web & Mobile)** | Next.js, React Native (Expo), Tailwind CSS, Solana Wallet Adapter, Solana Mobile Stack (MWA) |
| **Observability & DevOps** | OpenTelemetry, Prometheus, Grafana, Docker, Docker Compose, GitHub Actions |

---

## Monorepo Structure

```text
arthais-lottery-platform/
├── .github/
│   └── workflows/                  # CI/CD pipelines, multi-language linters, and test suites
├── contracts/                      # Solana programs (Rust / Anchor) and integration tests
├── services/
│   ├── core-ledger-java/           # Java 21 / Spring Boot: ledger, compliance, jurisdiction tax rules
│   ├── chain-indexer-go/           # Go: Solana RPC/WS event ingestion and Kafka producer
│   ├── audit-analytics-python/     # Python: receipts, statistical checks, combinatorics, and RAG
│   └── api-gateway-node/           # Node.js / TypeScript: REST/WS API gateway and BFF
├── apps/
│   ├── web/                        # Next.js web application
│   └── mobile/                     # React Native (Expo) mobile application
├── packages/
│   ├── event-schemas/              # Shared Kafka event contracts (Avro / JSON Schema)
│   └── shared-types/               # Shared TypeScript interfaces and Solana client utilities
├── infra/
│   ├── docker-compose.yml          # Local stack: Kafka, Postgres, Mongo, Redis, MinIO, Grafana
│   ├── kafka/                      # Topic definitions and configuration scripts
│   └── observability/              # OpenTelemetry collector, Prometheus, and Grafana dashboards
├── docs/
│   ├── architecture.md             # Detailed system design and sequence diagrams
│   └── tax-compliance-spec.md      # Multi-jurisdiction on-chain withholding specification
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── SECURITY.md
```

## Event-Driven Data Flow

1. **Ticket Purchase**: A user connects their Solana wallet (Web or Mobile) and signs a `buy_ticket` transaction, optionally using combinations generated by the Python Combinatorial Wheel engine.
2. **On-Chain Ingestion**: The Go `chain-indexer-go` service detects the confirmed transaction, verifies idempotency in Redis, and emits a `ticket.purchased` event to Kafka.
3. **Ledger & Compliance**: The Java `core-ledger-java` service consumes the event, records immutable double-entry ledger lines in PostgreSQL, and validates protocol compliance thresholds.
4. **Draw Execution & Settlement**: Once the pool closes, VRF randomness resolves the winning numbers. When a winner calls `claim_prize`, the Anchor smart contract atomically transfers the net prize to the winner and routes any applicable withholding amount to the jurisdiction's designated tax-escrow PDA.
5. **Receipt Generation & RAG Indexing**: The Python `audit-analytics-python` service consumes `prize.claimed` and `tax.withheld` events, generates a cryptographically verifiable audit document in MinIO/MongoDB, and indexes the proof into `pgvector` for natural-language user queries.

## Getting Started

### Prerequisites

* Docker & Docker Compose (v2.20+)
* Node.js 20+ & pnpm 9+
* Java 21+ (JDK) & Maven / Gradle
* Go 1.22+
* Python 3.11+
* Rust, Solana CLI, and Anchor CLI (for smart contract builds)

### 1. Clone the Repository

```bash
git clone https://github.com/espirito-santo-arthais/arthais-lottery-platform.git
cd arthais-lottery-platform
```

### 2. Start Local Infrastructure

Launch Apache Kafka, PostgreSQL (pgvector), MongoDB, Redis, MinIO, and the OpenTelemetry/Prometheus/Grafana observability stack:

```bash
docker compose -f infra/docker-compose.yml up -d
```

### 3. Configure Environment Variables

Copy the example environment templates for each service (never commit real secrets or private keys):

```bash
cp infra/.env.example .env
```

## Governance & Security

* Contributing: Please read [CONTRIBUTING.md](CONTRIBUTING.md) for development workflows, coding standards, and pull request guidelines.
* Code of Conduct: Community interactions are governed by [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
* Security Policy: To report security vulnerabilities privately, please follow the instructions in [SECURITY.md](SECURITY.md).

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---
