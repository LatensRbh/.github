# LATENS

**Power without exposure.**

CA: 0x6c29b040f7d139c93d22f8d6e29b1528e3ca4bf9

Private Compute Infrastructure for humans and autonomous intelligence, aligned with **Robinhood Chain** (`Chain ID 4663`).

- **Live Terminal:** [https://latens.trade](https://latens.trade)
- **Developer Documentation:** [https://latens.trade/docs](https://latens.trade/docs)
- **OpenAPI 3.1 Specification:** [https://latens.trade/api/v1/openapi.json](https://latens.trade/api/v1/openapi.json)
- **X (Twitter):** [@LatensCompute](https://x.com/LatensCompute)

## Architecture Overview

LATENS aggregates and normalizes live GPU compute supply across **8 heterogeneous cloud and decentralized GPU networks**, combining public deterministic market indexing with confidential off-book compute procurement.

### Connected GPU Networks

| Provider | Category Taxonomy | Price Precision |
| :--- | :--- | :--- |
| **Vast.ai** | `dedicated_instance` | `confirmed_offer` |
| **Runpod** | `secure_pod` / `community_pod` | `catalog_starting` |
| **CUDO Compute** | `cloud_vm` | `confirmed_offer` / `catalog_starting` |
| **Vultr Cloud GPU** | `cloud_vm` / `bare_metal` / `interruptible_spot` | `confirmed_offer` / `catalog_starting` |
| **Akash Network** | `decentralized_lease` | `confirmed_offer` |
| **Lambda Cloud** | `cloud_vm` / `bare_metal` | `confirmed_offer` / `catalog_starting` |
| **Crusoe Cloud** | `cloud_vm` / `bare_metal` | `confirmed_offer` / `catalog_starting` |
| **Scaleway** | `cloud_vm` | `confirmed_offer` / `catalog_starting` |

### Open-Source Packages

- **[`latens-sdk`](https://github.com/LatensRbh/latens-sdk)**: Zero-dependency TypeScript SDK (`@latens/sdk`), GPU hardware taxonomy normalizer, deterministic TCO rental calculator, and typed client for the read-only LATENS Agent API v1.
- **[`latens-mcp`](https://github.com/LatensRbh/latens-mcp)**: Read-only Model Context Protocol (`MCP`) stdio server (`@latens/mcp-server`) enabling autonomous agents (Cursor, Claude Desktop, OpenAI Agents) to query normalized GPU inventory and compute deterministic cost breakdowns without delegated spend authority.

### Security & Execution Boundaries

1. **Dual Execution Separation**: Direct self-serve provider deep links for transparent spot capacity, paired with an encrypted Private Compute Desk (`AES-256-GCM`) for multi-node cluster RFQs where maximum budget ceilings remain hidden from counterparties.
2. **Read-Only Agent Isolation**: Autonomous agent endpoints (`/api/v1/agent/*`) are strictly read-only, stateless, and structurally isolated from user sessions and private procurement records.
3. **Cryptographic Wallet Identity**: EIP-4361 Sign-In with Ethereum (`SIWE`) configured for Robinhood Chain (`4663`).
