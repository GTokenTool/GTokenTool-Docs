---
description: "Add liquidity on Arbitrum's Uniswap V3: set the fee tier and price range, then confirm the position."
---

# How to add liquidity on Arbitrum

Arbitrum is an Ethereum Layer 2 with lower gas than mainnet. Uniswap runs V3 on Arbitrum, so this guide adds a concentrated liquidity position through Uniswap V3.

## Before you start

1. An EVM wallet ([MetaMask setup guide](../fu-zhu-xin-xi/metamask-installation.md)), switched to Arbitrum One.
2. ETH in the wallet for gas on Arbitrum, plus both tokens you want to pool.
3. The pair, the fee tier, and the price range you want.
4. Tokens with dividends, transfer taxes, or similar mechanics should not go into Uniswap V3; use SushiSwap V2 instead.

## Steps

### 1. Connect your wallet and open V3 pools

Open the [Uniswap swap page](https://app.uniswap.org/swap?chain=arbitrum), switch the wallet network to Arbitrum, connect your wallet, and open the V3 pools page.

<figure><img src="../.gitbook/assets/1 (6).png" alt=""><figcaption><p>Connecting to Arbitrum</p></figcaption></figure>

### 2. Start a new position

Click **New Position** and select the two tokens you want to provide liquidity for.

<figure><img src="../.gitbook/assets/2 (3).png" alt=""><figcaption><p>Creating a position</p></figcaption></figure>

### 3. Set the price range

Set Min Price and Max Price. A narrower range is more capital efficient, but the price leaves it more easily.

<figure><img src="../.gitbook/assets/3 (3).png" alt=""><figcaption><p>Setting the price range</p></figcaption></figure>

### 4. Choose the fee tier

0.05% suits stablecoin pairs, 0.3% suits regular assets, and 1% suits low-cap assets.

<figure><img src="../.gitbook/assets/4 (3).png" alt=""><figcaption><p>Choosing the fee tier</p></figcaption></figure>

### 5. Enter both amounts

Fill in the amount of each token as the page prompts, and check the ratio and the estimated position details.

<figure><img src="../.gitbook/assets/5 (2).png" alt=""><figcaption><p>Entering the amounts</p></figcaption></figure>

### 6. Approve and submit

A token you haven't used before needs an approval first; then confirm the deposit in your wallet. On success the position NFT appears on the pools page.

<figure><img src="../.gitbook/assets/6 (2).png" alt=""><figcaption><p>Confirming the deposit</p></figcaption></figure>

You remove liquidity from position management on the same pools page.

## Results and notes

* Uniswap on Arbitrum only offers V3, not V2; if you need V2 mechanics, use SushiSwap V2.
* A V3 position is an NFT. Once the price leaves your range the position stops earning fees and may hold only one side of the pair.
* Tokens with dividends, transfer taxes, or similar mechanics should not go into V3; they may not work correctly.
* Adding liquidity, approving, and removing liquidity all cost gas on Arbitrum. Check the network and contract address before you submit.

## FAQ

### Q: Why is there no Uniswap V2 on Arbitrum?

**A:** Uniswap only deployed V3 on Arbitrum. If you need V2-style liquidity, use a DEX that supports V2, such as SushiSwap V2.

### Q: How should I set the price range?

**A:** Set it based on your view of the price. A narrower range is more capital efficient but stops earning fees once the price leaves it; a wider range needs less attention but is less efficient.

### Q: Does the NFT stay after I remove liquidity?

**A:** The V3 position NFT can remain, but it shows as inactive and no longer earns fees.

### Q: Can I pool a token with dividends?

**A:** Not recommended. Uniswap V3 only suits standard tokens; tokens with custom mechanics should use a V2 pool.

## Connect with GTokenTool

* **Telegram community:** [Join the official group](https://t.me/gtokentool)
* **Twitter (X):** [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs:** [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code:** [Visit the GitHub repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video tutorials:** [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool may change, update, or withdraw this notice at any time at its sole discretion and for any reason, without prior notice.
>
> The information above is for reference only. GTokenTool does not recommend or guarantee any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries substantial risk. **Invest with caution.**
