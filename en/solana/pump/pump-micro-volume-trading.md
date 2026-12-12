---
description: Keep placing small buy orders on a pump.fun token from imported wallets, with your own amount range, order, and interval.
---

# Pump micro volume trading

**[Open the tool](https://sol.gtokentool.com/en/pump/pumpMicroTrade)** <!-- tool-cta -->

**Micro volume trading** keeps placing small buy orders on the selected token with imported wallets. You set the per-order amount range, the interval, the wallet order, and whether to cap the number of rounds. Whether the trades appear on the Pump home page depends on the platform's rules; the tool cannot guarantee exposure. Keep the page open while it runs.

## Video tutorial

{% embed url="https://youtu.be/0AH0olcxezI" %}

## Before you start

1. A Solana wallet ([Phantom wallet setup guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)) on **Solana Mainnet**.
2. A token address that still trades on the exchange you pick (the page defaults to **Pump**; the dropdown also lists Raydium, PumpSwap, BonkFun, and more).
3. Imported wallets for the run, each funded with its own buy amount and network fees, plus the per-order service fee.
4. **Fees (as shown on the page)**: **0.001 SOL per order**, taken together with that buy and paid by the wallet that executes it.

## Steps

### 1. Open the micro volume trading page

Open: [https://sol.gtokentool.com/en/pump/pumpMicroTrade](https://sol.gtokentool.com/en/pump/pumpMicroTrade)

The page title is **Micro volume trading**. Click **Connect** to connect your wallet.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-01-full.png" alt="Micro volume trading page, wallet not connected"><figcaption><p>Full page before connecting: trading token, wallet list, transaction settings, and an empty execution log</p></figcaption></figure>

### 2. Choose the token and the exchange

Under **01 Token**, enter the token at "Select or enter a token address" and confirm the exchange (**Pump** in the screenshot). The dropdown covers Raydium, Pump, PumpSwap, BonkFun, BoopFun, Moonit, Meteora, Orca, and more. If the token has left the bonding curve, the page may not continue until you switch to the exchange it actually trades on.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-02-token.png" alt="Empty token input and exchange"><figcaption><p>Enter the trading token and confirm the DEX selection (Pump in the example)</p></figcaption></figure>

### 3. Import the trading wallets

Under **02 Wallet list**, click **Import wallet**. Empty state: no wallets imported yet, click **Import wallet** to add. The table shows #, address, SOL balance, trade count, and actions. The summary shows the address count, SOL balance, and GTOKENTOOL balance.

{% hint style="warning" %}
Do not paste private keys into a chat. Once imported, you can refresh to check balances; a wallet holding less than the per-order amount plus reserved fees may be skipped.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-03-wallets-empty.png" alt="Empty micro volume trading wallet list"><figcaption><p>Import the wallets used for the run; the list is empty until you do</p></figcaption></figure>

### 4. Set the trading parameters

Under **03 Trading settings** (leave the task stopped while you configure it):

* **Buy amount per order**: a range works (the default example is about 0.01 to 0.02); set both ends the same for a fixed amount. **Random** can be switched on or off.
* **Interval (seconds)**
* **Wallet order**: **Sequential** or **Random**
* **Priority gas**: **Default** or **Fast**, and so on
* **Rounds**: leave it off to keep running until you stop manually; turn it on to stop automatically after a set number of rounds

Before you connect the button reads **Connect**; once you connect and select wallets, use the page button to start. The fee shows as **0.001 SOL per order**. Stop the run before changing parameters, then start again.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-04-settings.png" alt="Trading settings and fee"><figcaption><p>Transaction settings: single transaction amount, interval between rounds, wallet execution order, network fee, and rounds; the fee reads 0.001 SOL per trade</p></figcaption></figure>

### 5. Watch the execution log

The **Execution log** reads 0 until the run starts. Empty state: every execution shows up here with its wallet, time, and transaction hash. This guide only shows the empty log and does not capture real hashes.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-05-log-empty.png" alt="Empty execution log"><figcaption><p>The execution log is empty before you start; runs show up with the wallet, the time, and the hash</p></figcaption></figure>

## Results and notes

* Every order is a real on-chain fill; closing or refreshing the page breaks the loop.
* The page notes that orders from about 0.01 SOL up are more likely to be shown on the Pump home page, and even then it is not guaranteed.
* A failed order usually only affects that order, and the loop continues after the interval; wallets short on balance may be skipped.
* You fund these wallets yourself, and on-chain analysis can still group them together.

## FAQ

### Q: Does micro volume trading guarantee a spot on the Pump home page?

**A:** No. Pump controls the home page ranking. Repeated small buys only add public trading activity; they are not a guaranteed result.

### Q: What does one order actually cost?

**A:** 0.001 SOL in service fee per order plus network and priority fees; the SOL spent on the buy becomes tokens in that wallet, so the real cost is the fees and slippage.

### Q: What happens when a wallet is short on balance?

**A:** The page guide says the wallet is skipped when its balance is below the per-order amount plus reserved fees, and the run moves on to the next wallet without breaking the round.

### Q: Are private keys uploaded?

**A:** Per the page, imported wallets are decoded and signed locally in the browser, and only signed transactions go on-chain. Back up your keys yourself and never send them to anyone.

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
