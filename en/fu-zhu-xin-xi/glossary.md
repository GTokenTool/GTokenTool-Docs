---
---

# Glossary

{% hint style="success" %}
**Note**: the examples in this doc use BNB Chain, but they apply to every EVM-compatible chain, including Base, Ethereum mainnet, X Layer, Polygon, and other L2s.

The underlying mechanics and interactions are the same across these networks. Swap in the network config and native coin of the chain you actually use, and these concepts and definitions hold as written.
{% endhint %}

### Basics

| Term                          | Description                                  |
| --------------------------- | ----------------------------------- |
| Transaction (Tx)                      | An operation that changes on-chain state (a transfer or a contract call).                 |
| **Transaction hash (Tx Hash)**           | **The unique ID of a transaction, used to look up its status.**                 |
| Nonce                       | How many transactions the account has sent; you can replace an unconfirmed tx with the same nonce and higher gas. |
| Gas / Gas Price / Gas Limit | Execution fee / price per unit / cap on units; usually shown in Gwei.                |
| BNB units                      | 1 BNB = 10^9 Gwei = 10^18 Wei.      |
| RPC node                      | The entry point for talking to the chain (HTTP/WS).                   |
| Confirmations                         | The number of blocks added after yours; the more confirmations, the safer.                   |
| EOA / contract account                  | An externally owned account is controlled by a private key; a contract account is controlled by code.                |

### Tokens and standards

| Term                 | Description                                                |
| ------------------ | ------------------------------------------------- |
| **BEP-20**         | **The fungible token standard on BSC (like ERC-20).**                       |
| **BEP-721 / 1155** | **The NFT and mixed standards (like ERC-721/1155).**                   |
| BEP-2 (Beacon Chain)    | The token standard on BNB Beacon Chain (not EVM). Incompatible with BEP-20, so it needs a bridge. |
| WBNB (Wrapped BNB)  | Native BNB wrapped as a BEP-20 token so contracts can handle it.                     |
| Decimals      | Token precision, usually 18.                                       |
| Mint / Burn        | Increase or destroy the token supply.                                        |
| BEP-95 (fee burning)      | The network burns part of each gas fee in real time, which makes BNB deflationary (nothing to do with your token contract).          |
| Tokenomics         | The token's economic design: taxes, allocation, unlocks.                                  |

### Trading and approvals

| Term                         | Description                          |
| -------------------------- | --------------------------- |
| Approve / Allowance | Lets a contract spend your tokens; you can Revoke it at any time. |
| Permit (EIP-2612)           | Approve with a signature and skip the on-chain approve.        |
| Slippage               | How much price movement you will accept.                 |
| Replace a transaction (Speed Up/Cancel)      | Overwrite an unconfirmed transaction with the same nonce and higher gas.   |
| Revert                 | Execution failed, but gas is still spent.               |
| Batch/Multicall      | Run several steps in one go.                  |

### DEX and liquidity (AMM)

| Term                    | Description                             |
| --------------------- | ------------------------------ |
| AMM                   | Automated market maker (such as the constant product model); no order book needed.         |
| Liquidity pool (LP pool)         | Two assets deposited in proportion for others to trade against.               |
| LP token                 | Represents your share of the pool and your claim on the fees.               |
| Router / Factory | The swap entry contract and the contract that creates pairs.                  |
| Multi-hop         | Route through several pools to get a better price.                   |
| Price impact    | How much your order size moves the pool price; the bigger it is, the further the fill lands from the price you expected. |
| Impermanent loss (IL)              | The potential loss from providing liquidity compared with holding the tokens.                   |

### Security must-reads

| Term                           | Description                                            |
| ---------------------------- | --------------------------------------------- |
| **Seed phrase / private key**                   | **The root credential for your assets. Never screenshot, paste, or upload it.**                        |
| **Unlimited approval risk**                   | **An unlimited approval can be drained. Approve a fixed amount and Revoke regularly.**              |
| Max transaction / holding limit (MaxTx / MaxWallet) | Some tokens cap each trade and each wallet's holdings; going over fails or blocks the sell. Check the current values and the caps before you trade. |
| Rug pull                     | Pulling the LP, or minting and dumping until the price collapses.                                |
| Blocklist / tax / trading switch                  | An admin can change these; check the contract permissions.                                |
| Upgradeable proxy                 | The logic contract can be swapped; pair it with a multisig and a timelock.                              |
| Fake contract address                        | Trust only authoritative sources and official announcements.                                  |
| MEV / sandwich                      | Getting sandwiched front and back because your slippage is set too high.                                   |
| Airdrop / dusting     | Small amounts of unknown tokens land in your wallet to bait you into interacting or approving. Do not interact with or approve tokens from an unclear source.             |

{% hint style="info" %}
**Minimum self-check list:**\* Is the contract verified?

* Can permissions change the tax, blocklist, pause, or mint more?
* Is the LP locked?
* Is there a multisig plus a timelock?
{% endhint %}

### Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [follow us for updates](https://x.com/gtokentool)
* **Docs**: [read the GitBook docs](https://docs.gtokentool.com/)
* **Open source**: [visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
