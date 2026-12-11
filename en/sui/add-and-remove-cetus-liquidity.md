---
description: "Add and remove liquidity on Cetus for Sui tokens: grow or shrink a position in an existing pool."
---

# Add and remove Cetus liquidity on Sui

This guide shows how to add liquidity to an existing Cetus pool or take it out. Before you start, make sure the wallet is connected to the right network and holds enough SUI for gas.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Before you start

1. Install Sui Wallet (now called Slush) and back it up: [Sui Wallet setup and usage](sui-wallet-setup-and-usage.md).
2. Switch the wallet to Mainnet and hold enough SUI to pay gas.
3. Have the tokens you want to add, or hold an existing position in the pool.

## Steps

### 1. Find the pool

Open [https://app.cetus.zone/pools](https://app.cetus.zone/pools):

{% embed url="https://app.cetus.zone/pools" %}

Enter the token address and click **All pools**:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption><p>Type the token name in Search by tokens</p></figcaption></figure>

The pool shows up in the results; click it to open the pool detail page:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption><p>The pools list filtered to that token</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-liquidity.png" alt=""><figcaption><p>Open the pool and stay on Provide Liquidity</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (468).png" alt=""><figcaption></figcaption></figure>

### 2. Add liquidity

The default slippage is usually fine. Enter how much liquidity to add, click add liquidity, and confirm the transaction in the wallet popup.

<figure><img src="../.gitbook/assets/en-sui3-cetus-add-amounts.png" alt=""><figcaption><p>Enter how much to deposit, then click Add Liquidity</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (470).png" alt=""><figcaption></figcaption></figure>

### 3. Remove liquidity

The default slippage is usually fine. You can remove a specific amount (how many tokens you want back) or remove by percentage.

Once you have made your selection, click the button below and confirm the transaction in your wallet.

<figure><img src="../.gitbook/assets/image (471).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (472).png" alt=""><figcaption></figcaption></figure>

## Results and notes

* Once you confirm in the wallet, the add or remove goes on-chain right away; the change shows on the Cetus pool page.
* Check that the wallet network matches the pool network and that the balance covers gas.
* This flow runs on Cetus's own platform, so slippage, fee tiers, and rules follow what Cetus shows on the page.
* Before removing liquidity, confirm the amount or percentage. On-chain transactions cannot be undone.

## FAQ

### Q: What if adding liquidity fails?

**A:** The usual causes are an insufficient balance, a network mismatch, or slippage set too low. Top up, switch networks, or raise the slippage a little, then try again.

### Q: Can I remove only part of the liquidity?

**A:** Yes. You can remove a specific amount or a percentage.

### Q: Why did I receive a different amount of tokens than expected?

**A:** The pool price and slippage affect the result; the final on-chain transaction is what counts.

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
