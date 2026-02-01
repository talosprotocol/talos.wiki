<!-- markdownlint-disable MD060 -->
# Welcome to the Talos Wiki

> **Talos is the secure communication and trust layer for autonomous AI agents.**

**Version 5.5** | **850+ Tests** | **Multi-Repo** | **Contract-Driven** | **Phase 15: Adaptive Budgets Complete**

---

## 🚀 Start Here

| New to Talos? | Start with |
| :--- | :--- |
| **Clone & setup** | [Getting Started](getting-started-getting-started) |
| **60-second overview** | [Talos in 60 Seconds](getting-started-talos-60-seconds) |
| **Understand the model** | [Mental Model](getting-started-mental-model) |
| **Hands-on in 10 min** | [Quickstart](getting-started-quickstart) |
| **Learn the terms** | [Glossary](reference-glossary) |
| **The Whitepaper** | [Whitepaper](research-whitepaper) |

---

## 📂 Repository Structure

Talos uses **git submodules** for a multi-repo architecture:

| Repo | Purpose |
| :--- | :--- |
| `talos-contracts` | Source of truth (schemas, vectors) |
| `talos-core-rs` | Rust performance kernel |
| `talos-sdk-py` | Python SDK |
| `talos-sdk-ts` | TypeScript SDK |
| `talos-sdk-go` | Go SDK |
| `talos-sdk-java` | Java SDK |
| `talos-gateway` | FastAPI Gateway |
| `talos-audit-service` | Audit aggregator |
| `talos-mcp-connector` | MCP bridge |
| `talos-dashboard` | Next.js Console |
| `talos-docs` | Documentation wiki |
| `talos-examples` | Example applications |

**Kernel Artifacts** (from `talos-contracts`):

- `schemas/*.json` – JSON Schema definitions
- `test_vectors/*.json` – Golden test cases
- Helper functions – `deriveCursor`, `base64url`, etc.

---

## Why Talos?

AI agents lack a trustable way to:

- **Identify** themselves cryptographically
- **Communicate** without centralized intermediaries
- **Prove** what they did, to whom, and when
- **Authorize** actions across organizational boundaries

**Talos solves this.** See [Why Talos Wins](business-why-talos-wins) and [Alternatives Comparison](reference-alternatives-comparison).

---

## Core Features

| Feature                | Description                                  | Page                                     |
| :--- | :--- | :--- |
| 📜 **Contract-Driven** | Single Source of Truth for schemas & vectors | [Architecture](architecture-overview)             |
| 🦀 **Rust Kernel**     | High-performance crypto & validation         | [Architecture](architecture-overview)             |
| 🔐 **Double Ratchet**  | Per-message forward secrecy                  | [Double Ratchet](features-messaging-double-ratchet)         |
| 🔒 **Capabilities**    | Scoped, expiring authorization               | [Agent Capabilities](features-authorization-agent-capabilities) |
| 📊 **Audit Dashboard** | Next.js UI for proof visualization           | [Audit Explorer](features-observability-audit-explorer)           |
| 🔗 **MCP Connector**   | Zero-code bridge to MCP servers              | [MCP Cookbook](features-integrations-mcp-cookbook)                |
| 🆔 **Agent Identity**  | Cryptographic DIDs                           | [DIDs & DHT](features-identity-dids-dht)                          |
| 💬 **A2A Messaging**   | Secure agent-to-agent encrypted channels     | [A2A Channels](features-messaging-a2a-channels)                   |
| 🌎 **Multi-Region**    | Read/write splitting & circuit breaking      | [Multi-Region](features-operations-multi-region)                  |
| 🔑 **Rotation**        | Zero-downtime automated secret rotation      | [Secrets Rotation](features-operations-secrets-rotation)          |
| ⚖️ **GSLB**            | Global load balancing & geo-routing          | [Global Load Balancing](features-operations-global-load-balancing)|
| 💸 **Budgets**         | Atomic cost enforcement for agents           | [Adaptive Budgets](features-operations-adaptive-budgets)          |

---

## Quick Links by Role

### 👨‍💻 Developers

| Goal                 | Page                               |
| :--- | :--- |
| Clone & build        | [Getting Started](getting-started-getting-started) |
| Python SDK           | [Python SDK](sdk-python-sdk)           |
| TypeScript SDK       | [TypeScript SDK](sdk-typescript-sdk)   |
| MCP tools            | [MCP Cookbook](features-integrations-mcp-cookbook)       |
| Development workflow | [Development](guides-development)         |

### 🔒 Security Reviewers

| Goal         | Page                                       |
| :--- | :--- |
| Threat model | [Threat Model](architecture-threat-model)               |
| Guarantees   | [Security Properties](security-cryptography) |
| Cryptography | [Cryptography](security-cryptography)               |
| Non-goals    | [Non-Goals](reference-non-goals)                     |

### 🏢 Operators

| Goal             | Page                               |
| :--- | :--- |
| Production setup | [Hardening Guide](guides-hardening-guide) |
| Monitoring       | [Observability](features-observability-observability)     |
| Testing          | [Testing](testing-testing)                 |
| Performance      | [Benchmarks](testing-benchmarks)           |

---

## Contributing

See [Development](guides-development) for the development workflow, Makefiles, and testing infrastructure.

```bash
# Quick setup
git clone --recurse-submodules git@github.com:talosprotocol/talos.git
./deploy/scripts/setup.sh
./deploy/scripts/run_all_tests.sh
```

---

## License

Apache 2.0 © 2026 Talos Protocol Contributors
