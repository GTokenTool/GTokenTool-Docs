---
description: "Create a Cetus pool on Sui: set up a CLMM pool and seed it with initial liquidity."
---

# Create a Cetus pool and add liquidity on Sui

Cetus is one of the larger decentralized exchanges (DEXs) in the Sui ecosystem. It works much like Uniswap V3, and its core protocol is a CLMM (concentrated liquidity market maker). This guide walks through creating a pool on Cetus and seeding it with initial liquidity.

Note: Cetus cannot create AMM pools, only CLMM pools.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Before you start

1. Install Sui Wallet (now called Slush) and back it up: [Sui Wallet setup and usage](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Make sure the wallet holds enough SUI to pay gas.
3. Have the two tokens for the pair ready, with balances large enough to seed the initial liquidity.

<figure><img src="../.gitbook/assets/image (443).png" alt=""><figcaption></figcaption></figure>

## Steps

### 1. Connect your wallet

Open the Cetus website: [https://app.cetus.zone/](https://app.cetus.zone/), then click **Connect wallet** in the top right.

<figure><img src="../.gitbook/assets/image (448).png" alt=""><figcaption></figcaption></figure>

Choose the wallet app you use:

<figure><img src="../.gitbook/assets/Snipaste_2026-12-09_18-45-39.png" alt=""><figcaption></figcaption></figure>

Once connected, your wallet address shows in the top right. Click **Earn** → **Pools** in the upper left, or open [https://app.cetus.zone/pools](https://app.cetus.zone/pools) directly:

{% embed url="https://app.cetus.zone/pools" %}

<figure><img src="../.gitbook/assets/image (449).png" alt=""><figcaption></figcaption></figure>

### 2. Go to the pool creation page

<figure><img src="../.gitbook/assets/image (450).png" alt=""><figcaption></figcaption></figure>

### 3. Choose the token pair

<figure><img src="../.gitbook/assets/image (452).png" alt=""><figcaption></figcaption></figure>

To edit the pair, click the token you want to change and pick another one; you can also paste a token address to search. The example pairs SUI with GToken (a token of your own).

<figure><img src="../.gitbook/assets/image (453).png" alt=""><figcaption></figcaption></figure>

When the pair looks right, click continue:

<figure><img src="../.gitbook/assets/image (456).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (457).png" alt=""><figcaption></figcaption></figure>

### 4. Choose the deposit amount and put the tokens in the pool

Set the deposit amount; these tokens go into the pool once it is created:

<figure><img src="../.gitbook/assets/image (458).png" alt=""><figcaption></figcaption></figure>

Click create:

<figure><img src="../.gitbook/assets/image (459).png" alt=""><figcaption></figcaption></figure>

Check the pool details you just set, then click the button:

<figure><img src="../.gitbook/assets/image (461).png" alt=""><figcaption></figcaption></figure>

A wallet confirmation pops up:

<figure><img src="../.gitbook/assets/image (462).png" alt=""><figcaption></figcaption></figure>

Confirm the transaction and the pool is created with liquidity added:

<figure><img src="../.gitbook/assets/image (463).png" alt=""><figcaption></figcaption></figure>

### 5. Find the new pool

Go back to the page from step 1, enter the token address, and click **All pools**. The Cetus front end usually needs about 3 minutes to show a new pool:

<figure><img src="../.gitbook/assets/image (465).png" alt=""><figcaption></figcaption></figure>

The pool you just created shows up:

<figure><img src="../.gitbook/assets/image (464).png" alt=""><figcaption></figcaption></figure>

## Results and notes

* The pool is created as soon as you confirm the transaction, and liquidity goes in with it.
* Cetus only creates CLMM pools; if you need an AMM pool, use another platform.
* A new pool can take about 3 minutes to appear on the front end. That is normal.
* This flow runs on Cetus's own platform, so gas and pool creation rules follow what Cetus shows on the page.

## FAQ

### Q: Why can't I create an AMM pool?

**A:** Cetus only supports CLMM concentrated liquidity pools, not traditional AMM pools. If you need an AMM pool, use a platform that supports AMM.

### Q: The pool is created but not showing on the front end?

**A:** The Cetus front end lags about 3 minutes. Wait a moment and search the token address again.

### Q: Does the deposit go into the pool right away?

**A:** Yes. When you confirm the creation transaction, the amount you set goes into the pool with it.

## Connect with GTokenTool

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
