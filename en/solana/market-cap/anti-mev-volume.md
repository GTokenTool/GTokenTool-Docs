---
description: The anti-MEV volume mode on the Volume page, including token as fee and flash loan.
---

# Anti-MEV volume tutorial

**[Open the tool](https://sol.gtokentool.com/en/market/jupMarket)** <!-- tool-cta -->

Anti-MEV volume is a mode on the **Volume** page, not a separate URL. Choosing the token pair, importing wallets, setting the execution interval, and reading the log work the same way as in [Volume bot tutorial](jup-volume-bot.md). This guide only covers the extra fields this mode adds.

You can start from the Jup entry [https://sol.gtokentool.com/en/market/jupMarket](https://sol.gtokentool.com/en/market/jupMarket) or the [Raydium entry](raydium-volume-bot.md), then select anti-MEV volume in **Mode**.

## Video demo

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Before you start

1. A computer or a phone with a Solana wallet installed ([Phantom wallet installation guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
2. Follow [Volume bot tutorial](jup-volume-bot.md) first to pick the target token, base token, and DEX, and to import wallets.
3. Imported wallets need their own SOL for the platform service fee, network fees, and priority fees; for buys they also need enough of the base token.
4. Fees match the other volume modes: 0.001 SOL platform service fee per wallet transaction, 0.0001 SOL on a membership; network fees, priority fees, venue fees, and slippage are on top.
5. The page must stay open while it runs.

## Steps

### 1. Open volume and set the token, DEX, and wallets

Open [https://sol.gtokentool.com/en/market/jupMarket](https://sol.gtokentool.com/en/market/jupMarket) (default DEX PumpFun AMM), or use the [Raydium entry](raydium-volume-bot.md). Click **Connect** in the top right and confirm the network is **Solana Mainnet**. All screenshots in this guide show the page before a wallet is connected.

Pick the target and base token in **Token pair**, pick the matching pool in **DEX selection**, then click **Import wallet** in **Wallet list**. Screenshots and the full walkthrough for these steps are in the main tutorial.

### 2. Select anti-MEV volume and check the fields

Select anti-MEV volume in **Mode**. The amount options match pump: the default is **Fixed** 0.01 SOL, and you can switch to **All**, **Random**, or **Random %**. Execution interval (seconds) defaults to 0 to 1, slippage (%) to 10, and GAS is set to **Default** with 500000.

The page notes that you can lower GAS when running anti-MEV volume, and raise it to 2 to 3 million if you have already been sandwiched. Adjust it for your own situation rather than keeping the default.

Advanced settings are off by default: multi-threaded, multiple tokens in one run, token as fee, flash loan, rounds. **Token as fee** and **Flash loan** are the two options anti-MEV volume adds over pump. The advanced settings note reads: "All the optional features live here, collapsed by default; leave it alone unless you need it."

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Snipe protection mode with Advanced Settings expanded"><figcaption><p><strong>Snipe protection</strong> is the mode this guide calls anti-MEV volume. <strong>Amount</strong> (03) is <strong>Fixed</strong> 0.01 SOL like Buy, and the expanded <strong>Advanced Settings</strong> (05) holds <strong>Multithreading</strong>, <strong>Multi-token mode</strong>, <strong>Pay the fee with the token</strong>, <strong>Flash Loan</strong> and <strong>Rounds</strong>, all off by default</p></figcaption></figure>

### 3. Click **Start** and keep the page open

In **Run log**, click **Start**, and click **Stop** when you are done. Before a token is selected, **Current price** may show $ NaN. The right side shows "Fee: 0.001 SOL". Keep the page open while it runs. This guide has no screenshots of run results.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Run Log with the pool check result and fee 0.001 SOL"><figcaption><p><strong>Run Log</strong> after <strong>Check Pool</strong>: the check result with <strong>Current Price</strong>, and <strong>Fee: 0.001 SOL</strong> on the right</p></figcaption></figure>

## Results and notes

* Anti-MEV volume is a mode on the same page, not a separate tool, and it has no separate URL.
* Don't set buy slippage too high and don't buy too fast. Even with **Token as fee** or **Flash loan**, the real risk still depends on slippage and the size of each trade.
* Each wallet transaction costs a 0.001 SOL platform service fee, or 0.0001 SOL on a membership; network fees, priority fees, venue fees, and slippage are on top.
* The page must stay open while it runs. Every trade is a real on-chain transaction.
* The current page forms and help text say nothing about Token2022, Ultra, GMGN, RPC, or smart slippage. This guide also drops closing lines from older tutorials such as "mainly for trading PUMP bonding-curve tokens", which the live page does not say.

## FAQ

### Q: What is the difference between anti-MEV volume and volume?

**A:** Volume places orders based on buy chance and sell chance, and uses a buy amount range, a sell amount percentage, and the minimum sell threshold (). Anti-MEV volume has the same amount options as pump, plus **Token as fee** and **Flash loan**. Both modes live on the same **Volume** page.

### Q: Do I have to start from the Jup entry to use anti-MEV volume?

**A:** No. The Raydium entry offers anti-MEV volume as well. The in-page notes once said anti-MEV volume only appeared on the aggregator entry, but both entries show the mode today.

### Q: What does it cost, and what happens if I close the page?

**A:** Each wallet transaction costs a 0.001 SOL platform service fee, or 0.0001 SOL on a membership, plus network fees, priority fees, venue fees, and slippage. When you leave the page the task stops, and no server keeps placing orders.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram group**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to change, suspend or cancel this announcement at any time and for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee regarding any virtual asset, product or promotion on this platform. Virtual asset prices are highly volatile and trading them carries substantial risk. **Invest with caution.**
