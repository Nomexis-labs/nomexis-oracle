# Nomexis Oracle

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Solidity](https://img.shields.io/badge/Solidity-%5E0.8.0-363636.svg)](https://soliditylang.org/)
[![Hardhat](https://img.shields.io/badge/Hardhat-2.0-yellow.svg)](https://hardhat.org/)

Price feed infrastructure for Nomexis perpetual markets.

> **Fork Notice**: This repository is based on Perpetual Protocol Oracle and remains licensed under GPL-3.0.

## Overview

Nomexis Oracle provides secure and reliable price feeds from multiple sources to support perpetual market operations on Canton Network.

## Attribution

This project contains code derived from:

- **Perpetual Protocol Oracle**
- Original price feed architecture and Chainlink adapters
- License inherited from upstream: **GNU General Public License v3.0**

## What Nomexis Changed

- Deployment configuration for Canton Network
- Market-specific feed calibration
- Environment mapping and deployment scripts

## Supported Price Feeds

| Source | Type | Markets |
|--------|------|---------|
| Chainlink | Decentralized oracle network | BTC, ETH, major pairs |
| Band Protocol | Cross-chain oracle | Alternative assets |
| Uniswap V3 TWAP | On-chain price average | Long-tail assets |

## Architecture

```
Oracle Contracts
├── ChainlinkPriceFeed.sol     # Chainlink adapter
├── ChainlinkPriceFeedV2.sol   # Chainlink V2 adapter
├── ChainlinkPriceFeedV3.sol   # Chainlink V3 adapter
├── BandPriceFeed.sol          # Band Protocol adapter
├── UniswapV3PriceFeed.sol     # Uniswap TWAP oracle
├── PriceFeedDispatcher.sol    # Feed aggregation and routing
└── PriceFeedUpdater.sol       # Update management
```

## Tech Stack

- Solidity ^0.8.0
- Hardhat
- TypeScript
- Ethers.js

## Development

### Prerequisites

- Node.js 18+
- pnpm

### Setup

```bash
git clone https://github.com/Nomexis-labs/nomexis-oracle.git
cd nomexis-oracle
pnpm install
```

### Compile

```bash
npx hardhat compile
```

### Test

```bash
npx hardhat test
```

## Deployment

```bash
# Deploy Chainlink price feed
npx hardhat run scripts/deploy-chainlink.ts --network canton

# Deploy price feed dispatcher
npx hardhat run scripts/deploy-dispatcher.ts --network canton
```

## Configuration

Each price feed requires:

| Parameter | Description |
|-----------|-------------|
| `feedAddress` | Chainlink/Band feed contract address |
| `updateThreshold` | Maximum age before stale |
| `deviationThreshold` | Price change % requiring update |
| `heartbeat` | Expected update interval |

## License

GNU General Public License v3.0 — see [LICENSE](./LICENSE).

That means:

- You may use, modify, and redistribute the code
- Modified versions must also remain under GPL v3
- Attribution and license preservation are required

## Related Repositories

- [nomexis-contracts](https://github.com/Nomexis-labs/nomexis-contracts) — Core trading contracts
- [nomexis-web](https://github.com/Nomexis-labs/nomexis-web) — Trading frontend
- [nomexis-docs](https://github.com/Nomexis-labs/nomexis-docs) — Documentation

---

Built for the [Canton Network](https://canton.network) ecosystem.