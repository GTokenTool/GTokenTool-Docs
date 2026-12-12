---
description: "Holder dividend token: the trading tax is swapped into the dividend token and paid out by holdings, 0.05 BNB to deploy on BSC"
---

# Holder dividend token

**[Open the tool](https://www.gtokentool.com/en/tokenfactory?chainId=56)** <!-- tool-cta -->

A holder dividend token swaps part of the buy and sell fee into a dividend token you choose, then pays it out to holders who meet the minimum holding, weighted by how much they hold. The more you hold and the longer you hold it, the bigger your share.

## Video tutorial

{% embed url="https://youtu.be/iSrT1XM9Aco" %}

Dividends come from real trades, so volume decides how much gets paid out. The contract is more complex than a standard token and gas per trade is higher.

## Before you start

1. An EVM wallet: MetaMask or any browser wallet that supports your target network. For setup, see [Install MetaMask](../fu-zhu-xin-xi/install-metamask.md).
2. Cost: the platform deployment fee for a holder dividend token on BSC is **0.05 BNB**; on other networks, go by the create page. Gas is extra.
3. Token details: name, symbol, decimals (18 by default), and total supply. Decimals and supply cannot be changed once on-chain.
4. Marketing wallet: the address that receives the marketing fee. Click **Use current wallet** to fill it in.
5. Dividend settings: exchange/router, base token, and dividend token. Use standard ERC-20 tokens with no tax for both the base token and the dividend token.

## Steps

### 1. Pick a network and connect your wallet

Open the token creation page at [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), pick the network from the menu at the top, click **Connect wallet** in the top right, and choose **Injected** (a browser extension wallet such as MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Pick the network from the menu at the top</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Choose Injected when connecting a wallet</p></figcaption></figure>

### 2. Select holder dividend and fill in the basics

Under **Choose a token type**, click **Holder rewards token**, then enter the token name, symbol, decimals, total supply, and marketing wallet address.

<figure><img src="../.gitbook/assets/en-holder-form1-2026-12.png" alt=""><figcaption><p>Select Holder rewards token and fill in the basics</p></figcaption></figure>

### 3. Set the trading pair and dividend settings

Under **Pair and reward settings**, pick the exchange/router, quote token, and reward token. The reward token is what holders get paid in, for example BNB or a stablecoin.

Under **Options**, turn on **Buy / sell fee settings** and set the buy and sell tax plus the dividend share; details such as the payout threshold go in the expanded settings. On a dividend token with fees on, the buy and sell dividend fees cannot both be 0, or no dividends are produced.

<figure><img src="../.gitbook/assets/en-holder-form2-2026-12.png" alt=""><figcaption><p>Pick the reward token, then set the fees</p></figcaption></figure>

### 4. Check the fee and deploy

Confirm the **platform deployment fee** is **0.05 BNB**; the wallet network fee is charged separately. Click **Create token**, check the network, platform fee, and gas in your wallet, confirm, and wait for the transaction to land.

<figure><img src="../.gitbook/assets/en-holder-fee-2026-12.png" alt=""><figcaption><p>Check the platform fee, then click Create token</p></figcaption></figure>

### 5. After deployment

The page shows the contract address and a **Token management** entry. To make the token tradable you still need to add liquidity with the pool tool, and dividends only start once there is volume.

## Results and notes

* Dividends are weighted by holdings, so addresses below the minimum holding get nothing.
* Dividends come from buy and sell fees, so with low volume they are small.
* Fees that are not distributed, or that fail to swap, go back to the marketing wallet.
* By default only DEX buys and sells are taxed. Turn on the transfer fee and wallet-to-wallet transfers are taxed too.
* Dividend contracts use more gas, so they are a poor fit for heavy trading on expensive chains.

## FAQ

### Q: How do I qualify for dividends

**A:** Hold the token above the minimum holding set on the page. Once trades generate fees, they are distributed automatically by holding weight.

### Q: Can I change the dividend token

**A:** The dividend token is chosen at deployment. After that, what you can change is whatever the contract and console expose.

### Q: Why are there no dividends

**A:** Check that the token has real volume, that the dividend fee is not set to 0, and that your holdings clear the threshold.

### Q: Can the token be traded right after creation

**A:** No. Add liquidity with the pool tool first; only then can the token be bought and sold.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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

