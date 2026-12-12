---
description: The dump mode on the Volume page, and multi-threading in advanced settings.
---

# Multi-threaded rapid dump tutorial

**[Open the tool](https://sol.gtokentool.com/en/market/jupMarket)** <!-- tool-cta -->

Dump is a mode on the **Volume** page, and multi-threading is an option inside that mode's **Advanced settings**. They are not separate tools. For picking the token pair, importing wallets, and reading the log, see [Volume bot tutorial](jup-volume-bot.md). You can also start from the [Raydium entry](raydium-volume-bot.md) and then select dump.

## Before you start

1. A computer or a phone with a Solana wallet installed ([Phantom wallet installation guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
2. Follow the main tutorial first to pick the target token, base token, and DEX, and to import wallets. Dump is a sell operation, so the wallets need enough of the target token plus the SOL to pay fees.
3. Fees match the other volume modes: 0.001 SOL platform service fee per wallet transaction, 0.0001 SOL on a membership; network fees, priority fees, venue fees, and slippage are on top.
4. The page must stay open while it runs.
5. **Sell all** in **Wallet list** is a different button, for selling the target token held in the selected wallets. This guide covers the **Dump** mode and does not run **Sell all**.

## Steps

### 1. Open volume and set the token and wallets

Open [https://sol.gtokentool.com/en/market/jupMarket](https://sol.gtokentool.com/en/market/jupMarket), or use the [Raydium entry](https://sol.gtokentool.com/en/market/jupMarket?dex=0). Click **Connect** in the top right and confirm the network is **Solana Mainnet**. All screenshots in this guide show the page before a wallet is connected.

Pick the target and base token in **Token pair**, pick the matching pool in **DEX selection**, then click **Import wallet** in **Wallet list**. For the full walkthrough, see [Volume bot tutorial](jup-volume-bot.md).

### 2. Select dump and set the amount

Select dump in **Mode**. The default amount is **Fixed** 1000, with no SOL suffix in the screenshot; you can switch to **All**, **Random**, or **Random %**. Enter the amount you actually want to sell, and don't treat 1000 as a default that suits every token.

There is no **Target price** field here, and no RaydiumV2, RaydiumV3, or separate **Pool type** control.

Execution interval (seconds) defaults to 0 to 1, slippage (%) to 10, and GAS is set to **Default** with 500000. Advanced settings are off by default: multi-threaded, multiple tokens in one run, rounds. The advanced settings note reads: "All the optional features live here, collapsed by default; leave it alone unless you need it."

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-dump.png" alt="Sell mode with a fixed amount of 1000"><figcaption><p>Select <strong>Sell</strong>, the mode this guide calls dump. The default amount is <strong>Fixed</strong> 1000 with no SOL suffix, execution interval 0 to 1 second, slippage 10, <strong>GAS Default</strong> 500000</p></figcaption></figure>

### 3. Turn on multi-threading to send several trades at once

With **Multi-threaded** on, advanced settings shows "1 enabled". A **Multi-threaded (parallel transactions)** field appears with a default of 4, plus **Task interval (seconds)** with a default of 3 to 4. The in-page notes state that with multi-threading on, several workers each grab wallets at random and run on their own random interval.

If you don't need several trades at once, leave multi-threading off.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-multithread.png" alt="Advanced Settings with Multithreading on, 4 parallel transactions and task interval 3 to 4 seconds"><figcaption><p>With <strong>Multithreading</strong> on, the panel reads "1 options on": <strong>MULTITHREADING (MULTIPLE TRANSACTIONS AT THE SAME TIME)</strong> 4 and <strong>TASK EXECUTION INTERVAL (SECONDS)</strong> 3 to 4</p></figcaption></figure>

### 4. Click **Start** and keep the page open

In **Run log**, click **Start**, and click **Stop** when you are done. Before a token is selected, **Current price** may show $ NaN. The right side shows "Fee: 0.001 SOL". Keep the page open while it runs. This guide has no screenshots of run results.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Run Log with Start, Stop, Clear Log and Check Pool"><figcaption><p>Click <strong>Start</strong>. The <strong>Run Log</strong> shows <strong>Current Price</strong> and <strong>Fee: 0.001 SOL</strong>, with <strong>Stop</strong>, <strong>Clear Log</strong> and <strong>Check Pool</strong> next to it</p></figcaption></figure>

## Results and notes

* Dump and multi-threading both live on the same **Volume** page; neither is a separate tool.
* Dump mode today has no **Target price** field, and no RaydiumV2, RaydiumV3, or separate **Pool type** control.
* Each wallet transaction costs a 0.001 SOL platform service fee, or 0.0001 SOL on a membership; network fees, priority fees, venue fees, and slippage are on top.
* The page must stay open while it runs. Once you close the tab, no server keeps placing orders.
* Every trade is a real on-chain transaction. Check the sell amount, slippage, and wallet balances before you start.

## FAQ

### Q: What unit is the default dump amount of 1000 in?

**A:** The live default is **Fixed** 1000, and the input has no SOL suffix in the screenshot. Enter the amount you actually want to sell, and don't treat 1000 as a default that suits every token. You can also switch to **All**, **Random**, or **Random %**.

### Q: What is the default for multi-threading?

**A:** With **Multi-threaded** on, **Multi-threaded (parallel transactions)** defaults to 4 and **Task interval (seconds)** to 3 to 4. If you don't need several trades at once, leave it off.

### Q: Is **Sell all** the same thing as dump?

**A:** No. **Sell all** is a button in **Wallet list** that sells the target token held in the selected wallets. Dump is a mode under **Mode**: you set an amount and an interval, and turn on multi-threading if you need it.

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
