---
description: Buy a pump.fun token from several imported wallets in one Jito bundle.
---

# Pump buy all

**[Open the tool](https://sol.gtokentool.com/en/pump/pumpBuy)** <!-- tool-cta -->

**Batch buy from imported wallets** lets several wallets buy together through the router in one Jito bundle. The page intro states: up to about **10** wallets on the Pump bonding curve and PumpSwap, and about **15** on Raydium; the service fee is **0.005 SOL per wallet** (0.001 SOL for members) and, along with the Jito tip, is paid by the **first imported wallet**; slippage is fixed at 100%.

## Video tutorial

{% embed url="https://youtu.be/XoTYUGJOiRI" %}

## Before you start

1. A Solana wallet ([Phantom wallet setup guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)) on **Solana Mainnet**.
2. The address of the token you want to buy, and the imported wallets that will buy.
3. Per the page guide, leave each wallet room for: row buy amount × 1.01 plus about 0.007 SOL of gas. The first imported wallet also has to cover the total service fee and the Jito tip.
4. **Fees (as shown on the page)**: the fee shows **0.005 SOL**; bribe tip tiers default **0.0001**, fast **0.0003**, turbo **0.0008** SOL.

## Steps

### 1. Open the batch buy page

Open: [https://sol.gtokentool.com/en/pump/pumpBuy](https://sol.gtokentool.com/en/pump/pumpBuy)

The page title is **Batch buy from imported wallets**. Click **Connect** to connect your wallet.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-01-full.png" alt="Batch buy from imported wallets page, wallet not connected"><figcaption><p>Full page before connecting: token to buy, wallet list, and priority tip</p></figcaption></figure>

### 2. Enter the token to buy

Under **01 Token to buy**, use "Select or enter a token address" to enter or select the token.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-02-token.png" alt="Empty token input"><figcaption><p>Buy Token field with the Select or enter the token address placeholder</p></figcaption></figure>

### 3. (Optional) Buy into a specific address

The placeholder for **Buy the token to a specific address (optional)** explains: the bought TOKEN goes to the address you enter, and if you leave it blank each wallet buys into its own account. The **Current wallet** button works as described on the page.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-03-recv-optional.png" alt="Optional receiving address"><figcaption><p>The optional receiving address field and the Current shortcut</p></figcaption></figure>

### 4. Import wallets and set the buy amounts

Under **02 Wallet list**, click **Import wallet**. Empty state: no wallets imported yet, click **Import wallet** to add. The table shows #, address, SOL balance, buy amount, and actions. The summary shows the address count, SOL balance, and total buy amount.

{% hint style="warning" %}
Private keys are only used locally for signing. Never send a private key to anyone. After importing, click **Refresh wallets** to check balances, then fill in the buy amount on each row.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-04-wallets-empty.png" alt="Empty batch buy wallet list"><figcaption><p>Empty wallet list: no wallets imported yet, with the address count, SOL balance, and total purchase amount at 0</p></figcaption></figure>

### 5. Set the bribe tip and submit

Under **03 Priority tip**, choose default / fast / turbo or a custom tip. Before you connect the button reads **Connect**; once you connect, review the total buy amount, use the page button to submit, and confirm in your wallet. Per the guide, if the bundle does not land, no service fee or tip is charged (this guide does not show a successful transaction hash).

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-05-tip-fee.png" alt="Priority tip and 0.005 SOL fee"><figcaption><p>Pick a bribe tip tier; the fee reads 0.005 SOL</p></figcaption></figure>

## Results and notes

* All buy orders go out as one Jito bundle: all or nothing.
* The first imported wallet covers the service fee × number of wallets, the Jito tip, and any token account rent triggered by buying into a specific address.
* Buy amounts can differ per wallet; a blank row usually blocks submission.
* The page works out whether the token is still on the bonding curve or has moved to PumpSwap; a token that is mid-migration may not be buyable.

## FAQ

### Q: How much SOL does each wallet need?

**A:** The page guide says at least the row amount × 1.01 plus 0.007 SOL for gas. The first imported wallet also pays the service fee and the Jito tip.

### Q: Do all wallets have to buy the same amount?

**A:** No. Every imported address has its own buy amount field.

### Q: How many wallets are supported?

**A:** The intro and guide say 10 on the Pump bonding curve and PumpSwap, and 15 on Raydium. Check the current page text.

### Q: Am I still charged the service fee and tip if the bundle fails?

**A:** Per the page, the service fee and tip travel inside the packed transaction, so nothing is charged if the bundle does not land; only transactions that actually land pay their own network fees.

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
