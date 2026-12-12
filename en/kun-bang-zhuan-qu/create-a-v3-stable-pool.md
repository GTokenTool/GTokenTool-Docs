---
description: "Create a stablecoin pair on PancakeSwap V3 with a single token: pick the base asset, set the price and the amount, and build the pool in one on-chain step."
---

# Create a V3 stable pool

**[Open the tool](https://www.gtokentool.com/en/stableSwap?chainId=56)** <!-- tool-cta -->

GTokenTool's V3 stable pool deposits only your project token and places the liquidity on one side of a token × stablecoin pair, in a narrow range at the price you enter. It targets PancakeSwap V3 with a fixed 0.01% fee tier, which suits stablecoins, homogeneous tokens, and other assets whose price moves little.

The stable pool only supports **standard tokens**. If your token has a tax or other mechanics, use V2 liquidity instead.

## Before you start

1. A computer or a phone.
2. A BSC wallet ([MetaMask setup guide](../fu-zhu-xin-xi/install-metamask.md)).
3. The address of the token you're pooling, and it has to be a standard token (no tax, no transfer mechanics).
4. In the wallet: the project token + 0.02 BNB fee + gas.
5. A base asset: a stablecoin such as USDT / USDC / DAI, as offered in the page dropdown.

## Steps

### 1. Connect your wallet and confirm the network

Go to [https://www.gtokentool.com/stableSwap?chainId=56](https://www.gtokentool.com/stableSwap?chainId=56), click Connect wallet in the top right, choose the browser wallet (Injected / MetaMask), and switch to **BNB Chain**.

Once you're connected, the top right shows your wallet address.

<figure><img src="../.gitbook/assets/en-bz-stable-page.png" alt=""><figcaption><p>The Create V3 Stable Pool page, with BNB Chain and Connect wallet in the top right</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-stable-connect-modal.png" alt=""><figcaption><p>Connect wallet dialog: choose Injected for the browser wallet</p></figcaption></figure>

### 2. Choose the base asset

Exchange is fixed to **PancakeSwap V3**. Under Base asset, pick USDT, USDC, or DAI (whatever the dropdown offers).

The base asset is the stablecoin on the other side of the pool, and every price you enter later is quoted in it.

<figure><img src="../.gitbook/assets/en-bz-stable-base-asset.png" alt=""><figcaption><p>Exchange fixed to PancakeSwap V3, with USDT picked as the Quote token</p></figcaption></figure>

### 3. Enter the token address

Paste the project token's contract address into Token address. Once the contract is read, the page shows ticker · decimals and your wallet balance below.

{% hint style="info" %}
The stable pool only supports standard tokens. If your token has a tax, a transfer fee, or other mechanics, create a V2 liquidity pool instead of using the stable pool.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-stable-token-address.png" alt=""><figcaption><p>Token address entered: the page reads back "Cake · 18 decimals" and Balance: 250000</p></figcaption></figure>

### 4. Enter the price and the amount

* **Price**: `1 project token = ? base asset`. Enter 1 and 1 project token equals 1 USDT.
* **Amount**: how many project tokens go into the pool; Max fills in your current balance.

With the 0.01% fee tier, the page places liquidity on the token side only: when the token is token0 the range opens above the current price, and when it is token1 the range opens below. Check how the token and the base asset are ordered before you set a price, or the range opens the wrong way.

<figure><img src="../.gitbook/assets/en-bz-stable-full-card.png" alt=""><figcaption><p>Quote token, token address, Price "1 Cake = 1 USDT", and Amount to add, above Fee: 0.02 BNB</p></figcaption></figure>

### 5. Click "Add liquidity now"

Check Fee: 0.02 BNB and the amount, then click Add liquidity now.

The first time you use this token you have to approve it to the pool router, so your wallet pops up twice: **Approve** and **Create pool**. When the transaction succeeds, the page shows "Pool created" and the transaction hash.

<figure><img src="../.gitbook/assets/en-bz-stable-pool-created.png" alt=""><figcaption><p>Pool created: Transaction status confirmed and the Transaction hash</p></figcaption></figure>

## Results and notes

* Once the pool is live you hold a V3 position sitting inside the narrow range you set; the ordering of the token and the stablecoin decides which way the range opens.
* Stable pools only accept standard tokens. Tokens with a tax or other mechanics should go to V2 rather than being forced into a stable pool.
* A wrong price opens the range on the other side of the current price, and you have to remove the liquidity and start over; check the direction and the amount once more before you submit.
* The fee tier is fixed at 0.01%. The position stops earning fees once the price leaves the range, so it only suits assets that move little.
* The platform fee is 0.02 BNB, plus gas for the approval and pool creation; the Fee line on the page shows the current charge.

## FAQ

### Q: What is a single-sided V3 stable pool?

**A:** A concentrated liquidity pool on PancakeSwap V3 where you deposit only the token side and concentrate the liquidity in a narrow price range on a stablecoin pair. It uses capital more efficiently than V2 and has lower slippage.

### Q: Is it only for stablecoins?

**A:** The stable pool suits pegged assets trading close to 1:1. Volatile tokens fit V2 or a regular V3 range position better.

### Q: Do I need two tokens to create the pool?

**A:** No. The page only asks for the project token and converts the other side at your price; the base asset is just the quote currency and the pair leg.

### Q: Can a token with a tax use a stable pool?

**A:** No. The stable pool only supports standard tokens; tokens with a tax or other mechanics should use a V2 liquidity pool.

### Q: What does a price of 1 mean?

**A:** That 1 project token equals 1 base asset. The price decides where the liquidity range sits; a wrong direction puts the range on the other side of the current price, and you have to remove the liquidity and start over.

### Q: What does it cost?

**A:** The pool creation fee is 0.02 BNB, plus gas for the approval and pool creation. The Fee line on the page shows the current charge.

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
