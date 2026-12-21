<p align="center">
  <img src="./assets/archliquid-liquidity-architecture.png" width="100%" alt="ArchLiquid liquidity architecture" />
</p>

# ArchLiquid

**Building the liquidity layer for onchain capital markets.**

ArchLiquid is building non-custodial infrastructure for the token lifecycle:
launching tokens, trading them, managing liquidity, and migrating when a project
changes its token or market. This page maps the contracts, SDK, and documentation
available in this organisation. It is not a list of live dApp features.

CA: J4BPysiqggB5ibdNHprJSuMhk4PxfWTLhzD4aNipump

## Developer starting points

| Surface | What is published | Start here |
| --- | --- | --- |
| Robinhood Chain / EVM | A Foundry workspace combining seven contract modules at pinned commits, with integration tests and recorded testnet releases. | [Contracts](https://github.com/ArchLiquid/archliquid-contracts) · [Module lock](https://github.com/ArchLiquid/archliquid-contracts/blob/main/modules.lock.json) · [Testnet manifests](https://github.com/ArchLiquid/archliquid-contracts/tree/main/deployments) |
| Solana | A devnet TypeScript SDK for ArchCurve, ArchSwap, and ArchLocker, with typed instruction builders, account decoders, and exact-amount quotes. The calling application controls wallet signing and submission. | [SDK](https://github.com/ArchLiquid/archliquid-sdk) · [Integration guide](https://github.com/ArchLiquid/archliquid-sdk/blob/main/docs/integration.md) |
| Documentation | Protocol overview and chain-specific build, integration, and validation guides. | [Developer docs](https://github.com/ArchLiquid/archliquid-documentation) · [Whitepaper](https://www.archliquid.com/whitepaper) |

Module branches can move ahead of a recorded deployment. Use the matching
testnet manifest and module lock, not a module's latest commit, to identify
deployed code. The Solana SDK does not provide EVM ABIs or a verified mainnet
deployment registry.

## Robinhood Chain contract modules

| Module | What it provides |
|---|---|
| [Core](https://github.com/ArchLiquid/archliquid-core) | Treasury, stock registry, constrained execution interfaces, and shared protocol utilities. |
| [Launchpad](https://github.com/ArchLiquid/archliquid-launchpad) | Fixed-price presales and bonding-curve launches. |
| [Token](https://github.com/ArchLiquid/archliquid-token) | Fixed-supply token creation and stock-token distribution accounting. |
| [Lockers](https://github.com/ArchLiquid/archliquid-lockers) | Non-custodial time locks for Uniswap V2 liquidity tokens and V3/V4 positions. |
| [Vesting](https://github.com/ArchLiquid/archliquid-vesting) | Immutable cliff and linear-release token schedules. |
| [Staking](https://github.com/ArchLiquid/archliquid-staking) | Factory-created staking pools with funded linear rewards. |
| [Lending](https://github.com/ArchLiquid/archliquid-lending) | Collateralized ERC-20 markets with Chainlink pricing and flash liquidity. |

## Build and participate

- Start with the [whitepaper](https://www.archliquid.com/whitepaper), then use
  the [composed contracts](https://github.com/ArchLiquid/archliquid-contracts)
  to reproduce the current protocol build and tests.
- Ask technical questions, propose ideas, and share integrations in the
  [ArchLiquid Forum](https://github.com/ArchLiquid/forum/discussions).
- Report security issues through the private vulnerability-reporting flow in
  the affected repository. Do not publish exploit details in an issue or
  discussion.

## Community

[Website](https://archliquid.com) ·
[X](https://x.com/archliquid) ·
[Discord](https://discord.gg/FMTp4dFFW4) ·
[Telegram](https://t.me/archliquid) ·
[Email](mailto:hello@archliquid.com)

> **Release status:** The public deployment records describe Robinhood Chain
> testnet, and the Solana SDK targets devnet. These records are not evidence
> of mainnet readiness or independent audit approval.

Copyright © 2026 ArchLiquid. All rights reserved.
