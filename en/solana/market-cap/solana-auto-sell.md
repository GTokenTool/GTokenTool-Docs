---
hidden: true
---

# 📤 Solana auto-sell tutorial

**[Open the tool](https://sol.gtokentool.com/en/market/AutoSell)** <!-- tool-cta -->

## Before you start

1. A computer or a phone
2. A Solana wallet ([Phantom wallet installation guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md))
3. The private keys of the wallets that will trade
4. The tokens you need for the batch trades
5. Some SOL to pay the transaction gas

## Things to know

1. The bot is `single-route`: a SOL pool can only be traded with SOL.
2. The bot supports every pool type.
3. Prices are unstable right after launch, so you usually have to `raise slippage` for a trade to go through.
4. Most failed trades come down to one of these: not enough balance (check whether a parameter was entered wrong), an expired transaction (slow node), a step skipped (trading before checking the pool), or a low priority fee (raise it).
5. Your private key is never stored on the platform, and everything runs in the frontend, so use it with confidence. If you would rather not, trade from a new wallet.

## Solana auto-sell walkthrough

### 1. Connect your wallet

Open the Solana auto-sell page: [https://sol.gtokentool.com/en/market/AutoSell](https://sol.gtokentool.com/en/market/AutoSell). Click to connect a wallet in the top right and choose the Main network.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-08-22.png" alt=""><figcaption></figcaption></figure>

### 2. Enter the token you want to trade in bulk

Search for the token by entering its contract address, then select the target token.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-07-00.png" alt=""><figcaption></figcaption></figure>

Then pick the matching base token.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-06-19.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-11-26.png" alt=""><figcaption></figcaption></figure>

### 3. Check the pool ID

After you pick the token, scroll down to the log at the bottom of the screen to see the current pool ID and the current price. Click `Clear log` to wipe the log; to check the pool ID again after clearing, click `Check pool`.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-04-44.png" alt=""><figcaption></figcaption></figure>

### 4. Set the parameters

**Trading mode:** buy then sell; sell only.

**Amount:** four options.

* All: buy every token in one go, ignoring price and slippage.
* Random: buy a random amount within the range you set.
* Fixed: buy a fixed amount of SOL.
* Random %: buy a random percentage within the range you set.

**Sell amount (%):** the percentage of the position to sell.

**Price change (%):** sets the price you sell at. <mark style="color:purple;">Buy then sell</mark>: with a price change of 2%, a position bought at 100 is sold at 102. <mark style="color:purple;">Sell only</mark>: with a price change of 2% and a current price of 100, the sell price is 102, and every wallet sells at 102. <mark style="color:purple;">If the price isn't reached within the sell time you set, the sell goes through at whatever the price is when the time runs out.</mark>

**Sell time:** the delay after each buy before the sell runs, in seconds.

**Execution interval:** the delay between wallets, in seconds.

**Slippage:** the maximum cost per trade you are willing to absorb. For a freshly launched token, set it higher.

**RPC:** the default node is public and slow; enter your own RPC node if you need faster execution.

**PUMP can't find the pool**: turn this on when PUMP can't find the pool.

**Auto-select DEX**: if you know the DEX, pick it manually; if you don't, turn this on. <mark style="color:purple;">If a trade fails with a manually picked DEX, switch to auto-select and try again.</mark>

**Gas:** this largely decides how fast your trades land; in principle, the higher the priority fee, the faster they go.

* Default: an extra 500000 gas, roughly 0.000175 SOL.
* Fast: an extra 1000000 gas, roughly 0.00035 SOL.
* Other: enter a custom gas fee.

{% hint style="warning" %}
If our nodes don't meet the thread requirements you need, buy a dedicated node.

If you click "Stop" and the threads keep running, click a few more times to stop them. If you choose sell all, they stop automatically.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-07.png" alt=""><figcaption></figcaption></figure>

### 5. Import batch wallets and set per-wallet parameters

Import your batch wallets and check their balances. Click `Refresh wallets` to refresh the balances, `Delete` on a row to remove that wallet, and `Sell` to sell from a single wallet. Fill in `Price change` and `Sell time`. <mark style="color:purple;">If you already set them above, you can skip this: every wallet then uses the values set above, or you can set parameters for each wallet separately.</mark>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-23.png" alt=""><figcaption></figcaption></figure>

### 6. Start the batch trades

You can watch the log in real time.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-37.png" alt=""><figcaption></figcaption></figure>

[_**GTokenTool | Solana tools for creating tokens, batch airdrops, and market-making bots**_](https://sol.gtokentool.com)

**Secure, open source, and the easiest all-in-one experience for Solana users.**



GTokenTool community:

Telegram: [**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter:  [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook: [**https://docs.gtokentool.com/**](https://docs.gtokentool.com/)

Github: [**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube: [**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)\
\
\
<mark style="color:purple;background-color:orange;">**GTokenTool**</mark>_<mark style="color:purple;background-color:orange;">reserves the right to change, suspend or cancel this announcement at any time and for any reason at its sole discretion, without prior notice. The information above is for reference only. GTokenTool makes no recommendation or guarantee regarding any virtual asset, product or promotion on this platform. Virtual asset prices are highly volatile and trading them carries substantial risk. Invest with caution.</mark>_
