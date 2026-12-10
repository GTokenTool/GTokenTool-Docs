---
description: Watch buy orders on the tokens you pick and sell automatically when your rules trigger.
---

# Solana copy-sell bot tutorial

The copy-sell bot watches buy orders on the Solana tokens you choose and sells according to your sell rules. You can have one wallet watch every selected token, or map wallets to tokens one by one in order. Keep the page open after you start.

## Before you start

1. A computer or a phone with a Solana wallet installed ([Phantom wallet installation guide](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. The token addresses to watch. In **Sell rules** on this page the liquidity pool route is RAYDIUM CLMM (currently supported) and the base token is USDC.
3. The wallets that will do the selling. Import them under **Execution wallets**. The page states "Local session · no private key custody". Never send your private key to anyone, and never expose it in chats or screenshots.
4. Each execution wallet needs enough SOL (for network and priority fees), the tokens you want to sell, and a little USDC.
5. To send sell results to Telegram, get the group ID first: see [Set up copy-sell alerts](set-up-follow-up-selling-broadcasts-tutorial.md).
6. The page shows a 5% sell fee.

## Steps

### 1. Open the copy-sell bot page and connect your wallet

Open the copy-sell bot page: [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

Click **Connect** in the top right to connect a wallet, and confirm the network is **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/followupsell-enter.png" alt="Copy-sell bot page with Connect and Solana Mainnet in the top right"><figcaption><p>Open the copy-sell bot page, connect a wallet, and confirm the network is Solana Mainnet</p></figcaption></figure>

### 2. Pick a monitoring mode and add tokens

Choose a mode in **Monitored tokens**. The page defaults to **Many-to-many**: wallet 1 maps to token 1, and so on in order. **One-to-many** works differently: pick a single wallet and it watches every selected token.

When the list is empty it reads "No tokens yet. Add a token address to create your first monitoring task."

<figure><img src="../../.gitbook/assets/a2-followupsell-token-list-empty.png" alt="Monitored tokens: one-to-many and many-to-many, with an empty list"><figcaption><p>Choose one-to-many or many-to-many, then add tokens</p></figcaption></figure>

Click **+ Add token** and fill in the **Add token monitor** window, one address per line as the placeholder asks. The bottom of the window shows the deduplicated address count. Click **Clear** to start over, or **Confirm** to add them.

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="Add token monitor window"><figcaption><p>Enter token addresses, one per line, then confirm to add them</p></figcaption></figure>

### 3. Set the sell rules

In **Sell rules**, the liquidity pool route is RAYDIUM CLMM, marked as currently supported, and the base token is USDC.

**Filter by buy order size** and **Sell the position and keep copying** can be switched on as needed. With **Filter by buy order size** on, you can set **USDC amount at least** and **Token amount at least**; leave them empty for no limit. With **Sell the position and keep copying** on, you can set a **USDC threshold**: once it is hit, the bot sells the whole position once, then keeps following later buy orders. With the filter off, every buy order it catches gets followed.

<figure><img src="../../.gitbook/assets/a4-followupsell-sell-rules.png" alt="Sell rules: RAYDIUM CLMM, base token USDC"><figcaption><p>Sell rules: liquidity pool route RAYDIUM CLMM, base token USDC</p></figcaption></figure>

### 4. Set up Telegram notifications (optional)

**Notifications and infrastructure** is optional; monitoring works without it. **Telegram notifications** is on by default on this page. Enter your Telegram group ID in **Group ID** (placeholder: "Enter your Telegram group ID"). To get the group ID and add the alert bot, see [Set up copy-sell alerts](set-up-follow-up-selling-broadcasts-tutorial.md).

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Telegram notifications and group ID"><figcaption><p>Telegram notifications is on by default on the copy-sell page; enter the group ID</p></figcaption></figure>

### 5. Import execution wallets

In **Execution wallets**, click **Import wallet**. You can also use **Refresh wallets**, **Delete all**, **Transfer**, and **Collect**. The table columns are #, address, SOL balance, USDC balance, and actions. The empty state reads: no wallets imported yet, click **Import wallet** to add one. The page notes: "Import as many as you need; duplicate wallets are allowed."

Click **Refresh wallets** before each run to see the latest balances. Do not paste private keys into tutorials or chats.

In one-to-many mode a single wallet watches every selected token. In many-to-many mode wallet 1 maps to token 1; the page FAQ requires the number of wallets you select to match the number of tokens, and the usage notes add that it cannot exceed it.

<figure><img src="../../.gitbook/assets/a6-followupsell-wallets-empty.png" alt="Execution wallets, empty state"><figcaption><p>Import execution wallets. The list is empty until you do</p></figcaption></figure>

### 6. Review the pre-start checks and click **Start unmonitored tokens**

Check **Pre-start checks** under **Start monitoring**. While anything is missing they report separately: tokens "select at least one", wallets "import a wallet", and the sell rules side shows "every buy order caught". Once the checks pass, click **Start unmonitored tokens**. Click **Stop selected** when you want to stop.

**Start unmonitored tokens** stays disabled until tokens and wallets are ready.

<figure><img src="../../.gitbook/assets/a7-followupsell-start-buttons.png" alt="Pre-start checks, Start unmonitored tokens, Stop selected"><figcaption><p>Review the pre-start checks, then click Start unmonitored tokens</p></figcaption></figure>

### 7. Keep the page open and watch the execution log

Keep the page open after starting. With no events yet, the log reads: "No events yet. Once monitoring starts, caught buy orders, sell results, and transaction links show up here." Use **Clear log** to wipe the records. Below the log the page shows "Sell fee · 5%" and "Local session · no private key custody".

<figure><img src="../../.gitbook/assets/a8-followupsell-logs-empty.png" alt="Empty execution log with the 5% sell fee at the bottom"><figcaption><p>Execution log. The bottom shows the 5% sell fee, and that keys stay in the local session</p></figcaption></figure>

If you set up Telegram alerts, sell messages also arrive in the group. The screenshot below only shows the message format; it is not the result of these steps.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Example Telegram sell message"><figcaption><p>Example Telegram alert format (not the result of these steps)</p></figcaption></figure>

## Results and notes

* Every sell is a real on-chain transaction. Check the monitoring mode, sell rules, thresholds, and wallet mapping before you start.
* The page must stay open while it runs, otherwise monitoring may stop.
* The sell fee is 5%.
* One-to-many and many-to-many map wallets differently, so confirm the current mode before importing or selecting wallets.

## FAQ

### Q: What does the copy-sell bot charge?

**A:** The page shows a 5% service fee (5% sell fee).

### Q: Which wallets does the bot use?

**A:** In one-to-many mode one wallet watches every selected token. In many-to-many mode wallet 1 maps to token 1, and the number of wallets you select must match the number of tokens.

### Q: Does the bot sell on its own?

**A:** Yes. Once the current sell rules trigger, the bot sells automatically. Each sell is a real on-chain transaction, so check the trigger conditions, thresholds, and wallet mapping before you start.

### Q: Which pools are supported right now?

**A:** In **Sell rules** the liquidity pool route is RAYDIUM CLMM (currently supported) and the base token is USDC.

### Q: How do I set up Telegram alerts?

**A:** See [Set up copy-sell alerts](set-up-follow-up-selling-broadcasts-tutorial.md). On this page, turn on **Telegram notifications** and enter the group ID.

### Q: Does the platform hold my private key?

**A:** The page states "Local session · no private key custody". Only ever import wallets through **Import wallet** on the official page, and never send your private key to anyone.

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
