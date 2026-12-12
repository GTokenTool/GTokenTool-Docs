---
description: Pick a token pair and DEX on the Volume page, import wallets, and run pump, dump, volume, or anti-MEV volume trades in bulk.
---

# Volume bot tutorial

**[Open the tool](https://sol.gtokentool.com/en/market/jupMarket)** <!-- tool-cta -->

Volume lets you preset and automatically execute trading instructions, placing orders in bulk on the DEX you choose. The anti-MEV volume and multi-threaded dump guides, and the Raydium entry, all open the same **Volume** page; only the default DEX or the mode covered differs.

This guide starts from the **Volume** entry, where the default DEX is PumpFun AMM, and walks through pump as the full example. The anti-MEV volume, dump with multi-threading, and Raydium entry are linked at the end.

## Video demo

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Before you start

1. A computer or a phone with a Solana wallet installed ([Phantom wallet installation guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
2. The target token address. The base token (quote token) defaults to SOL when the page opens.
3. The wallets that will trade. Add them with **Import wallet** in **Wallet list**. Never send your private key to anyone, and never expose it in chats or screenshots.
4. Imported wallets need their own SOL for the platform service fee, network fees, and priority fees; for buys they also need enough of the base token.
5. Fees: 0.001 SOL platform service fee per wallet transaction, 0.0001 SOL on a membership. Every trade still pays the Solana network fee, priority fee, venue fees, and slippage. The connected wallet is only used to check membership and show balances; the actual trades are signed by the imported wallets.
6. The page must stay open while it runs. Once you close the tab, no server keeps placing orders.

## Steps

### 1. Open the Volume page and check the network

Open the Volume page: [https://sol.gtokentool.com/en/market/jupMarket](https://sol.gtokentool.com/en/market/jupMarket)

The left nav says **Volume** and the right panel says "This module · Volume". The page title is **Volume**, and the default DEX is PumpFun AMM. The old address `https://sol.gtokentool.com/en/market/marketManagement` redirects here.

Click **Connect** in the top right to connect a wallet, and confirm the network is **Solana Mainnet**; the language switcher is set to Chinese. All screenshots in this guide show the page before a wallet is connected.

At the top of the page are the **Volume** and **Run history** tabs, plus **Full screen**. Below them are **Data report** (marked "current data refreshes every 40 seconds") and **Check balances**.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Volume page in English with Volume selected in the left nav and pump.fun AMM as the default DEX"><figcaption><p>The page opens in English: <strong>Volume</strong> in the left nav, <strong>Module · Volume Bot</strong> on the right, <strong>Volume Bot</strong> and <strong>Run History</strong> tabs, <strong>Full Screen</strong>, the <strong>Live data report</strong> with <strong>Verify Balance</strong>, and <strong>Solana Mainnet</strong> with <strong>Connect</strong> in the header</p></figcaption></figure>

### 2. Pick the token pair and DEX

In **Token pair** (01), click **Select target token** and enter the target token. **Base token** defaults to SOL (the address in the screenshot reads So11...1112). Click it to open **Select base token**, which lists: SOL / Wrapped SOL, USDC / USD Coin, USDT / USDT, USD1 / USD1, ANTFUN / ANTFUN.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-token-pair.png" alt="Token Pair with an empty target token slot, SOL as the base token, and pump.fun AMM as the DEX"><figcaption><p><strong>Token Pair</strong> (01): click <strong>Select Target Token</strong>, <strong>BASE TOKEN</strong> is SOL with So11...1112, and <strong>DEX SELECTION</strong> defaults to pump.fun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-base-token.png" alt="Select Base Token window listing SOL, USDC, USDT, USD1 and ANTFUN"><figcaption><p><strong>Select Base Token</strong>: SOL / Wrapped SOL, USDC / USD Coin, USDT / USDT, USD1 / USD1, ANTFUN / ANTFUN</p></figcaption></figure>

**DEX selection** defaults to PumpFun AMM on the **Volume** entry. The dropdown holds 11 items, in this order: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe. There is no Letsbonk or LetsBonk in the menu, no option called Raydium Auto, RaydiumV2, or RaydiumV3, and no separate **Pool type** control on the page.

The in-page notes say Raydium Auto picks a pool automatically among AMM v4 / CPMM / CLMM. That is what the notes say; the dropdown has no Raydium Auto item. The FAQ states that when you run several tokens at once, they must all use the same pool type.

Below the token pair is a **Read before use** notice: don't set buy slippage too high and don't buy too fast, or you risk sandwich bot attacks; if the token has several pools, pick the matching DEX. The platform is not responsible for losses caused by settings or by picking the wrong pool. Treat the on-page notices as authoritative.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="DEX selection menu, first part"><figcaption><p><strong>DEX selection</strong>, first part: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, and pump.fun AMM as the selected value</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-b.png" alt="DEX selection menu scrolled to the end"><figcaption><p><strong>DEX selection</strong>, scrolled to the end: pump.fun AMM, BoopFun, Moonit, Meteora, Orca, Believe</p></figcaption></figure>

### 3. Import wallets

In **Wallet list** (06) the buttons are **Import wallet**, **Refresh wallets**, **Delete all**, and **Sell all**, plus **Transfer** and **Collect**. The columns are #, address, SOL balance, actions, buys, and sells. The empty state reads: no wallets imported yet, click **Import wallet** to add one. The bottom shows how many wallets are imported and how many are selected.

**Sell all** sells the target token held in the selected wallets. This guide only describes the button and does not run **Sell all**. Click **Refresh wallets** before each run to see current balances. Do not paste private keys into tutorials or chats.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-wallet-list.png" alt="Wallet List in English, empty state"><figcaption><p><strong>Wallet List</strong> (06): <strong>Import Wallet</strong>, <strong>Refresh wallets</strong>, <strong>Delete all</strong>, <strong>Sell All</strong>, the <strong>SOL</strong> balance box with <strong>Transfer</strong> and <strong>Sweep</strong>, and the empty state "No wallets imported yet. Use Import Wallet to add them."</p></figcaption></figure>

### 4. Read the four modes, then set up pump as the example

**Mode** (02) has four options: pump, dump, volume, and anti-MEV volume. The Raydium entry has the same four.

* **Pump:** the default amount is **Fixed** 0.01 SOL, and you can switch to **All**, **Random**, or **Random %**. Execution interval (seconds) defaults to 0 to 1, slippage (%) to 10, and GAS is set to **Default** with 500000 (not **Fast**). Advanced settings are off by default: multi-threaded, multiple tokens in one run, max buy limit, rounds, buy and sell immediately. There is no **Target price** field.
* **Dump:** the default amount is **Fixed** 1000 (no SOL suffix in the screenshot). Execution interval, slippage, and GAS match pump. Advanced settings are off by default: multi-threaded, multiple tokens in one run, rounds. Full walkthrough: [Multi-threaded rapid dump tutorial](multi-threaded-rapid-dump.md).
* **Volume:** buy chance (%) defaults to 50, sell chance (%) to 50, buy amount (SOL) to 0.01 to 0.02, sell amount (%) to 40 to 60, and the minimum sell threshold () to 1. Execution parameters are the same as above. Advanced settings are off by default: multi-threaded, multiple tokens in one run, rounds.
* **Anti-MEV volume:** the amount options match pump, and the default is **Fixed** 0.01 SOL. Advanced settings are off by default: multi-threaded, multiple tokens in one run, token as fee, flash loan, rounds. Details: [Anti-MEV volume tutorial](anti-mev-volume.md).

The advanced settings note reads: "All the optional features live here, collapsed by default; leave it alone unless you need it."

This guide uses pump: confirm the mode is **Pump**, check the amount, execution interval, slippage, and GAS, then turn on advanced settings if you need them.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-buy.png" alt="Buy mode amount and execution settings"><figcaption><p><strong>Buy</strong> is the mode this guide calls pump: <strong>Mode</strong> (02) shows <strong>Buy / Sell / Wash Trading / Snipe protection</strong>, <strong>Amount</strong> (03) is <strong>Fixed</strong> 0.01 SOL, and <strong>Execution</strong> (04) shows interval 0 to 1 second, slippage 10 and <strong>GAS Default</strong> 500000</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-sell.png" alt="Sell mode amount and execution settings"><figcaption><p><strong>Sell</strong> is the mode this guide calls dump: <strong>Amount</strong> (03) is <strong>Fixed</strong> 1000 with no SOL suffix, and <strong>Execution</strong> (04) is interval 0 to 1 second, slippage 10, <strong>GAS Default</strong> 500000</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-wash.png" alt="Wash Trading mode parameters"><figcaption><p><strong>Wash Trading</strong> is the mode this guide calls volume: <strong>BUY PROBABILITY (%)</strong> 50, <strong>SELL PROBABILITY (%)</strong> 50, <strong>BUY AMOUNT (SOL)</strong> 0.01 to 0.02, <strong>SELL AMOUNT PERCENTAGE (%)</strong> 40 to 60, <strong>MINIMUM SELL THRESHOLD</strong> 1</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Snipe protection mode with Advanced Settings expanded"><figcaption><p><strong>Snipe protection</strong> is the mode this guide calls anti-MEV volume: <strong>Amount</strong> (03) is <strong>Fixed</strong> 0.01 SOL like Buy, and <strong>Advanced Settings</strong> (05) adds <strong>Pay the fee with the token</strong> and <strong>Flash Loan</strong>, all off by default</p></figcaption></figure>

### 5. Click **Start** and watch the run log

In **Run log** (07) the buttons are **Start** and **Stop**. Before a token is selected, **Current price** may show $ NaN. **Clear log** and **Check liquidity pool** are also available (this guide only names them; it does not click **Check liquidity pool**). The right side shows "Fee: 0.001 SOL".

After you click **Start**, keep the page open, and click **Stop** when you are done. Results appear in the log. This guide has no screenshots of run results.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Run Log with Start, Stop, Clear Log and Check Pool"><figcaption><p><strong>Run Log</strong> (07): <strong>Current Price</strong>, <strong>Start</strong>, <strong>Stop</strong>, <strong>Clear Log</strong> and <strong>Check Pool</strong>, with the pool check result and <strong>Fee: 0.001 SOL</strong> on the right</p></figcaption></figure>

## Results and notes

* The **Volume** entry, the Raydium entry, and the anti-MEV volume and dump guides all use the same **Volume** page.
* Each wallet transaction costs a 0.001 SOL platform service fee, or 0.0001 SOL on a membership; network fees, priority fees, venue fees, and slippage are on top.
* Don't set buy slippage too high and don't buy too fast, or you risk sandwich bot attacks. If the token has several pools, pick the matching DEX.
* The page must stay open while it runs. Once you close the tab, no server keeps placing orders.
* Every trade is a real on-chain transaction sent from your imported wallets, and leaves a public record.
* The current page forms and help text say nothing about Token2022, Ultra, GMGN, RPC, or smart slippage, so this guide no longer repeats those claims from older tutorials.

## FAQ

### Q: Do I have to connect a wallet, or can I just import private keys?

**A:** The connected wallet checks membership and shows balances; the actual trades are signed by the imported wallets. Imported wallets still need their own SOL for network and priority fees, and the base token for buys. Never send your private key to anyone.

### Q: Roughly what does one run cost?

**A:** Volume charges a 0.001 SOL platform service fee per wallet transaction, or 0.0001 SOL on a membership, plus network fees, priority fees, venue fees, and slippage. Go by the "Fee: 0.001 SOL" on the page and the "Cost and submission" notes inside it.

### Q: Why is there no Raydium Auto in the dropdown?

**A:** The in-page notes say Raydium Auto picks a pool among AMM v4 / CPMM / CLMM, but **DEX selection** has no Raydium Auto item. Pick by the menu labels instead, for example Raydium AMM, Raydium CPMM, or Raydium CLMM.

### Q: What happens if I refresh or close the page?

**A:** The loop runs inside the page, so leaving it stops the run. Parameters and run history can stay in local storage, but once the tab is closed no server keeps placing orders. Keep the tab open for the whole task.

### Q: Do these trades go on-chain publicly?

**A:** Yes. Every trade is a real on-chain swap that pays real fees and leaves a public record.

### Q: How do I use anti-MEV volume, dump, Bonk, and the Raydium entry?

**A:** They all live on the same **Volume** page. See [Anti-MEV volume tutorial](anti-mev-volume.md), [Multi-threaded rapid dump tutorial](multi-threaded-rapid-dump.md), and [Raydium volume bot tutorial](raydium-volume-bot.md). Bonk is one option inside **DEX selection**; there is no separate Bonk page.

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
