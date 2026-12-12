---
description: Full walkthrough for the Pump.fun volume bot.
hidden: true
---

# Pump.fun volume bot tutorial

**[Open the tool](https://sol.gtokentool.com/en/market/pumpMarket)** <!-- tool-cta -->

The Pump.fun volume bot is a bot system for automated and batch trading on the pump.fun bonding curve, buying and selling at a target price you set. It manages many accounts at once, so batches go out faster and cheaper, and your capital goes further.

## Video demo

{% embed url="https://youtu.be/wwexq1wDYP0" %}
Video tutorial
{% endembed %}

With the Pump.fun volume bot you can manage many accounts in one place, run batches efficiently, cut trading cost and time, and put your capital to better use.

## Before you start

1. A computer or a phone
2. A Solana wallet ([Phantom wallet installation guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md))
3. The private keys of the wallets that will trade
4. The tokens you need for the batch trades
5. Some SOL to pay the transaction gas

## Things to know

1. The bot is `single-route`: a SOL pool can only be traded with SOL.
2. The bot supports pump pools for now.
3. Prices are unstable right after launch, so you usually have to `raise slippage` for a trade to go through.
4. Most failed trades come down to one of these: not enough balance (check whether a parameter was entered wrong), an expired transaction (slow node), a step skipped (trading before checking the pool), or a low priority fee (raise it).
5. Your private key is never stored on the platform, and everything runs in the frontend, so use it with confidence. If you would rather not, trade from a new wallet.

## Pump.fun volume bot tutorial

### 1. Connect your wallet

Open the Pump.fun volume bot page: [https://sol.gtokentool.com/en/market/pumpMarket](https://sol.gtokentool.com/en/market/pumpMarket). Click to connect a wallet in the top right and choose the Main network.

<figure><img src="../../.gitbook/assets/en-solmkt-pump-enter.png" alt="Pump.fun bot page with the English UI"><figcaption><p>The page in English: title <strong>Market Value Management</strong>, tabs <strong>Volume Bot</strong> and <strong>Run History</strong> plus <strong>Full Screen</strong>, <strong>Live data report</strong> with <strong>Verify Balance</strong>, and the right panel reads <strong>Module · Pump Zone</strong> with <strong>Batch Trading</strong> selected. The header shows <strong>English</strong>, <strong>Solana Mainnet</strong> and <strong>Connect</strong></p></figcaption></figure>

### 2. Enter the token you want to trade in bulk

Search for the token by entering its contract address, then select the target token.

<figure><img src="../../.gitbook/assets/en-solmkt-pump-target-open.png" alt="Select Target Token window in English"><figcaption><p>In <strong>Token Pair</strong> (01) click the target token slot, which reads <strong>Select Target Token</strong>, to open the <strong>Select Target Token</strong> window with its <strong>Token Address</strong> field</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-pump-target-search.png" alt="Select Target Token window with the searched token"><figcaption><p>After the contract address is pasted, the window lists the result <strong>Kickcoin</strong> with <strong>Symbol: Kickcoin</strong> and the short address <strong>HG6F...Gze6</strong></p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-pump-token-pair.png" alt="Token Pair with the selected token and PUMP as the DEX"><figcaption><p><strong>Token Pair</strong> once selected: <strong>TARGET TOKEN</strong> Kickcoin HG6F...Gze6, <strong>BASE TOKEN</strong> SOL So11...1112, <strong>DEX SELECTION</strong> PUMP, and the note "Keep slippage low and buy slowly"</p></figcaption></figure>

### 3. Check the token's current price in the pool

After you pick the token, scroll down to the log at the bottom of the screen to see the current price of the token in the pool. Click `Clear log` to wipe the log; to confirm the current price again after clearing, click `Check pool`.

<figure><img src="../../.gitbook/assets/en-solmkt-pump-run-log.png" alt="Run Log in English showing a passed pool check"><figcaption><p><strong>Run Log</strong> (07) after <strong>Check Pool</strong>: the entry reads "Pool check passed-6xbi8N1NYMKQwkpocTVJc7aq9cV1g1nM4LPxqiM5iR5F, Current Price $ 0.000001633333038479", with <strong>Clear Log</strong>, <strong>Check Pool</strong>, <strong>Start</strong>, <strong>Stop</strong> and "Fee: 0.001 SOL"</p></figcaption></figure>

### 4. Import your batch wallets

Import your batch wallets and check their balances; click `Refresh wallets` to refresh the balances. Click `Delete all` to remove every wallet. Select wallets and click `Sell all` to sell all of the target token held in them. Click `Delete` on a row to remove that single wallet, or `Sell` to sell all of the target token in that wallet. Click the refresh icon next to the target token to refresh its balance in each wallet.

<figure><img src="../../.gitbook/assets/en-solmkt-pump-wallet-list.png" alt="Wallet List empty state in English"><figcaption><p><strong>Wallet List</strong> (06) in English: buttons <strong>Import Wallet</strong>, <strong>Refresh wallets</strong>, <strong>Delete all</strong>, <strong>Sell All</strong>, the <strong>SOL</strong> and <strong>TARGET TOKEN</strong> balance boxes each with <strong>Transfer</strong> and <strong>Sweep</strong>, columns <strong># / ADDRESS / SOL BALANCE / TARGET TOKEN / ACTIONS / BUYING / SELLING</strong>, and the empty state "No wallets imported yet. Use Import Wallet to add them."</p></figcaption></figure>

### 5. Set the parameters

**Trading mode:** pump buys the token; dump sells the token; volume buys and sells at random.

**Target price:** in pump mode, <mark style="color:purple;">the target price must be above the current token price</mark>. In dump mode, <mark style="color:purple;">the target price must be below the current token price</mark>.

**Amount:** in pump mode this is the amount of SOL you spend. In dump mode it is the number of tokens you sell.

* **All:** sell every token in one go, ignoring price and slippage.
* **Random:** buy or sell random amounts within the range you set.
* **Fixed:** buy a fixed amount of SOL, or sell a fixed number of tokens.

**Buy chance (%):** in volume mode, how often a buy is placed.

**Sell chance (%):** in volume mode, how often a sell is placed.

**Buy amount:** the range of SOL to spend on a buy.

**Sell amount (%):** the percentage of tokens to sell.

**Minimum sell threshold:** when the target token balance drops to this level, the bot only buys.

**Execution interval:** the time between each buy or sell, in seconds.

**Slippage:** the maximum cost per trade you are willing to absorb. For a freshly launched token, set it higher.

**Gas:** this largely decides how fast your trades land; in principle, the higher the priority fee, the faster they go.

* Default: an extra 500000 gas, roughly 0.000175 SOL.
* Fast: an extra 1000000 gas, roughly 0.00035 SOL.
* Other: enter a custom gas fee.

**Rounds:** how many trades to run. <mark style="color:purple;">If you set this, the bot stops automatically at that count, without you stopping it.</mark> One pass through every wallet counts as one round.

**Multi-threaded:** with this on, wallets compete with each other, and a new wallet failing at first is normal; it sorts itself out after one round.

{% hint style="warning" %}
If our nodes don't meet the thread requirements you need, buy a private node.

If threads don't stop after you click stop, click stop a few more times; selecting **All** in dump mode stops them automatically.
{% endhint %}

**Pump mode parameters:**

<figure><img src="../../.gitbook/assets/en-solmkt-pump-mode-buy.png" alt="Buy mode amount and execution settings in English"><figcaption><p><strong>Buy</strong> is the mode the page offers where this guide says pump: <strong>Mode</strong> (02) chips are <strong>Buy / Sell / Wash Trading / Snipe protection</strong>, <strong>Amount</strong> (03) defaults to <strong>Fixed</strong> 0.01 SOL, <strong>Execution</strong> (04) shows <strong>INTERVAL BETWEEN ROUNDS (SECONDS)</strong> 0 to 1, <strong>SLIPPAGE (%)</strong> 10 and <strong>GAS</strong> <strong>Default</strong> 500000</p></figcaption></figure>

**Dump mode parameters:**

<figure><img src="../../.gitbook/assets/en-solmkt-pump-mode-sell.png" alt="Sell mode amount and execution settings in English"><figcaption><p><strong>Sell</strong> is the mode this guide calls dump: <strong>Amount</strong> (03) is <strong>Fixed</strong> 1000 in the target token unit (Kickcoin here), and <strong>Execution</strong> (04) matches Buy — interval 0 to 1 second, slippage 10, <strong>GAS Default</strong> 500000</p></figcaption></figure>

**Volume mode parameters:**

<figure><img src="../../.gitbook/assets/en-solmkt-pump-mode-wash.png" alt="Wash Trading mode parameters in English"><figcaption><p><strong>Wash Trading</strong> is the mode this guide calls volume: <strong>Amount</strong> (03) shows <strong>BUY PROBABILITY (%)</strong> 50, <strong>SELL PROBABILITY (%)</strong> 50, <strong>BUY AMOUNT (SOL)</strong> 0.01 to 0.02, <strong>SELL AMOUNT PERCENTAGE (%)</strong> 40 to 60 and <strong>MINIMUM SELL THRESHOLD (KICKCOIN)</strong> 1</p></figcaption></figure>

### 6. Start the batch trades

Select your wallets, click `Start`, and trading begins. You can watch the log in real time. When it finishes, click `View hash` in the log, copy the hash, and check the transaction on the [block explorer](https://solscan.io/); you can also click the refresh icon next to the target token to see whether the trade went through.

**Pump mode as an example:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-47-29.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-17-53.png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Note**: this bot is mainly for trading PUMP bonding-curve tokens. If the token has already migrated to Raydium, use the other bot and select Raydium AMM.
{% endhint %}

## FAQ

### Q: Why can't it find my pool?

**A:** The bot doesn't support Token2022 tokens yet, so pools for that token type may not show up.

### Q: If I import several addresses for anti-MEV volume, is the count per address or in total?

**A:** The count is the total across all addresses. One buy plus one sell in an address counts as one. Wallets take turns until the total is reached.

### Q: Can this bot snipe new launches?

**A:** The volume bot is for project teams managing their own token, not for sniping new launches. You can trade with it, but it won't buy and sell as fast as tools like PEPE BOT; that feature isn't available yet.

### Q: How many wallets can I import at most?

**A:** To keep things stable and smooth, import fewer than 100 wallets at a time.

### Q: Does the platform get my private key?

**A:** Never. Your private key is never stored on the platform, and everything runs in the frontend, so use it with confidence. If you would rather not, trade from a new wallet.

[_**GTokenTool | Solana tools for creating tokens, batch airdrops, and market-making bots**_](https://sol.gtokentool.com)

**Secure, open source, and the easiest all-in-one experience for Solana users.**

GTokenTool community:

Telegram: [**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter: [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook: [**https://docs.gtokentool.com/**](https://docs.gtokentool.com/)

Github: [**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube: [**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)\
\
\
<mark style="color:purple;background-color:orange;">**GTokenTool**</mark>_<mark style="color:purple;background-color:orange;">reserves the right to change, suspend or cancel this announcement at any time and for any reason at its sole discretion, without prior notice. The information above is for reference only. GTokenTool makes no recommendation or guarantee regarding any virtual asset, product or promotion on this platform. Virtual asset prices are highly volatile and trading them carries substantial risk. Invest with caution.</mark>_
