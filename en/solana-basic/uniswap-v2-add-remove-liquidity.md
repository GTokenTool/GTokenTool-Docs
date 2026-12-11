---
description: "Create or add liquidity on Uniswap V2: set both amounts, approve, and confirm."
---

# How to add / remove liquidity on Uniswap V2

Uniswap V2 uses an automated market maker (AMM) model: you deposit two tokens into a pool at a ratio, receive LP tokens, and earn a share of the trading fees. Tokens with dividends, transfer taxes, or similar mechanics generally need a V2 pool.

## Before you start

1. An EVM wallet ([MetaMask setup guide](../fu-zhu-xin-xi/install-metamask.md)), switched to Ethereum.
2. ETH in the wallet for gas, plus both tokens you want to pool.
3. The token contract address and a base asset (ETH, USDT, or another standard token).
4. Both amounts, and the starting price you want.

## Steps

### 1. Open the Uniswap pool page and connect your wallet

Open: [https://app.uniswap.org/pool](https://app.uniswap.org/pool)

Click **Pools**, then connect your wallet.

<figure><img src="../.gitbook/assets/en-solb-uniswap-pools-page.png" alt=""><figcaption><p>The Pools page, before a wallet is connected</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-uniswap-choose-wallet.png" alt=""><figcaption><p>Choosing a wallet</p></figcaption></figure>

### 2. Select V2 pools

<figure><img src="../.gitbook/assets/en-solb-uniswap-select-v2.png" alt=""><figcaption><p>Switching the new position to a v2 position</p></figcaption></figure>

### 3. Create a pool or add V2 liquidity

Once the V2 page is open, you'll see any liquidity you already added; if there is none, it shows "no liquidity found".

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-add.png" alt=""><figcaption><p>The v2 create-pool page with a fixed 0.3% fee</p></figcaption></figure>

* **Create pair**: start a new pair. Use this the first time you add liquidity.
* **Import pool**: bring in an existing pool.
* **Add V2 liquidity**: top up liquidity in a pool that already exists.

### 4. Pick the tokens and set the price ratio

Find the token by contract address and pair it with ETH (or another base asset).

<figure><img src="../.gitbook/assets/en-solb-uniswap-token-address.png" alt=""><figcaption><p>Searching for the token by contract address</p></figcaption></figure>

Enter both amounts. The ratio sets the starting price.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-amounts.png" alt=""><figcaption><p>Entering both amounts</p></figcaption></figure>

### 5. Approve and confirm

Click **Approve** and confirm the approval in your wallet, then click **Supply** and confirm in your wallet to add the liquidity. Once both steps land, the LP tokens are in your wallet.

## Results and notes

* You get LP tokens for the pool, and they earn you a share of that pair's trading fees.
* The first time you pool a given token you need to approve it; later additions usually skip the approval.
* Removing liquidity returns both tokens at the current ratio, so the amounts can differ from what you deposited. Impermanent loss is possible.
* If the pool doesn't exist yet, the first deposit creates the pair; check the ratio and starting price before you submit.
* Every step costs gas. Check the amount and contract address in your wallet before confirming.

## FAQ

### Q: What is a liquidity pool?

**A:** Two tokens locked in a smart contract. Traders buy and sell against them, and liquidity providers earn a share of the fees.

### Q: What's the difference between Uniswap V2 and V3?

**A:** V2 covers the full price range and accepts any standard token. V3 uses concentrated liquidity and only suits standard tokens; tokens with custom mechanics should go into V2.

### Q: What happens to my assets after I add liquidity?

**A:** Both tokens go into the pool and you receive LP tokens. Their value moves with the price, and when you redeem you get both sides back at the current ratio. Impermanent loss is possible.

### Q: How is pool liquidity calculated?

**A:** V2 uses `x × y = k`. The product of the two reserves stays constant, and every trade shifts the ratio and the price.

### Q: Can I exit whenever I want?

**A:** Yes. There is no platform fee to remove liquidity, only gas; you redeem both tokens at the current ratio.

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
