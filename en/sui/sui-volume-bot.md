---
description: Sui volume bot - batches of wallets buy and sell automatically to run volume or push the price.
---

# Sui volume bot

**[Open the tool](https://sui.gtokentool.com/en/market)** <!-- tool-cta -->

GTokenTool's Sui volume bot uses batches of wallets to buy, sell, or wash-trade on a set interval, with three modes: push the price up, dump, and volume. Import wallets, pick the base and target tokens, set your parameters, and start it.

The platform fee is **0.02 SUI per on-chain transaction**, and you pay network gas on top.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Before you start

1. A computer or a phone.
2. Install Sui Wallet (now called Slush): [Sui Wallet setup guide](sui-wallet-setup-and-usage.md).
3. The private keys of the wallets you'll trade from.
4. The tokens those trades need.
5. Plenty of SUI and quote token in the wallets. Running short makes trades fail.

## Steps

### 1. Open the volume bot and connect a wallet

Volume bot: [https://sui.gtokentool.com/en/market](https://sui.gtokentool.com/en/market)

Check that the network in the top right is **Mainnet**, click **Connect wallet**, and use Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Connect wallet in the top right"><figcaption><p>Main network and Connect in the top right</p></figcaption></figure>

### 2. Pick the token pair

<figure><img src="../.gitbook/assets/en-sui3-volume-pair.png" alt="Token pair"><figcaption><p>Token pair: base token and target token</p></figcaption></figure>

**Base token (quote token):** Click the base token field and choose SUI, USDC, or USDT in the popup:

<figure><img src="../.gitbook/assets/en-sui3-volume-base-token.png" alt="Select the base token"><figcaption><p>Base token: SUI / USDC / USDT</p></figcaption></figure>

**Target token:** Click the target token field and enter the full Sui coin type in the popup (format `0x…::module::SYMBOL`, for example `0x0eab…369c::echo::ECHO`), then search and pick it. You need a wallet connected before you can search on-chain coins.

<figure><img src="../.gitbook/assets/en-sui3-volume-target-token.png" alt="Select the target token"><figcaption><p>Target token: enter the full coin type, then search</p></figcaption></figure>

### 3. Choose a mode and set the parameters

* **Buy (push the price up):** The target price must be above the current price; the amount is how much SUI to spend.
* **Sell (dump):** The target price must be below the current price; the amount is how many tokens to sell.
* **Volume:** Random buys and sells, with buy/sell probability, amount, and a minimum threshold.

<figure><img src="../.gitbook/assets/en-sui3-volume-sell-mode.png" alt="Sell mode parameters"><figcaption><p>Sell: target price and the fixed amount to sell</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-volume-wash-mode.png" alt="Wash Trading mode parameters"><figcaption><p>Wash Trading: buy and sell probability, amounts, and the minimum sell threshold</p></figcaption></figure>

Execution parameters:

* **Interval:** Seconds between each buy or sell.
* **Slippage:** The most a trade can lose. Raise it a little for a token that just launched.
* **DEX:** Pick the matching pool type, or trades may fail.
* **GAS:** About 0.01 SUI by default, about 0.02 SUI on fast, or set your own.
* **Advanced settings:** Multithreading (wallets compete, so a few trades may fail), max buy limit, number of rounds, and so on. Expand as needed.

### 4. Import the bot wallets

Click the **Bot wallets** tab on the right (or **Manage wallets**), then **Import wallet**:

* Import private keys of existing wallets, or batch-generate a new set.
* After importing, **Refresh wallets** updates balances and **Delete all** clears them.
* Only the wallets you check take part in trading.

<figure><img src="../.gitbook/assets/en-sui3-volume-bot-wallets.png" alt="Bot wallets"><figcaption><p>Bot Wallets: import wallets, then check the ones the bot should trade with</p></figcaption></figure>

### 5. Start it

Back on the **Volume bot** tab, check the wallets you want and click **Start**. The log streams in real time; click **Stop** when you're done. Each run saves a run record.

<figure><img src="../.gitbook/assets/en-sui3-volume-run-log.png" alt="Run log"><figcaption><p>Run Log: Start and Stop, the live log, and the current price</p></figcaption></figure>

## Results and notes

* A success line in the log, plus the matching transaction on Suiscan, means the trade is on-chain.
* Slippage, target price, gas, and multithreading all affect the success rate. Start small with a newly launched token.
* Private keys are only used to sign in the front end and the platform doesn't store them; move to fresh wallets after use.
* The fee is **0.02 SUI per transaction**, plus network gas, as shown on the page.
* Switching to another browser tab, minimizing the window, sleeping the computer, or locking the screen can delay execution. Closing the page stops further trades.

## FAQ

### Q: Why can't I find my target token?

**A:** You need the full Sui coin type (`0x…::module::SYMBOL`), not just the address, and a wallet has to be connected before you can search.

### Q: Why do trades keep failing?

**A:** Usually slippage is too low, gas is too low, the wrong DEX pool is selected, or the wallets are short on balance. Raise slippage and gas and try again.

### Q: Are my private keys safe?

**A:** Keys only sign locally and are never uploaded. Still, use dedicated wallets with small balances and swap to new ones when you're done.

## Connect with GTokenTool

* **Telegram community**: [join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [follow us for updates](https://x.com/gtokentool)
* **Docs**: [read the GitBook docs](https://docs.gtokentool.com/)
* **Open source**: [visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
