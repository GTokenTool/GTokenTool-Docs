---
description: "Volume bot: boost volume, buy, sell, and buy low/sell high from your own batch wallets, across multiple EVM chains."
---

# Volume bot

**[Open the tool](https://www.gtokentool.com/en/bot/robot?chainId=56)** <!-- tool-cta -->

The volume bot buys and sells your own token from a batch of wallets you generate or import, so trading volume and holder activity come from wallets you control rather than rented ones. Strategies cover buying, selling, volume boosting, and buy low/sell high (including a sandwich-protected volume mode). Amount range, interval, and slippage are all adjustable, and every trade is written to the run log.

## Video tutorial

{% embed url="https://youtu.be/wogKatGN3Ls" %}

The bot runs in your own browser tab and is never uploaded to a server. It follows the network menu at the top of the page, so any EVM chain the main site supports will work.

## Before you start

1. A browser wallet: MetaMask or any EVM wallet, used to connect the page's main wallet. Install steps: [MetaMask install guide](../fu-zhu-xin-xi/install-metamask.md).
2. Trading wallets: generate a batch at once in **Bot wallets**, or import private keys you already have. Private keys stay in your local browser only, and you can set how they unlock. Fund each wallet separately: the amount for one buy plus a little gas.
3. Fees: the per-trade service fee depends on the chain (0.0001 BNB per trade on BSC, 0.00003 ETH per trade on Ethereum; check the page for current rates). With a volume membership, shared platform nodes no longer charge per trade. **Volume membership can only be bought on BNB Chain**, and it then covers other chains too.
4. The token already has a pool: once you paste the contract address, the panel lists every pool it can trade (pool type, quote token, fee tier).

## Steps

### 1. Pick a network and connect your wallet

Open [Volume bot](https://www.gtokentool.com/bot/robot?chainId=56), pick a chain in the network menu at the top, then click **Connect wallet** in the top right and choose **Injected** (a browser extension wallet such as MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Choose Injected when connecting</p></figcaption></figure>

### 2. Enter the token address and pick a pool

Paste the token contract address into **1 · What to trade**, and the panel reads the tradable pools for you. The node defaults to the platform node (members use shared nodes at no per-trade charge). For the pool, choose **Automatic, by liquidity** or **Manual setup**.

<figure><img src="../.gitbook/assets/en-bot-target-2026-12.png" alt=""><figcaption><p>Enter the token address, then pick the node and pool</p></figcaption></figure>

### 3. Choose a strategy and set the parameters

Under **2 · Run strategy**, pick buy, sell, generate volume, buy low/sell high, or anti-MEV volume. Then set the amount range per trade, the interval between batches, and slippage. **Advanced settings** lets you set a target price and wallet allocation.

<figure><img src="../.gitbook/assets/en-bot-strategy-2026-12.png" alt=""><figcaption><p>Pick a strategy, then set amounts, intervals, and slippage</p></figcaption></figure>

### 4. Prepare wallets and start the run

Under **3 · Run**, click **Manage wallets** to generate or import trading wallets. Open **Wallet** first to top up gas and the buy amount in each wallet, then click **Approve in advance**.

Choose **Safe** or **Fast** execution and set how many wallets run per round. For the first run, use 1 wallet per round with a small amount; scale up once the fills and failure reasons in the log look right.

<figure><img src="../.gitbook/assets/en-bot-wallets-2026-12.png" alt=""><figcaption><p>Bot wallets: generate or import a batch of wallets</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bot-run-2026-12.png" alt=""><figcaption><p>Set the execution mode and wallets per round, then start</p></figcaption></figure>

### 5. Watch the log and stop the bot

The log lists every round and every trade, and each transaction hash opens in the block explorer. Switching pages does not stop the bot; closing or refreshing the page does. After stopping, use the same page to collect the tokens and native coin into one address.

## Results and notes

* Every buy + sell round costs you: buy tax + sell tax + pool fee × 2 + price impact × 2 + gas × 2. On a zero-tax pool that is roughly 0.6%–1%; on a 5%/5% taxed token one round trip already costs over 10%.
* Boosting too fast makes you an easy target for sandwich attacks. Start with 1 wallet per round and longer intervals.
* Private keys stay in your local browser, so keep any exported file safe: whoever holds it can take the funds.
* The bot runs with the tab; closing or refreshing the page stops whatever is running.
* Volume membership can only be bought on BNB Chain; once active, the bot on other chains uses shared nodes with no per-trade fee.

## FAQ

### Q: Do I need a membership to use it?

**A:** No, it runs without one, but limits are lower and each trade costs more. With a membership, shared nodes stop charging per trade. Membership can only be bought on BNB Chain and then works on every chain.

### Q: Where are the wallet private keys stored?

**A:** Generated wallets are stored in your browser, survive a refresh, and can be exported at any time. You can also set an unlock method to store them encrypted.

### Q: Which chains are supported?

**A:** Whatever the network menu at the top offers: every EVM chain the main site supports, including BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, Core, X Layer, Conflux eSpace, ApeChain, Morph, ARC, and Robinhood.

### Q: Why do I get sandwiched?

**A:** A sandwich bot spots your buy and slots a trade in before and after it to pocket the spread. Use the anti-sandwich volume strategy, lengthen the interval, or run fewer wallets per round.

### Q: What does boosting volume cost?

**A:** See Results and notes for the fixed cost of one round. The goal of volume boosting is to keep the built-in loss as small as possible, not to make money.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee regarding any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest with caution.**

