<p align="center">
  <img src="assets/vexidus-logo.png" alt="Vexidus" width="200" />
</p>

<h1 align="center">Vexidus</h1>

<p align="center">
  <strong>Universal L1 Blockchain &mdash; Developer Hub</strong><br/>
  <a href="https://vexidus.io">Website</a> &bull;
  <a href="https://docs.vexidus.io">Documentation</a> &bull;
  <a href="https://vexscan.io">Explorer</a> &bull;
  <a href="https://vexidex.com">DEX</a> &bull;
  <a href="https://vexforge.xyz">Token Forge</a>
</p>

---

## What is Vexidus?

Vexidus is a high-performance Layer 1 blockchain purpose-built for intent-driven execution. Rather than requiring users to construct individual transactions, Vexidus lets you express **what** you want to achieve and the protocol figures out **how** — routing, splitting, and executing across tokens, pools, and chains in a single atomic operation.

**Key capabilities:**

- **IntentVM** &mdash; Patent-pending virtual machine that decomposes natural-language intents into optimized multi-step execution plans (1 intent, 1 signature, N operations)
- **Adaptive Block Timing** &mdash; 500ms to 12s blocks based on network demand
- **HyperSync Consensus** &mdash; Leader-based BFT with mempoolless transaction pipeline
- **Native Token Standards** &mdash; VSC-7 (fungible), VSC-21 (NFTs), VSC-55 (multi-token), VSC-8 (stablecoins)
- **VexBridge** &mdash; Cross-chain bridge with oracle validation and emergency controls
- **VexiDEX** &mdash; On-chain AMM with constant-product pools
- **Quantum-Ready** &mdash; Ed25519 + Dilithium3 dual-signature architecture

## Network

| | |
|---|---|
| **Status** | Live testnet &mdash; 5 validators across 4 continents |
| **RPC** | `https://testnet.vexidus.io` |
| **Explorer** | [vexscan.io](https://vexscan.io) |
| **Faucet** | [vexswap.xyz](https://vexswap.xyz) |
| **Wallet** | [wallet.vexspark.com](https://wallet.vexspark.com) |
| **Gas Cost** | ~$0.0002 per transaction |
| **Native Token** | VXS (1.618B supply, 9 decimals) |

## For Builders

Vexidus provides SDKs, tools, and chain adapters to help you build on the network. Resources are organized by use case:

### Public Resources (Available Now)

| Resource | Description |
|----------|-------------|
| [vexidus-sdk](https://github.com/vexidus-labs/vexidus-sdk) | Wallet SDK, DEX client, Validator SDK, and IntentVM client libraries |
| [Documentation](https://docs.vexidus.io) | Full protocol documentation, RPC reference, and integration guides |
| [VexForge](https://vexforge.xyz) | No-code token creation (VSC-7, VSC-21, VSC-55) |
| [VexScan API](https://vexscan.io) | Block explorer with 11+ queryable RPC endpoints |

### Licensed Products

The following products are available under commercial license. Each licensee receives private repository access for their specific bundle.

| Product | Description | Use Cases |
|---------|-------------|-----------|
| **IntentVM SDK** | Core intent engine + chain adapter for your target chain | DEX aggregators, wallet providers, DeFi protocols |
| **IntentVM Solana Adapter** | Solana-specific adapter with Jupiter integration | Solana DeFi, cross-chain intent routing |
| **IntentVM EVM Adapter** | EVM adapter with Uniswap V2/V3 support | Ethereum, Arbitrum, Base, BSC integration |
| **IntentVM Vexidus Adapter** | Native Vexidus chain adapter | Vexidus-native dApps and protocols |
| **Atomence** | Cross-chain atomic settlement layer (Patent Pending) | Cross-chain liquidity, settlement infrastructure |

### Licensing Tiers

| Tier | For | Includes |
|------|-----|----------|
| **Developer** | Indie devs, hackathons | Single adapter, community support |
| **SDK License** | Startups, dApp teams | Core + 1-2 adapters, integration support |
| **Multi-Chain** | Protocols, exchanges | All adapters, priority support, custom routing |
| **Protocol License** | L1/L2 chains, institutional | Full source, white-label rights, dedicated engineering |

## Request Access

Interested in building on Vexidus or licensing IntentVM for your chain?

- **Developers:** Open an [issue](https://github.com/vexidus-labs/vexidus/issues/new?template=access-request.md) with your project details
- **Partnerships:** Email [partnerships@vexidus.io](mailto:partnerships@vexidus.io)
- **General Inquiries:** Email [info@vexidus.io](mailto:info@vexidus.io)

## Ecosystem

| Project | Link | Description |
|---------|------|-------------|
| VexScan | [vexscan.io](https://vexscan.io) | Block explorer |
| VexSpark | [wallet.vexspark.com](https://wallet.vexspark.com) | Web wallet |
| VexForge | [vexforge.xyz](https://vexforge.xyz) | Token creation platform |
| VexiDEX | [vexidex.com](https://vexidex.com) | Decentralized exchange |
| VexSwap | [vexswap.xyz](https://vexswap.xyz) | Faucet & token swap |
| IntentVM | [intentvm.com](https://intentvm.com) | Intent execution engine |
| Atomence | [atomence.com](https://atomence.com) | Cross-chain settlement |
| Vexcel | [vexcel.xyz](https://vexcel.xyz) | Attestation DAG |
| Docs | [docs.vexidus.io](https://docs.vexidus.io) | Protocol documentation |

## Repository Index

This organization hosts both public and private repositories:

| Repository | Visibility | Description |
|------------|------------|-------------|
| [vexidus](https://github.com/vexidus-labs/vexidus) | Public | This hub &mdash; developer resources and access requests |
| [vexidus-sdk](https://github.com/vexidus-labs/vexidus-sdk) | Public | Wallet, DEX, Validator, and IntentVM client SDKs |
| vexidus-blockchain | Private | Core blockchain node, consensus, state machine |
| intentvm-sdk | Private | IntentVM core engine and chain adapters (licensed) |
| vexscan | Private | Block explorer source |
| vexidus-docs | Private | Documentation site source |
| *...and more* | Private | Additional infrastructure and tooling |

> Private repositories are available to licensed partners and contributors. See [Request Access](#request-access) above.

## Contributing

We welcome contributions to our public repositories. For the core blockchain and licensed products, please reach out through our access request process.

- **Bug reports:** Open an issue on the relevant repository
- **Feature requests:** Open a discussion or issue with the `enhancement` label
- **Security vulnerabilities:** Email [security@vexidus.io](mailto:security@vexidus.io) (do not open public issues)

## Legal

- **IntentVM** is patent-pending technology owned by Vexidus Labs Ltd.
- **Atomence** cross-chain settlement is covered under Patent Application #63/998,160.
- All licensed products are subject to commercial licensing terms. Unauthorized use, redistribution, or reverse engineering is prohibited.

---

<p align="center">
  <sub>Built by <a href="https://vexidus.io">Vexidus Labs</a></sub>
</p>
