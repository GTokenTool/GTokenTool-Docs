---
description: "Add or remove V2 liquidity on PancakeSwap: connect a wallet, pick the pair, approve, and pull your liquidity."
---

# How to add / remove liquidity on PancakeSwap

PancakeSwap is the DEX most people use on BSC. This guide follows the standard V2 flow: pair your token with BNB, USDT, or another base asset and add liquidity. Removing liquidity happens on the same liquidity page.

## Before you start

1. An EVM wallet ([MetaMask setup guide](../fu-zhu-xin-xi/install-metamask.md)), switched to BSC.
2. A little BNB in the wallet for gas, plus both tokens you want to pool.
3. The token contract address, so you don't pair with a fake token that uses the same name.
4. A target starting price. A V2 pool prices each side off the ratio you deposit.
5. Tokens with a transfer tax, dividend, or per-address limit can only go into V2, not V3.

## Steps

### 1. Connect your wallet

Open PancakeSwap: [https://pancakeswap.finance/?chain=bsc](https://pancakeswap.finance/?chain=bsc), then click Connect in the top right.

<figure><img src="../.gitbook/assets/en-solb-pancake-home.png" alt=""><figcaption><p>Opening PancakeSwap</p></figcaption></figure>

Choose MetaMask and confirm in your wallet.

<figure><img src="../.gitbook/assets/en-solb-pancake-connect-wallet.png" alt=""><figcaption><p>Choosing a wallet</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-wallet-connected.png" alt=""><figcaption><p>Wallet connected, shown on the portfolio page</p></figcaption></figure>

### 2. Open the liquidity page and choose V2

In the menu, go to **Earn** → **Farm / Liquidity**, or open the [liquidity positions page](https://pancakeswap.finance/liquidity/positions) directly.

<figure><img src="../.gitbook/assets/en-solb-pancake-liquidity-pools.png" alt=""><figcaption><p>The Liquidity / Farms page</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-positions.png" alt=""><figcaption><p>The My Positions page</p></figcaption></figure>

Click **Add liquidity**.

<figure><img src="../.gitbook/assets/en-solb-pancake-add-liquidity.png" alt=""><figcaption><p>The Add Liquidity page</p></figcaption></figure>

### 3. Choose the pair

Pick two tokens: usually BNB or USDT on the left, your own token on the right.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-pair.png" alt=""><figcaption><p>Choosing the pair</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-token-search.png" alt=""><figcaption><p>Searching for the token by contract address</p></figcaption></figure>

Once the pair is selected, make sure you pick **V2 liquidity**. V3 only works for standard tokens; anything with custom mechanics has to go into V2.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-v2.png" alt=""><figcaption><p>Choosing V2</p></figcaption></figure>

### 4. Enter amounts, approve, and add

Enter the amount for each side according to your plan. The ratio between them sets the starting price: 1000 USDT plus 1000 tokens means the token opens at 1 USD.

<figure><img src="../.gitbook/assets/en-solb-pancake-enter-amounts.png" alt=""><figcaption><p>Entering both amounts</p></figcaption></figure>

Approve USDT, then your token, one after the other.

<figure><img src="../.gitbook/assets/en-solb-pancake-enable-usdt.png" alt=""><figcaption><p>Enable USDT to approve the token</p></figcaption></figure>

After both approvals go through, click **Add** and confirm in your wallet. The pool shows up on the liquidity page right after.

<figure><img src="../.gitbook/assets/14.jpg" alt=""><figcaption><p>Liquidity added</p></figcaption></figure>

### 5. Remove liquidity

Find your position on the liquidity page and click **Manage this pair**.

<figure><img src="../.gitbook/assets/en-solb-pancake-position-actions.png" alt=""><figcaption><p>Opening the position expands its manage actions</p></figcaption></figure>

Click **Remove**.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-form.png" alt=""><figcaption><p>The Remove BNB-USDT Liquidity page</p></figcaption></figure>

Choose how much to withdraw: 50% pulls half, `Max` pulls 100%.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-percentage.png" alt=""><figcaption><p>Choosing 50%</p></figcaption></figure>

Click approve and confirm in your wallet.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-enable.png" alt=""><figcaption><p>Click Enable to approve the LP token</p></figcaption></figure>

<figure><img src="../.gitbook/assets/19.jpg" alt=""><figcaption><p>Confirm in your wallet</p></figcaption></figure>

Click **Remove** again and confirm each transaction; the liquidity comes out. The position disappears from the liquidity page once it settles.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-confirm.png" alt=""><figcaption><p>The You will receive summary before Confirm</p></figcaption></figure>

<figure><img src="../.gitbook/assets/21.jpg" alt=""><figcaption><p>Waiting for the transaction</p></figcaption></figure>

<figure><img src="../.gitbook/assets/22.jpg" alt=""><figcaption><p>Done</p></figcaption></figure>

<figure><img src="../.gitbook/assets/23.jpg" alt=""><figcaption><p>Confirm in your wallet</p></figcaption></figure>

<figure><img src="../.gitbook/assets/24.jpg" alt=""><figcaption><p>Position withdrawn</p></figcaption></figure>

## Results and notes

* You get LP tokens for the pool, and they earn you a share of that pair's trading fees.
* Removing liquidity only pulls your own share; other people's liquidity stays put.
* Don't send tokens straight to the pool address. To add funds, use **Add liquidity**.
* Deeper pools trade better. A single PancakeSwap trade usually can't exceed 25% of the pool's reserves, so a shallow pool gives you an "insufficient liquidity" error.
* Tokens with a transfer tax, dividend, or callback can only go into V2; they may not work in V3.

## FAQ

### Q: How much should I put in the first time I add liquidity?

**A:** There is no hard rule; it depends on your tokenomics and price plan. As a rule of thumb, keep the pool at 300 USD or 1 BNB or more so trades go smoothly.

### Q: What does the "insufficient liquidity" error mean?

**A:** The pool is too small for the size of the trade. Lower the amount, or add more liquidity to deepen the pool.

### Q: Can I pull other people's liquidity when I remove?

**A:** No. You can only withdraw the LP share you hold; everyone else's portion is untouched.

### Q: Can I just transfer tokens to the pool address?

**A:** No. Direct transfers get picked off by arbitrage bots. The right way is to use **Add liquidity** in PancakeSwap.

### Q: V2 or V3?

**A:** Tokens with a transfer tax, dividend, or other mechanics can only go into V2. V3 is only for standard tokens right now.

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
