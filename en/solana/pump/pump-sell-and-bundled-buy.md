---
description: Sell from one wallet and buy from several others in the same Jito bundle.
---

# Pump sell and bundled buy

**Sell and rebuy** sells a token from one wallet and buys it through several other wallets in the same Jito bundle, so the sell and the buys land in the same block. Each buying wallet uses its own funds and amount. The page shows a fee of **0.005 SOL**; the form's fee note says the service fee is **0.005 SOL** for each selected buying wallet (0.001 SOL for members) and is paid in one go by the **selling wallet**, and the bribe tip is charged once per round, also paid by the selling wallet. The empty form has no DEX dropdown.

## Before you start

1. A computer or phone with a Solana wallet installed ([Phantom wallet setup guide](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. The token contract address, one selling wallet holding that token, and one or more buying wallets with SOL.
3. Enough in the selling wallet for the total service fee, this round's bribe tip, and network fees.
4. **Fees**: the footer reads "Fee 0.005 SOL". The form states: the service fee is charged per selected buying wallet at 0.005 SOL each (0.001 SOL for members) and paid in one go by the selling wallet; the bribe tip is charged once per round by the selling wallet, no matter how many buying wallets are selected; network fees are charged per transaction. The guide adds: service fee 0.005 SOL × number of buying addresses (VIP 0.001), paid once by the selling wallet. Bribe tip tiers **0.0001 / 0.0003 / 0.0008** SOL.

## Steps

### 1. Open the sell and rebuy page

Open: [https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy)

The page title is **Sell and rebuy**. While disconnected the main action is **Connect**. The empty form has no DEX selector.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KQQZRWeUWTVAEiPiqi10/pump-sellbuy-01-full.png" alt="Sell and rebuy page, wallet not connected"><figcaption><p>Full page before connecting: token address, selling wallet, buying wallets, and priority tip; the main action is Connect</p></figcaption></figure>

### 2. Enter the token address

Under **01 Token address**, fill it in at "Select or enter a token address".

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SJGMG3AHJVlJa5PQI5ey/pump-sellbuy-02-token.png" alt="Empty token address input"><figcaption><p>Enter the address of the token you want to sell and rebuy</p></figcaption></figure>

### 3. Optional: buy into a specific address

If you need it, open or fill in **Buy the token to a specific address (optional)**. Leave it empty and the buys follow the page defaults into each buying wallet.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/mzGYbIeOUukin014wlXk/pump-sellbuy-03-recv.png" alt="Optional receiving address"><figcaption><p>The optional "Buy the token to a specific address" field</p></figcaption></figure>

### 4. Configure the selling wallet

Under **Selling wallet settings**, enter the selling wallet's **Private key** and the **Sell amount / TOKEN** (MAX works). The address and balance stay empty until you fill them in.

{% hint style="warning" %}
Only enter private keys on the official page. The selling wallet also pays this round's service fee and bribe tip, so keep enough SOL in it.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/aruElbJKthW7q9DsqqQe/pump-sellbuy-04-sell-wallet-empty.png" alt="Empty selling wallet form"><figcaption><p>Selling wallet private key and sell amount; the balance stays empty until you fill them in</p></figcaption></figure>

### 5. Import the buying wallets

Under **02 Buying wallet settings**, click **Import wallet**. **Refresh wallets**, **Delete all**, **Transfer**, and **Collect** are also available. Empty state: no wallets imported yet, click **Import wallet** to add. The table has columns for the checkbox, address, SOL balance, and buy amount.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/xrJTcqPam4YaE6p0RnfR/pump-sellbuy-05-buy-wallets-empty.png" alt="Empty buying wallet list"><figcaption><p>With an empty buying wallet list, click Import wallet to add and fill in buy amounts</p></figcaption></figure>

### 6. Check the fees and the priority tip

The form's fee note (verbatim):

* Service fee: charged per selected buying wallet at 0.005 SOL each (0.001 SOL for members), paid in one go by the selling wallet.
* Bribe tip: charged once per round by the selling wallet, regardless of how many buying wallets are selected.
* Network fee: charged per transaction, by whichever wallet sends it.

Under **03 Priority tip**, pick a tier or a custom value. While disconnected the main action is **Connect**; the fee at the bottom is **0.005 SOL**.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/tBU9A72QOpY4xXF6J7W3/pump-sellbuy-06-tip-fee.png" alt="Fee notes and priority tip"><figcaption><p>Check the service fee and bribe tip notes and pick a priority tip; the button reads Connect until you connect, and the fee is 0.005 SOL</p></figcaption></figure>

## Results and notes

* The sell and the buys are submitted in the same Jito bundle, so the whole bundle succeeds or fails together.
* The service fee is charged per **selected buying wallet** and paid by the selling wallet, so keep enough SOL in it.
* The empty form has no DEX dropdown.
* This guide shows no signed or submitted results.

## FAQ

### Q: What is the service fee based on, and who pays it?

**A:** 0.005 SOL per selected buying wallet (0.001 for members), paid in one go by the selling wallet; the bribe tip is charged once per round, also by the selling wallet. The guide says "0.005 SOL × number of buying addresses (VIP 0.001), paid once by the selling wallet".

### Q: Is there a DEX dropdown on the empty form?

**A:** No.

### Q: Is Buy the token to a specific address required?

**A:** No, it is marked optional.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool may change, update, or withdraw this notice at any time at its sole discretion and for any reason, without prior notice.
>
> The information above is for reference only. GTokenTool does not recommend or guarantee any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries substantial risk. **Invest with caution.**
