# LATENS

**Power without exposure.**

Private Compute Infrastructure for humans and autonomous intelligence, deployed on **Robinhood Chain** (`Chain ID 4663`).

- **Live Terminal:** [https://latens.trade](https://latens.trade)
- **$LTNS Staking Terminal:** [https://latens.trade/stake](https://latens.trade/stake)
- **Sealed-Bid Supplier Portal:** [https://latens.trade/suppliers](https://latens.trade/suppliers)
- **Protocol Roadmap:** [https://latens.trade/roadmap](https://latens.trade/roadmap)
- **On-Chain Utility & Tier Inspector:** [https://latens.trade/utility](https://latens.trade/utility)
- **Developer Documentation:** [https://latens.trade/docs](https://latens.trade/docs)
- **OpenAPI 3.1 Specification:** [https://latens.trade/api/v1/openapi.json](https://latens.trade/api/v1/openapi.json)
- **$LTNS Contract (Robinhood Chain 4663):** [`0x6c29b040f7d139c93d22f8d6e29b1528e3ca4bf9`](https://robinhoodchain.blockscout.com/token/0x6c29b040f7d139c93d22f8d6e29b1528e3ca4bf9)
- **$LTNS Staking Contract (`LatensStakingRewards`):** [`0xEA3e54770d126c114BE3f092a250c12F7585baf9`](https://robinhoodchain.blockscout.com/address/0xEA3e54770d126c114BE3f092a250c12F7585baf9)
- **Compute Escrow Contract (`LatensComputeEscrow`):** [`0x7c8bBC0231e61c271C3dE65e61a8A0f3cF6eBff3`](https://robinhoodchain.blockscout.com/address/0x7c8bBC0231e61c271C3dE65e61a8A0f3cF6eBff3)
- **X (Twitter):** [@LatensCompute](https://x.com/LatensCompute)

## Architecture Overview

LATENS aggregates and normalizes live GPU compute supply across **8 heterogeneous cloud and decentralized GPU networks**, combining public deterministic market indexing with confidential off-book compute procurement, `HTTP 402 (x402)` autonomous GPU execution, and flexible zero-lockup `$LTNS` staking.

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

## $LTNS Holder Standing, Staking & Utility Tiers

Combined on-chain `$LTNS` balances on Robinhood Chain (`4663`) across both your wallet and `LatensStakingRewards` (`Wallet + Staked`) count 100% toward OTC Private Compute Desk fee waivers, operator queue priority, AI Compute Broker sizing quotas, and autonomous Agent API throughput via the `X-Latens-Wallet` header.

| Tier | Minimum Holding (Wallet + Staked) | OTC Desk Fee | Desk Queue | AI Broker (15m) | Agent Read / Calc RPM |
| :- | :- | :- | :- | :- | :- |
| **Open Access** (`open`) | `0 $LTNS` | `1.00%` (`100 bps`) | Standard Queue | `30` | `60` / `90` |
| **Verified Holder** (`verified`) | `100,000 $LTNS` | `0.75%` (`75 bps`) | Priority Batch | `75` | `150` / `225` |
| **Priority Desk** (`priority`) | `1,000,000 $LTNS` | `0.50%` (`50 bps`) | Dedicated Sourcing | `150` | `300` / `450` |
| **Institutional** (`institutional`) | `5,000,000 $LTNS` | `0.00%` (`0 bps`) | Direct Allocation | `300` | `600` / `900` |

- **$LTNS Settlement Rail Rebate:** Selecting `$LTNS` as the settlement asset on a Private Compute Desk RFQ applies an additional `0.15%` (`15 bps`) fee reduction (for example, `0.35%` effective fee at Priority Desk tier, down to `0.00%` floor).

## Open-Source Packages

- **[`latens-contracts`](https://github.com/LatensRbh/latens-contracts)**: Programmable GPU compute escrow (`LatensComputeEscrow`) and continuous per-second `$LTNS` staking (`LatensStakingRewards`) on Robinhood Chain (`4663`), exact-match verified on Sourcify, Blockscout, and Robin Etherscan.
- **[`latens-sdk`](https://github.com/LatensRbh/latens-sdk)**: Zero-dependency TypeScript SDK, GPU hardware taxonomy normalizer, deterministic TCO rental calculator, `$LTNS` holder tier engine, and `HTTP 402 (x402)` autonomous GPU execution client.
- **[`latens-mcp`](https://github.com/LatensRbh/latens-mcp)**: Model Context Protocol (`MCP`) stdio server enabling autonomous agents (Cursor, Claude Desktop, OpenAI Agents) to query normalized GPU inventory, compute deterministic cost breakdowns, inspect `$LTNS` standing, and negotiate `x402` GPU execution quotes.

## Security & Execution Boundaries

1. **Zero-Leakage Counterparty Privacy**: Client-side WebCrypto `AES-256-GCM` budget sealing on `/desk` paired with a Sealed-Bid Supplier Portal (`/suppliers`) that exposes `0 bytes` of buyer budget ceilings.
2. **Payment-Gated Autonomous Execution (`x402`)**: Discovery endpoints remain stateless and read-only while `POST /api/v1/agent/execute` enforces hard `maxSpendUsd` ceilings and verified on-chain Robinhood Chain (`4663`) settlement receipts before provisioning SSH nodes.
3. **Principal-Isolated Flexible Staking**: `LatensStakingRewards` tracks staker principal (`totalStaked`) strictly separately from reward reserves with zero lockup, zero penalties, and zero admin drain functions.
