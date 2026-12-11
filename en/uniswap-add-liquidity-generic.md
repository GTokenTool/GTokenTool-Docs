---
description: Add liquidity to a token pair on Uniswap V2
---

# How to add liquidity on Uniswap

Uniswap is the most used decentralized exchange on Ethereum. This guide follows the standard Uniswap V2 flow: pair your token with ETH (or another token) and add liquidity.

## Before you start

1. An EVM wallet (MetaMask, for example) and the two assets you want to add.
2. Enough ETH in the wallet to pay gas.
3. The token contract address, so you don't pick a fake token that uses the same name.
4. The Uniswap V2 liquidity page.

## Steps

### 1. Open the Uniswap create-liquidity page and connect your wallet

[Open the Uniswap add-liquidity page](https://app.uniswap.org/positions/create/v2)

Once it loads, click connect in the top right.

<figure><img src=".gitbook/assets/en-misc-uniswap-connect-modal.png" alt=""><figcaption><p>Open the Create Pool page and click Connect</p></figcaption></figure>

<figure><img src=".gitbook/assets/en-misc-uniswap-wallet-list.png" alt=""><figcaption><p>Pick your wallet from the connect window</p></figcaption></figure>

### 2. Choose V2

V2 is the older Uniswap version, with a simpler screen and a simpler flow, which makes it a good starting point for a first pool.

### 3. Enter the pair

Select or paste the contract addresses of the two tokens to build the pair you want to provide liquidity for.

### 4. Enter the amounts

Enter the amounts of both tokens as the page prompts; the system works out the other side from the pool's current ratio.

### 5. Review and create

Click **Review**, check everything, click **Create**, then confirm the transaction in your wallet.

<figure><img src=".gitbook/assets/en-misc-uniswap-amounts.png" alt=""><figcaption><p>Enter the ETH amount; the USDT side fills in from the pool ratio</p></figcaption></figure>

<figure><img src=".gitbook/assets/image (401).png" alt="" width="360"><figcaption><p>Confirm in your wallet</p></figcaption></figure>

## Results and notes

* Once it succeeds you get LP tokens and earn a share of that pair's trading fees.
* The first time you add liquidity for a token you usually need to approve it (Approve), then confirm the deposit.
* When you redeem you get both tokens back at the current ratio, so the amounts can differ from what you deposited. That's impermanent loss.
* Every step costs gas. Check the amounts and contract addresses in your wallet before you submit.

## FAQ

### Q: What happens to my assets after I add liquidity?

**A:** You get LP tokens and earn a share of the pair's trading fees (usually 0.3%). The income accrues into the pool and is withdrawn along with your position.

### Q: Why is the add-liquidity button greyed out?

**A:** Possible reasons:

* The wallet isn't connected (MetaMask, for example).
* Not enough token balance.
* The token hasn't been approved for the contract to use.
* The amount entered is 0 or invalid.

### Q: Why do I get back less than I deposited?

**A:** Impermanent loss or price movement. If one token rises sharply in price, you redeem more of the weaker token and less of the one that rose.

### Q: Can I exit at any time after adding liquidity?

**A:** Yes, but you pay gas. On exit you redeem both tokens at the current ratio (which can include accrued fee income).

### Q: Why does one token in the pair show "-"?

**A:** It may be a new token or one with little liquidity. Be careful here; this kind of pool can carry very high risk.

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
