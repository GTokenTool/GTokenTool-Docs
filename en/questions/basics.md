---
description: What creating a token means, which chain to choose, and whether you need code. The concepts to get straight before your first token.
---

# Basics

What creating a token means, which chain to choose, and whether you need code. These are the concepts to get straight before your first token. For step-by-step instructions, see the guide for each tool.

## Related guides

- [Tools overview](../tools-overview.md)
- [Multi-chain support](../evm/start/multi-chain-support.md)
- [Comparing token types](../chuang-jian-dai-bi/token-types.md)

This section focuses on the core concepts behind creating a token and how the mechanics work, so newcomers start with the right mental model and avoid the usual mix-ups. The key questions:

### 1. What does "creating a token" actually mean?

* **Creating a token:** you create a token on a blockchain, and you define its name and supply. You are the founder of that coin.

### 2. Which chain suits a beginner?

* **Ease for beginners:** judged by technical difficulty and cost, **BNB Smart Chain (BSC) and Solana** are the friendlier places to start. GTokenTool supports several major chains.

### 3. How do I create a token?

* Normally it takes a developer to write the code and then deploy it to the blockchain. If you don't write code, use a creation platform such as GTokenTool. Pay a small service fee and the token is created.

### 4. Do creation platforms hide a backdoor?

* These platforms make their money on service fees, meaning the creation fee, and GTokenTool charges for every token you create. Its contracts are open source and can be verified on a block explorer. If you want certainty, audit the contract code yourself.

### 5. How much does creating a token cost?

* Fees differ by chain and are usually paid in that chain's own coin. Creating a token on BNB Chain costs BNB; on Solana it costs SOL. See the [fee page](../service-fees.md) for pricing on each chain.

### 6. Can I trade the token once it exists?

* As long as you create a liquidity pool for it, yes.

### **7. Can I get the token listed on Binance or OKX?**\* Not in practice. It needs the exchange's support.

### 8. Will my token show a price?

* Some platforms show one (Ave, GMGN, Dextool); some don't. Ask that platform's support.

### 9. Will my token show a logo and description?

* Rules differ by platform and wallet. Some show them directly, some charge for it, some don't show them at all.

### 10. Will my token show up on GMGN or DexScreener?

* Of course. Once you create liquidity and trades happen, GMGN, Ave, Dextool, DexScreener, and similar platforms all pick up the token.

### 11. Will risk scanners show my token all green, or flag it as high risk?

* Risk differs by chain and by what the token can do. If risk matters to you, skip the feature tokens and create a standard token, which scans all green. Any token with features can be flagged.

### 12. What is a bonding curve, and how is it different from creating a token?

<table><thead><tr><th width="101.99996948242188">Type</th><th>Pool requirement</th><th>Token ownership</th><th>Features</th><th>Team control</th></tr></thead><tbody><tr><td>Bonding-curve launch</td><td>No pool needed</td><td>You have to buy; no initial tokens</td><td>None</td><td>Almost none</td></tr><tr><td>Creating a token</td><td>You create the pool manually</td><td>All tokens go to your wallet</td><td>Features can be added</td><td>More control</td></tr></tbody></table>

* Bonding-curve launch: no pool to create afterwards, but you don't hold any of the tokens and have to buy them. There are no features either, so the team has almost no control.
* Creating a token: all tokens land in your own address, but you have to create the pool manually. The team has more control and can add different features.

Besides [creating a token](https://sol.gtokentool.com/en/Token/createToken), GTokenTool also supports [bonding-curve launches on Pump](https://sol.gtokentool.com/en/pump/bundle) and [launches on LetsBonk](https://sol.gtokentool.com/en/LetsBonk/createToken), along with a set of bundled trading tools that make trading faster.

### 13. Who holds the token's authorities, and how do I change features?

* Some tokens have authorities, some don't (standard tokens, for example). If yours does, the authority belongs to the wallet that paid the creation fee by default. You can use those authorities or renounce them through our console or the authority management tool.
* [Manage a token on Solana](https://sol.gtokentool.com/), [BSC multi-chain token console](https://www.gtokentool.com/managetokens).

<figure><img src="../.gitbook/assets/en-misc-sol-tool-search.png" alt=""><figcaption><p>Search the tool list to find the console actions for a token</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-misc-sol-manage-tokens.png" alt=""><figcaption><p>Manage Solana tokens: load the token first, then use its console</p></figcaption></figure>

### 14. What do I need before creating a token?

* **Wallet (app or extension):** on a computer, install Chrome plus a wallet extension; we recommend MetaMask and the OKX Web3 wallet extension. On a phone, we recommend the OKX, TokenPocket, and MetaMask apps.
* **Assets:** the wallet app generates an address for you, and that address needs enough to cover the creation fee. To create a token on BSC, hold at least 0.05 BNB.
