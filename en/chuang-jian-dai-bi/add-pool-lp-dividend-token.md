---
description: "Add pool (LP dividend) token: the trading tax is paid to liquidity providers by LP weight, 0.05 BNB to deploy on BSC"
---

# Add pool (LP dividend token)

**[Open the tool](https://www.gtokentool.com/en/tokenfactory?chainId=56)** <!-- tool-cta -->

An add pool (LP dividend) token pays part of the buy and sell fee to actual liquidity providers, weighted by LP: addresses that added liquidity to the pool and hold LP tokens get a share. It fits projects that want a deeper pool, lower slippage, and rewards for long-term market making.

## Video tutorial

{% embed url="https://youtu.be/WJdb8kRyzGc" %}

Dividends go to LPs only, so liquidity has to exist first. The **minimum add-pool amount** on the page rejects add-liquidity transactions below the threshold.

## Before you start

1. An EVM wallet: MetaMask or any browser wallet that supports your target network. For setup, see [Install MetaMask](../fu-zhu-xin-xi/install-metamask.md).
2. Cost: the platform deployment fee for an add pool (LP dividend) token on BSC is **0.05 BNB**; on other networks, go by the create page. Gas is extra.
3. Token details: name, symbol, decimals (18 by default), and total supply. Decimals and supply cannot be changed once on-chain.
4. Marketing wallet: the address that receives the marketing fee. Click **Use current wallet** to fill it in.
5. Dividend settings: minimum add-pool amount, exchange/router, base token, and dividend token.

## Steps

### 1. Pick a network and connect your wallet

Open the token creation page at [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), pick the network from the menu at the top, click **Connect wallet** in the top right, and choose **Injected** (a browser extension wallet such as MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Pick the network from the menu at the top</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Choose Injected when connecting a wallet</p></figcaption></figure>

### 2. Select add pool (LP dividend) and fill in the basics

Under **Choose a token type**, click **LP rewards token**, then enter the token name, symbol, decimals, total supply, and marketing wallet address.

<figure><img src="../.gitbook/assets/en-lp-form1-2026-12.png" alt=""><figcaption><p>Select LP rewards token and fill in the basics</p></figcaption></figure>

### 3. Set the trading pair and dividend settings

Enter the **minimum liquidity deposit** in the amount of the pair token that actually goes into the Pair: 5 for USDT, or the equivalent amount for BNB. Add-liquidity transactions below that amount revert.

Then pick the exchange/router, quote token, and reward token. Turn on **Buy / sell fee settings** to set the buy and sell tax and the LP dividend share.

<figure><img src="../.gitbook/assets/en-lp-form2-2026-12.png" alt=""><figcaption><p>Enter the minimum liquidity deposit, then pick the exchange and tokens</p></figcaption></figure>

### 4. Check the fee and deploy

Confirm the **platform deployment fee** is **0.05 BNB**; the wallet network fee is charged separately. Click **Create token**, check the network, platform fee, and gas in your wallet, confirm, and wait for the transaction to land.

<figure><img src="../.gitbook/assets/en-lp-fee-2026-12.png" alt=""><figcaption><p>Check the platform fee, then click Create token</p></figcaption></figure>

### 5. After deployment

The page shows the contract address and a **Token management** entry. To make the token tradable you still need to create a pool and add liquidity yourself, and dividends only start once there are LPs and volume.

## Results and notes

* Dividends go to LP holders only; addresses that never added liquidity get none.
* Add-liquidity transactions below the minimum add-pool amount revert, so check the actual amount in the pair token before you set it.
* Dividends come from buy and sell fees, so with low volume they are small.
* By default only DEX buys and sells are taxed. Turn on the transfer fee and wallet-to-wallet transfers are taxed too.

## FAQ

### Q: What does minimum add-pool amount mean

**A:** It is measured in the amount of the pair token that actually goes into the Pair. Add-liquidity transactions below that amount fail and revert.

### Q: Who receives LP dividends

**A:** Addresses that added liquidity to that pool and hold LP tokens, paid out by LP share.

### Q: Do I get dividends without adding liquidity

**A:** No. LP dividends only go to liquidity providers.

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

