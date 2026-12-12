---
description: "Copy trading: watch a token's V2/V3 pools and mirror on-chain trades automatically by whitelist, amount range, ratio, and direction."
---

# Copy trading

**[Open the tool](https://www.gtokentool.com/en/bot/follow?chainId=56)** <!-- tool-cta -->

Copy trading does not follow some KOL's account. It watches the **full set of V2/V3 pools** for one token across exchanges (PancakeSwap, Uniswap, and their deployments on each chain). When a trade that matches your rules lands in one of those pools, it is mirrored at your chosen ratio. You can also flip it: they buy, you sell; they sell, you buy.

Four settings do the work. The whitelist decides who you follow, the amount range decides how big a trade has to be, the ratio decides how much you mirror, and direction decides whether to copy the buy or the sell. Matching trades are sent immediately with no second confirmation, so the defaults stay conservative: prove it with a small amount before scaling up.

Execution wallets are the same ones you imported for the [volume bot](volume-bot.md); there is no separate set to maintain. Copy trading is its own page, so moving to other pages of the site does not stop it.

## Before you start

1. A browser wallet switched to a chain that copy trading supports. Currently: BNB Chain, BSC testnet, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood, Arc. On any other chain the page says copy trading is not supported there. Install steps: [MetaMask install guide](../fu-zhu-xin-xi/install-metamask.md).
2. Execution wallets: generate or import them in the [volume bot](volume-bot.md) wallet panel or through **Manage wallets** on this page. Each wallet needs three things covered: the amount for this copy trade, the 5% service fee, and at least 0.001 native coin held back for gas.
3. The token already has a pool: it trades in a V2 or V3 exchange such as PancakeSwap or Uniswap. Once you enter the contract address the page finds the pools for you; there is no need to track down pool addresses by hand.
4. Fees: **5%** of the trade value per trade, charged in the quote token (BNB for a native-coin pool, USDT for a USDT pool). Buys are charged from your wallet, sells out of the proceeds. There is no per-chain flat fee, and no membership is required.

## Steps

### 1. Open the copy trading page and connect your wallet

Open [Copy trading](https://www.gtokentool.com/bot/follow?chainId=56), confirm BNB Chain in the network menu at the top, then click **Connect wallet** in the top right and choose **Injected** (a browser extension wallet such as MetaMask). Execution wallets and trade sending only show up after you connect.

<figure><img src="../.gitbook/assets/en-ct-01-connect-injected.png" alt=""><figcaption><p>Choose Injected when connecting</p></figcaption></figure>

### 2. Pick a DEX, enter the token address, and choose a fee tier

In **Copy settings**, pick a DEX first (BNB Chain has PancakeSwap V2/V3 and Uniswap V2/V3), then paste the contract address of the token you want to follow. The panel looks up the pools and shows the pair, reference price, and pools being watched in the summary bar.

If you pick a V3 DEX you also choose a fee tier: 0.01% / 0.05% / 0.25% / 1% on PancakeSwap V3, and 0.01% / 0.05% / 0.3% / 1% on Uniswap V3. Tiers with no pool on that DEX are greyed out. Each tier trades at a different price, and which one to follow is your call. Leave **Quote token (pool)** empty for the native-coin (BNB) pool, or pick a quote token such as USDT.

<figure><img src="../.gitbook/assets/en-ct-02-dex-token-pool.png" alt=""><figcaption><p>Pick a DEX and enter the token address; the panel finds the pair and the pools it will watch</p></figcaption></figure>

### 3. Set the whitelist, amount range, and copy direction

**Whitelist** takes one address per line and limits copying to trades from those addresses. Leave it empty and nothing is filtered by address, so every trade in the pool counts (the page warns you in red). **Excluded addresses** are the ones never followed; your execution wallets are added automatically so you do not copy yourself.

**Amount range to watch** is entered in the quote token (BNB for a native-coin pool). Source trades below the minimum or above the maximum are skipped; leave the maximum empty for no cap. **Copy ratio** is a percentage of the source trade, from 1 to 500. For a buy it is based on the BNB the source trade spent: at 100% a 1 BNB source buy is copied with 1 BNB, at 10% with 0.1 BNB. For a sell it is based on the number of tokens the source trade sold. **Slippage protection** sets the minimum amount this trade will accept, and defaults to 10%.

Last, tick the direction: a source buy can be copied as a buy or flipped into a sell, and a source sell can be copied as a sell or flipped into a buy. You can enable just one of the two switches. Note the key fact printed under this block: matching trades are sent immediately with no second confirmation, and each one costs a 5% service fee on the trade value.

<figure><img src="../.gitbook/assets/en-ct-03-rules-whitelist-ratio.png" alt=""><figcaption><p>Whitelist, amount range to watch, copy ratio, slippage, and copy direction</p></figcaption></figure>

### 4. Prepare the execution wallets

Expand the **Execution wallets** card. It lists the wallet pool shared with the volume bot, with columns for address, native balance, token balance, and copy order. Copy trading rotates through these wallets in order, and each one needs enough for the trade amount plus the 5% service fee, with some native coin left over for gas.

If you need more wallets or a different batch, click **Manage wallets** on the right of the card to open **Bot wallets**, then import private keys or generate new wallets. The wallet pool cannot be changed while copy trading runs; stop it first.

<figure><img src="../.gitbook/assets/en-ct-04-execution-wallets.png" alt=""><figcaption><p>Execution wallets: addresses, balances, and copy order</p></figcaption></figure>

### 5. Start copy trading

Click **Start copy trading** to begin watching. While it runs, a red **Copy trading running** bar sits at the top of the panel with four counters behind it: scanned / matched / executed / skipped. Settings lock at that point, so click **Stop copy trading** before changing anything. Moving to other pages of the site does not stop it; closing or refreshing the page, or switching chains, does.

<figure><img src="../.gitbook/assets/en-ct-05-start-run.png" alt=""><figcaption><p>Click Start copy trading to watch pool trades</p></figcaption></figure>

## Results and notes

Once started, the log writes line by line: the pair and number of pools being watched, the settings actually in effect, and every copied trade or the reason it was skipped.

<figure><img src="../.gitbook/assets/en-ct-06-running-log.png" alt=""><figcaption><p>Run log: the watched pool, active settings, and the node in use</p></figcaption></figure>

* A hash marked **source order** is the other trader's transaction that triggered the copy; one marked **transaction** is your own. Either opens in the block explorer.
* Skips are logged two ways. Filtered trades (not on the whitelist, excluded address, direction not enabled) are rolled into one "filtered in the last minute" line with a count. Trades outside the amount range, with insufficient wallet balance, or without enough gas held back get their own skip line on the spot. **Hide skipped** collapses those lines.
* The 5% service fee is only one cost. Add the pool fee (about 0.25%–0.3% on V2, the tier you picked on V3), slippage, and gas. Copy trading repeats someone else's trade by your rules; it does not mean the copied buy makes money.
* With an empty whitelist, any buy in the pool that falls inside your amount range triggers a copy. Start with one or two addresses and a ratio around 10%, get one small trade through, then scale up.
* Reverse copy trading still places real orders: selling when they buy is shorting into a one-way rally. Test it with small amounts first.
* Switching chains in the top bar stops copy trading immediately, since it was watching pools on the old chain. After changing the token or fee tier, check the pools listed in the summary bar again.
* Execution wallet private keys only sign locally in your browser; copy trading never stores or uploads them. The wallet pool is the same one the volume bot uses.

## FAQ

### Q: Does copy trading use my private keys?

**A:** Execution wallets are generated or imported in the volume bot panel, and signing happens in your local browser. Copy trading itself never stores or uploads private keys.

### Q: Which chains are supported?

**A:** BNB Chain, BSC testnet, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood, and Arc. On other chains the page reports that copy trading is not supported because no followable V2/V3 exchange has been configured for that chain.

### Q: Can I leave the whitelist empty?

**A:** Yes, but then you follow the whole pool and any buy inside your amount range triggers a copy. To follow specific traders, put one address per line in the whitelist.

### Q: Why did some trades not get copied?

**A:** The amount range, whitelist, excluded addresses, and direction each filter trades out. Even a match can be skipped because of insufficient wallet balance, not enough gas held back, or node lag. The log gives the specific reason, and skip reasons are counted together.

### Q: How is the service fee calculated?

**A:** 5% of the trade value, charged in the quote token. On a native-coin pool, copying a 1 BNB buy at 100% spends 1 BNB plus a 0.05 BNB service fee, with gas on top; sells have 5% taken out of the proceeds.

### Q: How does copy trading relate to the volume bot?

**A:** They share the same execution wallets and the same node list, but copy trading is its own page at /bot/follow and reacts to real pool trades instead of trading on a timer. Switching chains stops copy trading.

### Q: What is reverse copy trading?

**A:** You flip the direction: when the source trade buys, you sell, and when it sells, you buy. It suits hedging or buying dips, but the orders are real and can lose money. Verify with small amounts first.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/GTokenTool/GTokenTool-Docs/)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee regarding any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest with caution.**
