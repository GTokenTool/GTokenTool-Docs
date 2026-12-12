---
description: "Marketing and liquidity token: the trading tax goes to the marketing wallet and flows back into liquidity, 0.05 BNB to deploy on BSC"
---

# Marketing and liquidity token

**[Open the tool](https://www.gtokentool.com/en/tokenfactory?chainId=56)** <!-- tool-cta -->

A marketing and liquidity token takes a fee on buys and sells, sends part to a marketing wallet, puts part back into the liquidity pool, and can burn part as well. The marketing budget builds up from real trading instead of manual top-ups, which suits projects with an ongoing promotion budget.

## Video tutorial

{% embed url="https://youtu.be/St1s7sSG4ug" %}

Buy and sell tax rates are set separately, and the portion that flows back keeps adding to the pool, so liquidity deepens as volume grows.

## Before you start

1. An EVM wallet: MetaMask or any browser wallet that supports your target network. For setup, see [Install MetaMask](../fu-zhu-xin-xi/install-metamask.md).
2. Cost: the platform deployment fee for a marketing and liquidity token on BSC is **0.05 BNB**; on other networks, go by the create page. Gas is extra.
3. Token details: name, symbol, decimals (18 by default), and total supply. Decimals and supply cannot be changed once on-chain.
4. Marketing wallet: the address that receives the marketing fee. Click **Use current wallet** to fill it in.
5. Trading pair: the exchange/router and base token. Use a standard ERC-20 with no tax.

## Steps

### 1. Pick a network and connect your wallet

Open the token creation page at [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), pick the network from the menu at the top, click **Connect wallet** in the top right, and choose **Injected** (a browser extension wallet such as MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Pick the network from the menu at the top</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Choose Injected when connecting a wallet</p></figcaption></figure>

### 2. Select marketing and liquidity token and fill in the basics

Under **Choose a token type**, click **Marketing + liquidity token**, then enter the token name, symbol, decimals, total supply, and marketing wallet address.

<figure><img src="../.gitbook/assets/en-marketing-form1-2026-12.png" alt=""><figcaption><p>Select Marketing + liquidity token and fill in the basics</p></figcaption></figure>

### 3. Set the trading pair and feature options

Under **Pair and reward settings**, pick the exchange/router and quote token, for example PancakeSwap V2 + BNB. The portion of the fee that flows back is added to this pool automatically.

Turn on the **Options** you need: trading start, buy/sell fee settings (marketing/reflow/burn split), anti-bot, increase holder addresses, buy limits, transfer fee, referral rebates. With **Buy / sell fee settings** off, no buy or sell tax is charged, and other options such as buy limits do not take effect either.

<figure><img src="../.gitbook/assets/en-marketing-form2-2026-12.png" alt=""><figcaption><p>Pick the exchange and quote token, then set fees and options as needed</p></figcaption></figure>

### 4. Check the fee and deploy

Confirm the **platform deployment fee** is **0.05 BNB**; the wallet network fee is charged separately. Click **Create token**, check the network, platform fee, and gas in your wallet, confirm, and wait for the transaction to land.

<figure><img src="../.gitbook/assets/en-marketing-fee-2026-12.png" alt=""><figcaption><p>Check the platform fee, then click Create token</p></figcaption></figure>

### 5. After deployment

The page shows the contract address and a **Token management** entry. To make the token tradable you still need to add liquidity with the pool tool.

## Results and notes

* The sell fee goes to the marketing wallet, the flowing-back portion tops up liquidity automatically, and you decide the burn share in the fee settings.
* Buy and sell tax rates can differ; set each one in the buy/sell fee settings.
* By default only DEX buys and sells are taxed. Turn on the transfer fee and wallet-to-wallet transfers are taxed too.
* Which parameters you can still change after deployment is whatever the token console offers.

## FAQ

### Q: How is the marketing fee split

**A:** Set the marketing, reflow, and burn shares under **Buy/sell fee settings**. The marketing share goes to the marketing wallet, the reflow share goes back into the pool, and the burn share goes to the black hole address.

### Q: What happens if I leave buy/sell fees off

**A:** No buy or sell tax is charged and nothing flows back to marketing; settings such as buy limits do not take effect either.

### Q: Do transfers get taxed

**A:** By default tax applies only to DEX buys and sells. Turn on **Transfer fee** and wallet-to-wallet transfers are taxed too.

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

