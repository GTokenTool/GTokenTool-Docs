---
description: "Create a Cetus liquidity pool on Sui: pick the token pair, initial price, and deposit amount."
---

# Create a Cetus stable pool on Sui

**[Open the tool](https://sui.gtokentool.com/en/LiquidityManagement/createPool)** <!-- tool-cta -->

GTokenTool's create-liquidity tool builds a liquidity pool for your token on Cetus. Connect your wallet and pick the base and quote tokens, enter the initial price and the deposit amount, then sign in your wallet to create the pool with liquidity already in it.

The platform fee is **1 SUI per transaction**. Cetus's own pool creation fee and network gas are extra.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Before you start

1. Install Sui Wallet (now called Slush): [Sui Wallet setup and usage](sui-wallet-setup-and-usage.md).
2. Hold **both tokens** in the wallet (base and quote) plus enough SUI.
3. Check that both token balances are sufficient, or adding liquidity will fail.

## Steps

### 1. Open create liquidity and connect your wallet

Create liquidity: [https://sui.gtokentool.com/en/LiquidityManagement/createPool](https://sui.gtokentool.com/en/LiquidityManagement/createPool)

Check that the network in the top right is **Mainnet**, then click **Connect wallet**. Sui Wallet (Slush) is recommended.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Connect wallet in the top right"><figcaption><p>Main network and Connect in the top right</p></figcaption></figure>

### 2. Choose the base token and quote token

* **Base token**: the token you issued or want to pair (picked from your wallet tokens after connecting).
* **Quote token**: open the quote token dropdown and choose SUI, USDC, or USDT.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-pair.png" alt="Choose the token pair"><figcaption><p>Token pair: base token and quote token</p></figcaption></figure>

### 3. Set the initial price

**Opening price** is how many quote tokens one base token is worth. For example, `0.001` prices 1 base token at 0.001 quote tokens.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-price.png" alt="Set the initial price"><figcaption><p>Opening price: how many quote tokens one base token is worth</p></figcaption></figure>

### 4. Enter the deposit amount

Enter the amount of quote token; the base token amount is calculated from the initial price. You can also use the 20% / 50% / 80% / 100% shortcuts.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-amounts.png" alt="Enter the deposit amount"><figcaption><p>Liquidity amounts: enter the quote token amount, with the 20% / 50% / 80% / 100% shortcuts</p></figcaption></figure>

### 5. Click Create and sign

Check the token pair, initial price, and amounts, plus the **Fee 1 SUI** shown on the page. Then click create and confirm the transaction in your wallet to pay the pool creation fee.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-create.png" alt="Create and fee"><figcaption><p>The Create button with the 1 SUI fee below it</p></figcaption></figure>

## Results and notes

* The pool is live when the page shows a transaction hash and the pool turns up on Suiscan / Cetus.
* The initial price sets the pool's opening price, so check it before submitting; after that, trades in the pool decide the price.
* Both tokens need enough balance; if either falls short, the transaction fails.
* The platform fee is **1 SUI per transaction**. Cetus's own pool creation fee and network gas are extra; the page shows the current amounts.

## FAQ

### Q: Which kind of pool does this create?

**A:** The tool creates a liquidity pool on Cetus; the page shows the current fee and the supported token pairs.

### Q: How do I enter the initial price?

**A:** Enter how many quote tokens one base token is worth. If 1 base token is priced at 0.01 USDT, enter 0.01.

### Q: What if pool creation fails?

**A:** The usual causes are an insufficient balance on one of the tokens, an invalid initial price, or network congestion. Top up, check the fields, and try again.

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
