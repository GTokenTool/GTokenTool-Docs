---
description: Sell pump.fun positions from many wallets in the same block.
---

# Pump sell all

**[Open the tool](https://sol.gtokentool.com/en/pump/pumpSell)** <!-- tool-cta -->

**Batch sell from multiple wallets** puts the sells from up to about 34 addresses into one bundle so the exits land in the same block. The page shows a service fee of **0.005 SOL** per wallet (0.001 SOL for members). The form's fee note and the page intro/guide do not fully agree on who pays the Jito bribe tip, so go by what the page shows before you submit (see Steps and FAQ below).

## Video tutorial

{% embed url="https://youtu.be/-DFzeK39Wek" %}

## Before you start

1. A computer or phone with a Solana wallet installed ([Phantom wallet setup guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
2. The contract address of the token you want to sell, and the wallets holding it.
3. Every selling wallet needs to keep a little SOL for network fees; the page says the service fee is taken once from the first wallet.
4. **Fees (as shown on the page)**: service fee **0.005 SOL** per wallet (0.001 SOL for members); bribe tip tiers default **0.0001**, fast **0.0003**, turbo **0.0008** SOL, or a custom value. The guide puts the cap at **34** addresses per run.

## Steps

### 1. Open the batch sell page

Open: [https://sol.gtokentool.com/en/pump/pumpSell](https://sol.gtokentool.com/en/pump/pumpSell)

The page title is **Batch sell from multiple wallets**. Click **Connect** and confirm **Solana Mainnet**. There is no DEX or pool type dropdown on this page; the PUMP / SEL labels in the top bar are static.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-01-full.png" alt="Batch sell from multiple wallets page, wallet not connected"><figcaption><p>Full page before connecting: token address, wallet list, and priority tip</p></figcaption></figure>

### 2. Enter the token address

Under **01 Token address**, enter the token you want to sell, following the "Select or enter a token address" placeholder.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-02-token-empty.png" alt="Empty token address input"><figcaption><p>Sell Token field with the Select or enter the token address placeholder</p></figcaption></figure>

### 3. Import the selling wallets

Under **02 Wallet list**, click **Import wallet**. **Refresh wallets**, **Delete all**, **Transfer**, and **Collect** are also available. Empty state: no wallets imported yet, click **Import wallet** to add. The table shows #, address, SOL balance, and actions.

{% hint style="warning" %}
Only enter keys through the import flow on the official page; never send a private key to anyone or paste it into a chat. After importing, click **Refresh wallets** to check balances before you continue.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-03-wallets-empty.png" alt="Empty wallet list"><figcaption><p>Empty wallet list; refresh wallets, delete all, transfer, and sweep are available</p></figcaption></figure>

### 4. Check the fees and set the bribe tip

The fee note in the wallet list says:

* Service fee: 0.005 SOL per wallet (0.001 SOL for members), charged once in total from the **first wallet**.
* Bribe tip: charged once per submission, regardless of wallet count; the note says it also comes from the **first wallet**.
* Network fee: charged per transaction, by whichever wallet sends it.

Under **03 Priority tip**, choose **Default 0.0001** / **Fast 0.0003** / **Turbo 0.0008**, or enter a custom tip. Before you connect, the bottom button reads **Connect**; once you connect and select wallets, use the page button to sell and confirm in your wallet (this guide does not include a screenshot of a successful result).

The page intro and the guide's "who pays" line also say the first address pays the service fee and the **last address pays the Jito tip**, which does not match the form's note that the bribe tip also comes from the first wallet. Read both notes, and go with the wording on the page when you submit.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-04-tip-fees.png" alt="Fee notes and priority tip"><figcaption><p>Check the service fee, bribe tip, and network fee notes, then pick a priority tip tier</p></figcaption></figure>

## Results and notes

* Bundled selling aims to give many sell orders the same pre-sell price; these are still real on-chain transactions, so start small.
* Keep enough SOL in the first wallet for the service fee (and for the bribe tip if it is charged there, per the form note).
* Every wallet still needs its own SOL for network fees.
* There is no DEX dropdown on this page; if the token has already left the pump.fun bonding curve, check first whether the tool still applies.

## FAQ

### Q: Why bundle the sells instead of selling one by one?

**A:** On a bonding curve every sell pushes the price down, so selling in sequence keeps getting worse. Bundled selling aims to get the sell orders executed together.

### Q: Who pays the service fee and the tip?

**A:** The form's fee box says both the service fee and the bribe tip come from the first wallet, while the network fee is paid by the wallet that sends each transaction. The page intro and the guide separately say the last address pays the Jito tip. When the two disagree, go by what the page shows before you submit, and keep enough SOL in all wallets involved.

### Q: How many addresses are supported?

**A:** The page guide says up to 34 in one bundled run.

### Q: Does every wallet need SOL?

**A:** Yes. Each address pays its own network fee from its own balance, even when the first address covers the service fee.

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
