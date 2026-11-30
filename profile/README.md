# LATENS

**Power without exposure.**

Private Compute Infrastructure for humans and autonomous intelligence, deployed on **Robinhood Chain** (`Chain ID 4663`).

- **Live Terminal:** [https://latens.trade](https://latens.trade)
- **On-Chain Utility & Tier Inspector:** [https://latens.trade/utility](https://latens.trade/utility)
- **Developer Documentation:** [https://latens.trade/docs](https://latens.trade/docs)
- **OpenAPI 3.1 Specification:** [https://latens.trade/api/v1/openapi.json](https://latens.trade/api/v1/openapi.json)
- **$LTNS Contract (Robinhood Chain 4663):** [`0x6c29b040f7d139c93d22f8d6e29b1528e3ca4bf9`](https://robinhoodchain.blockscout.com/token/0x6c29b040f7d139c93d22f8d6e29b1528e3ca4bf9)
- **X (Twitter):** [@LatensCompute](https://x.com/LatensCompute)

## Architecture Overview

LATENS aggregates and normalizes live GPU compute supply across **8 heterogeneous cloud and decentralized GPU networks**, combining public deterministic market indexing with confidential off-book compute procurement and live on-chain `$LTNS` utility.

### Connected GPU Networks

| Provider | Category Taxonomy | Price Precision |
| :- | :- | :- |
| **Vast.ai** | `dedicated_instance` | `confirmed_offer` |
| **Runpod** | `secure_pod` / `community_pod` | `catalog_starting` |
| **CUDO Compute** | `cloud_vm` | `confirmed_offer` / `catalog_starting` |
| **Vultr Cloud GPU** | `cloud_vm` / `bare_metal` / `interruptible_spot` | `confirmed_offer` / `catalog_starting` |
| **Akash Network** | `decentralized_lease` | `confirmed_offer` |
| **Lambda Cloud** | `cloud_vm` / `bare_metal` | `confirmed_offer` / `catalog_starting` |
| **Crusoe Cloud** | `cloud_vm` / `bare_metal` | `confirmed_offer` / `catalog_starting` |
| **Scaleway** | `cloud_vm` | `confirmed_offer` / `catalog_starting` |

## $LTNS Holder Standing & Utility Tiers

On-chain `$LTNS` balances on Robinhood Chain (`4663`) are verified live without lockups or staking contracts. Wallet standing governs OTC Private Compute Desk fees, operator queue priority, AI Compute Broker sizing quotas, and autonomous Agent API throughput via the `X-Latens-Wallet` header.

| Tier | Minimum Holding | OTC Desk Fee | Desk Queue | AI Broker (15m) | Agent Read / Calc RPM |
| :- | :- | :- | :- | :- | :- |
| **Open Access** (`open`) | `0 $LTNS` | `1.00%` (`100 bps`) | Standard Queue | `30` | `60` / `90` |
| **Verified Holder** (`verified`) | `100,000 $LTNS` | `0.75%` (`75 bps`) | Priority Batch | `75` | `150` / `225` |
| **Priority Desk** (`priority`) | `1,000,000 $LTNS` | `0.50%` (`50 bps`) | Dedicated Sourcing | `150` | `300` / `450` |
| **Institutional** (`institutional`) | `5,000,000 $LTNS` | `0.00%` (`0 bps`) | Direct Allocation | `300` | `600` / `900` |

- **$LTNS Settlement Rail Rebate:** Selecting `$LTNS` as the settlement asset on a Private Compute Desk RFQ applies an additional `0.15%` (`15 bps`) fee reduction (for example, `0.35%` effective fee at Priority Desk tier, down to `0.00%` floor).

## Open-Source Packages

- **[`latens-sdk`](https://github.com/LatensRbh/latens-sdk)**: Zero-dependency TypeScript SDK (`@latens/sdk` `v0.2.0`), GPU hardware taxonomy normalizer, deterministic TCO rental calculator, `$LTNS` holder tier and fee engine, and typed client for the LATENS Agent API v1 with `X-Latens-Wallet` throughput scaling.
- **[`latens-mcp`](https://github.com/LatensRbh/latens-mcp)**: Read-only Model Context Protocol (`MCP`) stdio server (`@latens/mcp-server` `v0.2.0`) enabling autonomous agents (Cursor, Claude Desktop, OpenAI Agents) to query normalized GPU inventory, compute deterministic cost breakdowns, and inspect live on-chain `$LTNS` wallet standing.

## Security & Execution Boundaries

1. **Dual Execution Separation**: Direct self-serve provider deep links for transparent spot capacity, paired with an encrypted Private Compute Desk (`AES-256-GCM`) for multi-node cluster RFQs where maximum budget ceilings remain hidden from counterparties.
2. **Read-Only Agent Isolation**: Autonomous agent endpoints (`/api/v1/agent/*`) are strictly read-only, stateless, and structurally isolated from user sessions and private procurement records.
3. **Cryptographic Wallet Identity**: EIP-4361 Sign-In with Ethereum (`SIWE`) and live ERC-20 `balanceOf` verification on Robinhood Chain (`4663`).
