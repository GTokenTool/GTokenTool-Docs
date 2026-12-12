---
description: The Raydium entry opens the same volume tool, with Raydium AMM as the default DEX.
---

# Raydium volume bot tutorial

**[Open the tool](https://sol.gtokentool.com/en/market/jupMarket?dex=0)** <!-- tool-cta -->

The Raydium entry opens the same volume tool. Only the left nav says Raydium, the right panel says "This module · Raydium zone", and the default DEX is Raydium AMM. The page title is still **Volume**, and the four modes, wallet list, and run log are identical to the Jup entry. For the full token pair, mode, and fee details, see [Volume bot tutorial](jup-volume-bot.md).



## Video demo

{% embed url="https://youtu.be/y7C-xqEpGKQ" %}

## Before you start

1. A computer or a phone with a Solana wallet installed ([Phantom wallet installation guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
2. The target token address, and the wallets that will trade.
3. Imported wallets need their own SOL for the platform service fee, network fees, and priority fees; for buys they also need enough of the base token.
4. Fees are the same as the Jup entry: 0.001 SOL platform service fee per wallet transaction, 0.0001 SOL on a membership; network fees, priority fees, venue fees, and slippage are on top.
5. The page must stay open while it runs.

## Steps

### 1. Open volume from the Raydium entry

Open the Raydium entry: [https://sol.gtokentool.com/en/market/jupMarket?dex=0](https://sol.gtokentool.com/en/market/jupMarket?dex=0)

Check that the left nav says Raydium, the right panel says "This module · Raydium zone", and **DEX selection** defaults to Raydium AMM. Click **Connect** in the top right and confirm the network is **Solana Mainnet**; the language switcher is set to Chinese. All screenshots in this guide show the page before a wallet is connected.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-enter.png" alt="Raydium entry in English, with Raydium in the left nav and Raydium AMM as the default DEX"><figcaption><p>The Raydium entry in English: <strong>Raydium</strong> in the left nav, <strong>Module · Raydium Zone</strong> on the right, and <strong>DEX SELECTION</strong> set to Raydium AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-token-pair.png" alt="Token Pair on the Raydium entry, with Raydium AMM as the default DEX"><figcaption><p>The same <strong>Token Pair</strong> as the Jup entry, only with <strong>Raydium AMM</strong> as the default DEX and the same "Keep slippage low and buy slowly" notice</p></figcaption></figure>

There is no RaydiumV2, RaydiumV3, or separate **Pool type** control on the page. To switch pools within the Raydium family, pick Raydium AMM, Raydium CPMM, or Raydium CLMM in **DEX selection**. For the full list of 11 items, and the case where "Raydium Auto" in the in-page notes does not match the dropdown, see [Volume bot tutorial](jup-volume-bot.md).

### 2. Pick the token pair, import wallets, and set the mode

Same as the main tutorial: pick the target and base token in **Token pair**, click **Import wallet** in **Wallet list**, then choose pump, dump, volume, or anti-MEV volume. The **Read before use** notice applies here too: don't set slippage too high and don't buy too fast; if the token has several pools, pick the matching DEX.

### 3. Click **Start** and keep the page open

The buttons under **Run log** are **Start**, **Stop**, **Clear log**, and **Check liquidity pool**; the right side shows "Fee: 0.001 SOL". After you click **Start**, keep the page open, and click **Stop** when you are done. This guide has no screenshots of run results, and does not click **Check liquidity pool** or **Sell all**.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Run Log on the Raydium entry"><figcaption><p>The <strong>Run Log</strong> on the Raydium entry matches the Jup entry: <strong>Start</strong>, <strong>Stop</strong>, <strong>Clear Log</strong> and <strong>Check Pool</strong>, with <strong>Fee: 0.001 SOL</strong></p></figcaption></figure>

## Results and notes

* This is the Raydium entry to the same volume tool, not a separate product. The default DEX is Raydium AMM, not PumpFun AMM.
* The page has no RaydiumV2, RaydiumV3, or separate **Pool type** control.
* Each wallet transaction costs a 0.001 SOL platform service fee, or 0.0001 SOL on a membership; network fees, priority fees, venue fees, and slippage are on top.
* The page must stay open while it runs. Every trade is a real on-chain transaction.

## FAQ

### Q: Where does the old marketManagement address point now?

**A:** `https://sol.gtokentool.com/en/market/marketManagement` redirects to the Jup entry at `https://sol.gtokentool.com/en/market/jupMarket`. To start from the Raydium entry with Raydium AMM selected by default, use `https://sol.gtokentool.com/en/market/jupMarket?dex=0`.

### Q: Can I still pick Raydium V2 or V3?

**A:** The page has no RaydiumV2, RaydiumV3, or separate **Pool type** control. Pick Raydium AMM, Raydium CPMM, or Raydium CLMM directly in **DEX selection**.

### Q: Are the fees and modes the same as in the Jup tutorial?

**A:** Yes. The four modes, wallet list, run log, and fees are all on the same page. For the full walkthrough, see [Volume bot tutorial](jup-volume-bot.md).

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
