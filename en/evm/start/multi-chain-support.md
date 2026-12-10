---
description: The 14 EVM networks GTokenTool supports, and which features work across chains
---

# Multi-chain support

The create page and most GTokenTool tools follow the network you pick at the top of the page: what you do on BNB Chain works the same way on Ethereum, Base, Arbitrum, and the rest. The few features that are limited to specific chains are listed below.

For the token creation flow step by step, see [Standard token](../../chuang-jian-dai-bi/standard-token.md).

## EVM networks (14)

Switch networks from the menu at the top, or add `?chainId=` to the URL to open a network directly.

| Network | chainId | Notes |
| --- | --- | --- |
| BNB Chain (BSC) | 56 | BEP-20, the main network for token creation and most tools |
| Ethereum | 1 | ERC-20 |
| Base | 8453 | Coinbase's Ethereum L2 |
| Arbitrum One | 42161 | Ethereum L2 |
| Polygon | 137 | EVM network |
| opBNB | 204 | L2 for BNB Chain |
| Core | 1116 | EVM compatible |
| X Layer (OKB Chain) | 196 | OKX's EVM network |
| Conflux eSpace | 1030 | Conflux's EVM-compatible space |
| ApeChain | 33139 | EVM network |
| Morph | 2818 | EVM network |
| ARC | 5042 | EVM network |
| Robinhood | 4663 | EVM network |
| BNB Chain Testnet | 97 | Testnet, the tokens have no real value |

Gas is paid in each chain's native coin. The platform deployment fee depends on the network and token type (standard token: 0.05 BNB on BSC, 0.02 ETH on ETH/Base/ARB, 1 CORE on Core, 0.2 OKB on X Layer, 200 CFX on Conflux); anything else is whatever the create page shows.

## Features that work on every chain

These follow the network selector and work as soon as you switch:

* Token creation and management (7 token types)
* Pools and liquidity: V2 add/remove liquidity, create liquidity and buy
* Batch tools: batch send, many-to-many, batch NFT, increase holder addresses, batch check balances, batch collect
* Locks: token lock, LP lock, lock records
* Wallet tools: batch generate, vanity address, check balances, private transfer, migrate wallet assets
* On-chain tools: ownership management, vanity contract address, batch calls, inscribe, token snapshot, image upload
* Website, IDO, NFT, mining, new-token launches

## BNB Chain only

* **V3 stable pool**: BNB Chain mainnet and testnet only.
* **Bonding curve and bundling**: FOUR / Flap creation, bundled buys, and sell all, on BNB Chain mainnet only.
* **Volume bot and copy trading**: the bots follow the network menu and work on every chain. A **volume bot membership** can only be purchased on BNB Chain, and then works on all chains.

If you are on the wrong chain, pages still load but actions are disabled or prompt you to switch.

## FAQ

### Q: Why do some features stop working on other chains

**A:** V3 stable pools and bonding curve/bundling are only available on BNB Chain, and volume bot membership has to be purchased on BNB Chain. Everything else follows the network selector.

### Q: Are fees the same on every network

**A:** No. The platform deployment fee depends on the network and token type, and gas differs per chain. Go by what the page shows and what your wallet confirmation says.
