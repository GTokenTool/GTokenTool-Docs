---
description: Watch buy orders on a token with your own rules, and either get a Telegram alert or let it freeze automatically.
---

# Solana auto-freeze tutorial

**[Open the tool](https://sol.gtokentool.com/en/market/autoFreeze)** <!-- tool-cta -->

Auto-freeze watches the Solana tokens you choose and acts on qualifying holder accounts by your rules; it can also send a Telegram alert first and let you confirm. You can have one wallet watch the whole token queue, or map wallets to tokens one by one in order. Keep the page open after you start.

## Before you start

1. A computer or a phone with a Solana wallet installed ([Phantom wallet installation guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
2. The token addresses to watch.
3. The wallets that will freeze, imported under **Freeze wallets**. Never send your private key to anyone, and never expose it in chats or screenshots.
4. Enough SOL and tokens in the tracking wallets, plus a little USDC. The page's **Notes** state that it currently supports adding and tracking Raydium CLMM USDC liquidity pools.
5. To receive Telegram alerts, get the group ID first: see [Set up auto-freeze alerts](set-up-auto-freeze-alerts.md). **Telegram notifications** is off by default on this page, so switch it on manually.
6. The page shows a 5% fee; Solana network and priority fees are charged separately.

## Steps

### 1. Open the auto-freeze page and connect your wallet

Open the auto-freeze page: [https://sol.gtokentool.com/en/market/autoFreeze](https://sol.gtokentool.com/en/market/autoFreeze)

Click **Connect** in the top right to connect a wallet, and confirm the network is **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/en-solal-af-enter.png" alt="Auto Freeze page with Connect and Solana Mainnet in the top right"><figcaption><p>Open the Auto Freeze page, click Connect, and confirm the network is Solana Mainnet</p></figcaption></figure>

### 2. Pick a monitoring mode

Choose a mode in **Monitor settings**. The page defaults to **One-to-many**, described as picking a single wallet that then watches every selected token. **Multi-sender** maps wallets to tokens, wallet 1 to token 1 and so on. Choose one-to-many when every token shares one signing wallet, and multi-sender when each token needs its own wallet.

<figure><img src="../../.gitbook/assets/en-solal-af-monitor-settings.png" alt="Monitoring settings: one-to-many, auto-freeze, auto-attach monitoring, advanced settings"><figcaption><p>One-to-many is the default; Auto Freeze and Auto Setup Monitoring are both off</p></figcaption></figure>

### 3. Turn on auto-freeze and auto-attach monitoring as needed

**Auto-freeze** is off by default, described as: freezes semi-automatically through the TG bot by default.

**Auto-attach monitoring** is off by default, described as: meant for use with automated market making; when it is on, token info syncs and monitoring attaches automatically with no manual run, so clear the token list before you use it. If you are not running the companion automated market making, leave it off.

Auto-freeze and Telegram alerts are two separate switches: turn on either one, or both.

### 4. Expand advanced settings if needed (optional)

**Advanced settings** is marked optional and collapsed by default. Open it to set notifications, trigger conditions, and the allowlist.

**Telegram notifications:** off by default on this page. Once it is on, **Group ID** appears with the placeholder "Enter your Telegram group ID". To get the group ID and add the alert bot, see [Set up auto-freeze alerts](set-up-auto-freeze-alerts.md).

<figure><img src="../../.gitbook/assets/en-solal-af-telegram.png" alt="Telegram alerts switched on, with the Group ID field"><figcaption><p>Telegram alerts is off by default on this page; switch it on and enter the group ID</p></figcaption></figure>

**Trigger conditions:** everything triggers by default. **Filter by buy order size** is off by default. Turning it on reveals **SOL buy amount ≥** and **TOKEN buy amount ≥**, with the placeholder "leave it empty to skip this condition". There is no USDC field here.

<figure><img src="../../.gitbook/assets/en-solal-af-order-size.png" alt="Order-size filter on, with the SOL order size and TOKEN order size fields"><figcaption><p>With Order-size filter on, set the SOL order size or the TOKEN order size, or leave a field blank</p></figcaption></figure>

**Freeze allowlist:** addresses on the allowlist are never frozen. Turn it on and enter one wallet address per line.

<figure><img src="../../.gitbook/assets/en-solal-af-whitelist.png" alt="Freeze Whitelist switched on, with one wallet address per line"><figcaption><p>Freeze Whitelist takes one wallet address per line</p></figcaption></figure>

**DEX selection / Liquidity pool route:** the default is PumpFun Swap, and the dropdown currently offers Raydium CLMM and PumpFun Swap. At the same time, the page's **Notes** say: "It currently supports adding and tracking Raydium CLMM USDC liquidity pools. Make sure the tracking wallets hold enough SOL and tokens, and a little USDC." and "To top up the tokens, stop tracking first. If it won't stop, refresh the page." The dropdown includes PumpFun Swap while the notes only mention Raydium CLMM. Go by the pool you actually want to watch, pick the matching DEX on the page, and keep the notes in mind.

<figure><img src="../../.gitbook/assets/en-solal-af-dex-dropdown.png" alt="DEX Selection dropdown: Raydium CLMM and pump.fun Swap"><figcaption><p>DEX Selection offers Raydium CLMM and pump.fun Swap, with pump.fun Swap as the default</p></figcaption></figure>

### 5. Add tokens to the queue

**Token queue** offers **Add token**, **Delete selected**, **Run selected**, and **Stop selected**. The columns are token address, caught buy orders, and status. When the queue is empty the page says: no tokens in the queue yet, add one first or import in bulk; enter token addresses, one per line.

Click **Add token** or **+ Add token** to open the **Add token monitor** window, the same one used on the copy-sell page: enter token addresses one per line, the deduplicated count shows at the bottom, and you can **Clear** or **Confirm**.

<figure><img src="../../.gitbook/assets/en-solal-add-token-monitor.png" alt="Add Token Monitoring window"><figcaption><p>Paste the token addresses into Add Token Monitoring, one address per line, then click Confirm</p></figcaption></figure>

To top up the tokens, stop tracking first. If it won't stop, refresh the page.

### 6. Import freeze wallets

In **Freeze wallets**, click **Import wallet**. You can also use **Refresh wallets**, **Delete all**, **Transfer**, and **Collect**. The columns are #, address, SOL balance, base token, and actions. The empty state reads: no wallets imported yet, click **Import wallet** to add one. The page notes: "Import as many as you need; duplicate wallets are allowed."

In one-to-many mode every selected token shares one signing wallet. In multi-sender mode wallet 1 maps to token 1, the number of wallets you select cannot exceed the number of tokens, and removing a token automatically deselects any wallet over the limit.

<figure><img src="../../.gitbook/assets/en-solal-af-wallets-empty.png" alt="Freeze execution wallets, empty state"><figcaption><p>Freeze execution wallets stays empty until you click Import Wallet</p></figcaption></figure>

### 7. Click **Run selected** and keep the page open

Select the tokens to watch and their wallets, check the monitoring rules, then click **Run selected**. Click **Stop selected** to stop. Keep the page open while it runs.

With no events yet, the execution log says you can view caught buy orders and results once it starts. Use **Clear log** to wipe the records. Below the log the page shows "Fee: 5%".

<figure><img src="../../.gitbook/assets/en-solal-af-run-log.png" alt="Token queue with three tokens and an empty execution log, 5% fee"><figcaption><p>Click Run Selected in the token queue and follow results in the execution log; Fee: 5% sits at the bottom</p></figcaption></figure>

If Telegram notifications are on, alerts also arrive in the group. The screenshot below only shows the message format; it is not the result of these steps.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Example Telegram auto-freeze alert"><figcaption><p>Example Telegram alert format (not the result of these steps)</p></figcaption></figure>

## Results and notes

* The page must stay open while it runs, otherwise monitoring may stop.
* Auto-freeze and Telegram alerts are independent: turn on one, or both, as you need.
* The page shows a 5% fee; Solana network and priority fees are charged separately.
* **DEX selection** currently offers PumpFun Swap and Raydium CLMM, while **Notes** only mention Raydium CLMM USDC liquidity pools. Read both, pick the pool you want to watch, and don't skip the funding tips in the notes.
* To top up the tokens, stop tracking first; refresh the page if it won't stop.

## FAQ

### Q: What does auto-freeze charge?

**A:** The page shows a 5% service fee. Solana network and priority fees are charged separately.

### Q: Which pools does auto-freeze support?

**A:** **DEX selection / Liquidity pool route** currently offers Raydium CLMM and PumpFun Swap, with PumpFun Swap as the default. The page's **Notes** also state that it currently supports adding and tracking Raydium CLMM USDC liquidity pools. Read both.

### Q: How do I set up Telegram alerts?

**A:** See [Set up auto-freeze alerts](set-up-auto-freeze-alerts.md). On this page, open **Advanced settings**, turn on **Telegram notifications**, and enter the group ID. Auto-freeze and Telegram alerts are two separate switches.

### Q: What is the difference between one-to-many and multi-sender?

**A:** In one-to-many mode one signing wallet watches every selected token. In multi-sender mode wallet 1 maps to token 1, and the number of wallets you select cannot exceed the number of tokens.

### Q: In multi-sender mode, can I select more wallets than tokens?

**A:** No. The wallet selection follows the number of selected tokens; removing a token automatically deselects any wallet over the limit.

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
