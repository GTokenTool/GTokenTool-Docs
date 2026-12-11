---
description: "Add or remove a position in Uniswap V3 concentrated liquidity: set the fee tier and price range."
---

# How to add / remove liquidity on Uniswap V3

Uniswap V3 uses concentrated liquidity: you can provide liquidity inside a single price range, which is more capital efficient than V2, but your position stops earning fees once the price leaves that range. Tokens with dividends, transfer taxes, or similar mechanics can only go into V2, not V3.

## Before you start

1. An EVM wallet ([MetaMask setup guide](../fu-zhu-xin-xi/install-metamask.md)), switched to the right network.
2. The native coin for gas, plus both tokens you want to pool.
3. The pair, the fee tier, and the price range you want.
4. Keep tokens with custom mechanics (dividends, transfer taxes, and so on) out of V3.

## Steps

### 1. Open pools and start a new position

Click **Pools** → **+ New Position** and select two tokens.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-position.png" alt=""><figcaption><p>Selecting the pair and the fee tier</p></figcaption></figure>

### 2. Choose the fee tier

0.05% suits stablecoin pairs, 0.3% suits regular assets, and 1% suits low-cap assets. A higher fee tier earns more per trade but may see fewer trades.

### 3. Set the price range

Min Price is the lower bound, Max Price the upper bound, and Current Price the price you're trading at now. The narrower the range, the more capital efficient the position, but the more easily the price leaves it and fees stop.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-price-range.png" alt=""><figcaption><p>Setting the price range</p></figcaption></figure>

### 4. Enter amounts and approve

The first time you provide liquidity for a token you need to approve it. With USDT, click **Approve USDT**, wait for the approval, then click **Add**.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-deposit-amounts.png" alt=""><figcaption><p>Entering the deposit amounts</p></figcaption></figure>

### 5. Confirm the deposit

Click **Add** again to confirm and wait for the transaction to land. The position then shows on the pools page.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-review.png" alt=""><figcaption><p>Reviewing the deposit before Create</p></figcaption></figure>

### 6. Check the position receipt

Click **In range** to see the NFT that represents the position. It shows the pair, fee tier, ID, and price range.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-position-nft.png" alt=""><figcaption><p>The position NFT with its ID and tick range</p></figcaption></figure>

### 7. Remove liquidity

On the pools page, click **Remove Liquidity** and enter the amount to withdraw. To pull everything, click `Max`, then click **Remove**.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-modal.png" alt=""><figcaption><p>Setting the withdrawal amount to 100%</p></figcaption></figure>

Confirm again and wait for the transaction. The position NFT stays in your wallet after the withdrawal, but Uniswap marks it as Inactive.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-review.png" alt=""><figcaption><p>Confirming the removal</p></figcaption></figure>

## Results and notes

* A V3 position is an NFT representing your liquidity in one price range. After you withdraw, the NFT can remain, but it becomes inactive.
* V3 doesn't support LP dividends, holder dividends, or other complex contracts; it only supports standard tokens. Tokens with custom mechanics must go into V2.
* Once the price leaves your range the position stops earning fees and may hold only one side of the pair, so you have to adjust the range yourself.
* V3 pools are harder to lock on third-party lock platforms than V2 pools. Check before you commit to long-term liquidity.
* On Arbitrum, Uniswap only offers V3; if you need V2 mechanics, use SushiSwap V2.

## FAQ

### Q: V3 or V2?

**A:** Use V3 for standard tokens when you want better capital efficiency. Use V2 for tokens with dividends, transfer taxes, or other mechanics.

### Q: Is a narrower price range better?

**A:** A narrower range is more capital efficient, but the price leaves it more easily and fees stop. Set it based on your view of the price, not just the highest projected yield.

### Q: Why do I still see the position NFT after withdrawing?

**A:** A V3 position is an NFT. After you remove the liquidity the NFT can remain, but Uniswap marks it inactive and it no longer earns fees.

### Q: Can V3 pools be locked?

**A:** Third-party lock platforms have limited V3 support. If you need a long-term lock commitment, create a V2 pool first and then use a lock tool.

### Q: Why can't tokens with dividends go into V3?

**A:** V3 only supports standard ERC-20 tokens. Dividend, transfer tax, and similar mechanics may not work correctly in a V3 pool and can even make trades fail.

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
