# 🔐 NovaEco Auth (Identity Verifier)

![Component ID](https://img.shields.io/badge/ID-AUTH-orange)
![Layer](https://img.shields.io/badge/Layer-Security-blue)
![Type](https://img.shields.io/badge/Type-Verifier-green)

> **The Digital Passport of the Circular Economy.**
> A high-performance Identity Verifier that validates tokens and enforces access control across the internal federated worker mesh.

## 📖 Overview

The **NovaEco Auth** service acts as the internal trust anchor for the Digital Public Infrastructure (DPI). 

While an external Identity Provider (e.g., Keycloak) handles human SSO and UI login, this service provides a high-speed gRPC channel for internal microservices (`novaeco-gateway`, `novaeco-balance`, IoT ingest workers) to validate cryptographic tokens at sub-millisecond speeds without hitting the external provider for every request.

* **Role:** Token Verifier, Trust Profile Manager, & PII Pseudonymization.
* **Protocol:** gRPC / Protocol Buffers.
* **Ports:** `50051` (Internal gRPC Mesh).

---

## ⚠️ Architectural Migration Notice (V2)

**This repository is part of the NovaEco v2 Polyrepo Architecture.**
Active development and migration from the legacy v1 prototype into this dedicated infrastructure component is scheduled for **Q2/Q3 2026**. 

---

## 🌟 Key Capabilities (Target Architecture)

### 1. Split-Face Identity Architecture
Implements a dual-mode identity pattern. Human users log in via standard OpenID Connect (OIDC) through external providers. However, high-throughput environmental worker nodes (e.g., IoT telemetry agents, LCA calculators) authenticate internally via high-speed gRPC channels, achieving zero-trust validation without violating strict latency budgets.

### 2. High-Throughput Worker Validation
The service caches public keys (JWKS) locally to validate incoming worker node and user JWTs instantly. This ensures that the `novaeco-gateway` can route massive bursts of IoT sensor data securely without overwhelming external authentication servers.

### 3. Trust Profile & State Management
Maintains the state machine for ecosystem actors (Municipalities, Auditors, Enterprises). It enforces strict Role-Based Access Control (RBAC), ensuring that only verified entities can commit environmental impact data or modify the decentralized ledgers. 

### 4. PII Pseudonymization (GDPR Compliance)
Acts as the sole owner of the mapping between human/corporate identities (PII) and the opaque `Account_UUIDs` used throughout the environmental ledgers. This allows the system to execute "Right to be Forgotten" requests securely without corrupting the immutable history of the circular economy data network.

---

## 🤝 Contributing

We welcome contributors to help build the open-source infrastructure for the circular economy. 

Please see the central [**NovaEco Organization README**](https://github.com/novaeco-tech) for our overall contribution guidelines, Code of Conduct, and ecosystem roadmap.

## 📄 License

This project is licensed under the **Apache License 2.0**. See the [LICENSE](LICENSE) file for details.
