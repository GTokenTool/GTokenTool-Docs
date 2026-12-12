---
description: "NFT dividend + LP dividend token: the trading tax is split between NFT holders and LPs, 0.05 BNB to deploy on BSC"
---

# NFT dividend + LP dividend token

**[Open the tool](https://www.gtokentool.com/en/tokenfactory?chainId=56)** <!-- tool-cta -->

An NFT dividend + LP dividend token splits the buy and sell fee between two groups: addresses that hold a specific NFT collection, and the LPs that added liquidity to the pool. It fits projects that already have an NFT community and want to tie the NFT to the token.

## Video tutorial

{% embed url="https://youtu.be/QK8DcUxqw9k" %}

The NFT contract has to be a non-burnable collection issued by the platform. Another ERC-721 can make the card scan miss holders or make dividends fail to pay out.

## Before you start

1. An EVM wallet: MetaMask or any browser wallet that supports your target network. For setup, see [Install MetaMask](../fu-zhu-xin-xi/install-metamask.md).
2. Cost: the platform deployment fee for an NFT dividend + LP dividend token on BSC is **0.05 BNB**; on other networks, go by the create page. Gas is extra.
3. Token details: name, symbol, decimals (18 by default), and total supply. Decimals and supply cannot be changed once on-chain.
4. NFT contract address: only non-burnable NFT collections issued by the platform are supported.
5. Dividend settings: dividend per NFT per payout (priced in the dividend token, 0.005 by default), minimum add-pool amount, exchange/router, base token, and dividend token.

## Steps

### 1. Pick a network and connect your wallet

Open the token creation page at [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), pick the network from the menu at the top, click **Connect wallet** in the top right, and choose **Injected** (a browser extension wallet such as MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Pick the network from the menu at the top</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Choose Injected when connecting a wallet</p></figcaption></figure>

### 2. Select NFT dividend + LP dividend and fill in the basics

Under **Choose a token type**, click **NFT rewards + LP rewards**, then enter the token name, symbol, decimals, total supply, and marketing wallet address.

<figure><img src="../.gitbook/assets/en-nft-form1-2026-12.png" alt=""><figcaption><p>Select NFT rewards + LP rewards and fill in the basics</p></figcaption></figure>

### 3. Set the NFT, trading pair, and dividends

Fill in, in order:

* **NFT contract address**: only non-burnable NFT collections issued by the platform.
* **Reward per NFT**: priced in the reward token, 0.005 by default. On a buy, sell, or ordinary transfer the contract checks the reward router balance and pays out automatically.
* **Minimum liquidity deposit**: measured in the amount of the pair token that actually goes into the Pair; add-liquidity transactions below it revert.
* **Exchange / router, quote token, and reward token.**

<figure><img src="../.gitbook/assets/en-nft-form2-2026-12.png" alt=""><figcaption><p>Enter the NFT contract and reward per NFT, then pick the exchange and tokens</p></figcaption></figure>

### 4. Check the fee and deploy

Confirm the **platform deployment fee** is **0.05 BNB**; the wallet network fee is charged separately. Click **Create token**, check the network, platform fee, and gas in your wallet, confirm, and wait for the transaction to land.

<figure><img src="../.gitbook/assets/en-nft-fee-2026-12.png" alt=""><figcaption><p>Check the platform fee, then click Create token</p></figcaption></figure>

### 5. After deployment

The page shows the contract address and a **Token management** entry. To make the token tradable you still need to add liquidity with the pool tool, and NFT and LP dividends only start once there is volume.

## Results and notes

* The NFT contract must be a non-burnable collection issued by the platform, or holders may be missed or dividends may not go out.
* NFT dividends and LP dividends are paid at the same time, and the split between them is set in the fee settings.
* Dividends come from buy and sell fees, so with low volume they are small.
* By default only DEX buys and sells are taxed. Turn on the transfer fee and wallet-to-wallet transfers are taxed too.

## FAQ

### Q: Can I use my own NFT contract

**A:** Not recommended. Only non-burnable collections issued by the platform are supported; another ERC-721 can make the card scan miss holders or stop dividends from being paid out.

### Q: How are NFT dividends paid

**A:** On a buy, sell, or ordinary transfer the contract checks the dividend router balance and sends each NFT holder the configured amount per NFT automatically.

### Q: Can I adjust the NFT to LP dividend split

**A:** Yes. Set the NFT dividend and LP dividend shares separately under **Buy/sell fee settings**.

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

