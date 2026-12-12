---
description: "Black hole dividend token: part of the trading tax is burned and part rewards the addresses that burn, 0.01 BNB to deploy on BSC"
---

# Create a black hole dividend token

**[Open the tool](https://www.gtokentool.com/en/tokenfactory?chainId=56)** <!-- tool-cta -->

A black hole dividend token takes a fee on buys and sells. Part of it goes to the black hole address and is burned, and part rewards the holders who burn their own tokens by sending them to that address. You choose the dividend currency and the tax split at deployment, and the dividend currency cannot be changed afterward.

Dividends come from real volume and from people burning their own tokens; they do not appear out of nowhere. The contract logic is complex and gas per trade runs high, so avoid it on expensive chains like Ethereum.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=N_6A1fiSdr8" %}

## Before you start

1. An EVM wallet: MetaMask or any browser wallet that supports your target network. For setup, see [Install MetaMask](../fu-zhu-xin-xi/install-metamask.md).
2. Cost: the platform deployment fee for a black hole dividend token on BSC is **0.01 BNB**; on other networks, go by the create page. Gas is extra.
3. Token details: name, symbol, decimals (18 by default), and total supply. Decimals and supply cannot be changed once on-chain.
4. Marketing wallet: the address that receives the marketing fee. Click **Use current wallet** to fill it in.
5. Dividend settings: exchange/router, base token, and dividend token. Use standard ERC-20 tokens with no tax for both the base token and the dividend token; the dividend token cannot be changed after deployment.

## Steps

### 1. Pick a network and connect your wallet

Open the token creation page at [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), pick the network from the menu at the top, click **Connect wallet** in the top right, and choose **Injected** (a browser extension wallet such as MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Pick the network from the menu at the top</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Choose Injected when connecting a wallet</p></figcaption></figure>

### 2. Select black hole dividend and fill in the basics

Under **Choose a token type**, click **Burn token**, then enter the token name, symbol, decimals, total supply, and marketing wallet address.

<figure><img src="../.gitbook/assets/en-blackhole-form1-2026-12.png" alt=""><figcaption><p>Select Burn token and fill in the basics</p></figcaption></figure>

### 3. Set the trading pair and dividends

Under **Pair and reward settings**, pick the exchange/router, quote token, and reward token, for example PancakeSwap V2 + BNB + BNB.

Turn on the **Options** you need below; each toggle expands into its own settings:

* **Trading start**: open trading immediately or schedule a time. With this off, trading stays disabled after creation and you can enable it later from the console.
* **Buy/sell fee settings**: set buy and sell tax separately and split each one across the marketing wallet, black hole, liquidity pool, and dividends.
* **Anti-bot**: addresses that trade within a set number of seconds after trading opens get blocklisted.
* **Increase holder addresses**: each trade sends the smallest unit of the token to a number of random addresses.
* **Buy limits**: cap the size of a single buy or sell and the maximum holding per address.
* **Transfer fee**: also charge tax on wallet-to-wallet transfers. By default only DEX buys and sells are taxed.
* **Referral rebates**: a user transfers 1 token to bind a referrer and earns rebates by tier.

<figure><img src="../.gitbook/assets/en-blackhole-form2-2026-12.png" alt=""><figcaption><p>Pick the quote and reward token, then turn on the options you need</p></figcaption></figure>

### 4. Check the fee and deploy

Scroll down to **Deploy** and confirm the platform deployment fee is **0.01 BNB**; the wallet network fee is charged separately. Click **Create token**, check the network, platform fee, and gas in your wallet, confirm, and wait for the transaction to land.

<figure><img src="../.gitbook/assets/en-blackhole-fee-2026-12.png" alt=""><figcaption><p>Check the platform fee, then click Create token</p></figcaption></figure>

### 5. After deployment

The page shows the contract address and a **Token management** entry. Right after creation the token can only be transferred, not traded; add liquidity with the pool tool before anyone can buy or sell.

## Results and notes

* The dividend token is fixed at deployment and cannot be changed later.
* The black hole address has no private key (`0x000000000000000000000000000000000000dEaD`), so burns are irreversible.
* By default only DEX buys and sells are taxed. Turn on the transfer fee and wallet-to-wallet transfers are taxed too.
* Dividends depend on real volume and on people burning tokens, so with low volume they are small.
* The logic is complex and gas per trade is higher than a standard token; avoid it on chains with expensive gas.

## FAQ

### Q: How are dividends calculated

**A:** Payouts are weighted by how much each address has burned against total burns across the token, so burning more earns a bigger share. The dividend token and the split are set at deployment.

### Q: Can I change the dividend token

**A:** No. It is written into the contract at deployment and cannot be changed after.

### Q: Do transfers get taxed

**A:** By default tax applies only to DEX buys and sells, not wallet-to-wallet transfers. If you enable **Transfer fee**, transfers are taxed too.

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
