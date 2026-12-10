---
description: Logos, pools, locks, market cap operations, and the questions that come up after launch
---

# Listing and trading

Logos, pools, locks, market cap operations, and the questions that come up after launch. For step-by-step instructions, see the guide for each tool.

## Related guides

- [Liquidity and pools](../evm/liquidity/README.md)
- [Locks](../evm/lock/README.md)
- [Volume bot](../evm/market/README.md)

A token only creates value once it circulates; creating it is not the end of the job. Ongoing token management, trading support, and troubleshooting decide whether the project runs smoothly, which is what this section covers.

### 1. Where do the tokens go after creation?

* All of them go to the wallet address you connected when you created the token.

### 2. Why don't I see the token in my wallet?

* Some wallets don't list new tokens automatically. Add it yourself with the custom token option.

<figure><img src=".gitbook/assets/image (6) (1).png" alt=""><figcaption></figcaption></figure>

### 3. How do I make the contract open source and verify the code?

* Requirements differ by chain:
* EVM chains (BSC, ETH, Base, and others) are open source by default, so there is nothing to do;
* X Layer needs you to do it manually ([open-source guide](../fu-zhu-xin-xi/x-layer-token-source-code-verification-guide.md));
* Solana, Sui, and TON don't need it for now;
* TRON needs it done manually ([open-source guide](../tron/token-open-source-verification.md)).

### 4. How do I get the token trading?

* The token needs a liquidity pool before it can trade. Adding liquidity works differently on each chain and each DEX, so read the guides below:
* [Create liquidity on Solana with Raydium AMM](../solana/liquidity-management/create-raydium-amm-liquidity.md)
* [Create liquidity on Solana with Raydium CPMM](../solana/liquidity-management/create-raydium-cpmm-liquidity.md)
* [Add stable-pool (CLMM) liquidity on Solana](../solana/liquidity-management/add-stablecoin-clmm-liquidity.md)
* [Create liquidity and buy on Solana with PumpSwap](../solana/liquidity-management/create-pumpswap-liquidity-and-buy.md)
* [Create liquidity on Solana with Meteora DLMM](../solana/liquidity-management/create-meteora-dlmm-liquidity.md)
* [Create liquidity on BSC and buy 100% at launch](../kun-bang-zhuan-qu/buy-the-launch-while-pooling-bnb-chain-only.md)
* [Create a Cetus stable pool on Sui](../sui/create-a-cetus-stable-pool-on-sui.md)

### 5. Can I transfer tokens without a pool?

* Yes. Transfers don't depend on a pool, so you can transfer any time.

### 6. Why is my token flagged as high risk?

* A standard token has no risk at all. Many risk-scoring and custodial platforms judge risk by contract authorities, pool size, holder distribution, and other rules, and each one weighs them differently. Complex features such as minting or a blocklist get flagged more easily. The same token can pass on OKX and fail on Binance. So if risk matters to you, create a **standard token**.

### 7. Why doesn't my token show a logo?

* Display rules differ by wallet, chain, and platform:
* **Paid display:** some platforms (Ave, TokenPocket) only show a logo if you pay;
* **Automatic:** some platforms (the OKX wallet, for example) may show Solana logos by default;
* **Manual upload:** some chains (BSC, ETH) require you to upload the logo and submit a website and social links for review;
* **Data feeds:** some platforms (PancakeSwap, Trust Wallet) pull data from CMC and CG.
* To get a logo listed, ask the group admin [@xuxugege](https://t.me/xuxugege)

<figure><img src=".gitbook/assets/image (7) (1).png" alt="" width="291"><figcaption></figcaption></figure>

### 8. Why doesn't my token show a price?

* Price display is up to each platform:
* Shows a price: once there is a pool and trading, Ave, Dextool, GMGN, and similar platforms show one; the OKX wallet may show one;
* No price: platforms such as TokenPocket need high trading volume, a large holder base, and a big pool before a price can appear, and there is no fixed standard.

### 9. Does the token need a website and a whitepaper?

* We recommend it, if budget and skills allow. A mature token project includes a website, a whitepaper, a Telegram group, an X account, a Medium blog, and Discord.
* Further steps:
* Get an audit report from an audit firm;
* Apply for a CMC (CoinMarketCap) listing;
* Apply for a CG (CoinGecko) listing.

### 10. Can the token be tied to a real-world business, company, or app?

* It depends on how complex the integration is, but generally it is unlikely. You need dedicated engineers to handle it, and the token itself has to be compliant.

### 11. Can I use the token on other chains?

* Technically yes, but it takes a cross-chain bridge to move the token from one chain to several. Without a bridge, it can't be done.

### 12. I have no money for a pool or a logo after creating the token. Can I run a presale first?

* Yes. A presale is exactly that: use your token to raise funds early, then spend those funds marketing the token.
* [Runes presale](https://www.gtokentool.com/createInscription), [IDO / private presale](https://www.gtokentool.com/idov2?chainId=56).

### 13. Who can create the pool?

* In theory, any address holding the token can, but in practice it is the team. If you turned on the manual trading switch, nobody but you can create one.

### 14. **Once I create a pool, how do users trade, and where?**\* Generally they trade where you created the pool. A BSC token trades on PancakeSwap, an ETH token on Uniswap, a Solana token on Raydium, and so on.

### 15. **Can the token be swapped directly in the OKX Web3 wallet or TokenPocket?**\* Not necessarily. Wallets use DEX aggregators that only route tokens meeting their requirements (TP's swap and Phantom's built-in swap have strict rules). If your token can't be traded in a given wallet, ask that wallet's support.

### 16. **How much do I need to put into the pool? Is there a minimum?**\* There is no network-wide minimum for a first pool; in theory you can add very little. How much you put in (USDT, BNB, ETH, and so on) is entirely up to your budget and your goals. There is no mandatory amount.

### 17. **Does it matter whether I put in a lot or a little?**\* Broadly, the more you put in, the more tokens a user can buy at once.

* With 100 USDT in the pool, a user can buy 100-200 USDT worth of the token in one go;
* With 10 USDT, a single buy is limited to 10 USDT worth of the token.

### 18. Is there a way to put in less money but let users buy more?

* Normally the pool needs a matching amount of USDT before users can buy. A stable pool can get around that.
* On Solana, [create a CLMM stable pool](../solana/liquidity-management/add-stablecoin-clmm-liquidity.md). You add only your own token through single-sided liquidity, with no USDT or other value coin, and users can still buy. That gives you a small pool that handles large trades.

### 19. **Do I have to put every token into the pool? Can I keep some back?**\* Of course. When you create liquidity for the first time, you can add any number of tokens to the pool (up to the total supply); the pool doesn't need all of them. How much you keep back is entirely up to you.

### 20. **Will the pool run out of tokens? What happens then?**\* By the logic of the pool contract, the pool never sells out. The token count falls as people buy, but the price rises step by step. The balance approaches zero while the price climbs toward infinity. So the count never actually reaches zero; it only shrinks, and every buy gets you fewer tokens. If you want more tokens in the pool, add liquidity.

* <mark style="color:blue;">Important:</mark> never transfer tokens straight to the pool address, or the USDT in the pool will be drained.

### 21. **Can I get my money back out of the pool?**\* When you create liquidity you receive an LP token representing your share. As long as you don't burn that LP token, you can pull the tokens back out at any time. How much you get depends on what the pool holds at that moment.

### 22. **When someone buys my token, where does the money go? Straight to my address?**\* No. A buyer puts money into the pool and the pool gives them tokens. A seller puts tokens in and the pool gives them money. The whole flow runs through the pool. To collect what buyers paid, withdraw from the pool.

* Buyer: money goes into the pool, tokens come out to the buyer;
* Seller: tokens go into the pool, money comes out to the seller;
* Team: you have to withdraw from the pool to receive the money buyers paid.

### 23. **After someone buys my token, can I freeze them so they can't sell?**\* Yes, if your token has a blocklist. But it is a risky feature, and tokens that have it are often flagged as high risk.

### 24. **How is the token price set?**\* The opening price comes from the ratio of your first liquidity add. Add 100 U and 100 tokens, and the token lists at 1 U. Add 100 U and 10000 tokens, and it lists at 0.01 U, and so on.

* Add 100 USDT + 100 tokens: opening price = 1 USDT per token;
* Add 100 USDT + 10000 tokens: opening price = 0.01 USDT per token.
* Price only moves with buying and selling. When buying outweighs selling, the price rises, and the other way around when it doesn't. In short, more buying pushes the price up; more selling pushes it down.

### 25. **Can the price be fixed?**\* A stable pool keeps the price moving inside a narrow range, which makes it relatively stable.

* [Create a CLMM stable pool on Solana](../solana/liquidity-management/add-stablecoin-clmm-liquidity.md)
* [Create liquidity on Solana with Meteora DLMM](../solana/liquidity-management/create-meteora-dlmm-liquidity.md)
* [Create a Cetus stable pool on Sui](../sui/create-a-cetus-stable-pool-on-sui.md)

### 26. **I heard creating a pool on Solana needs a market ID. Is that true?**\* Not exactly. On Solana the platform offers six pool types: AMM, AMM V4, CPMM, CLMM, PumpSwap, and DLMM stable pools. Of those, only AMM needs a market ID (you create the ID first, and it costs money). If you don't want that cost, pick another type. See the guides below:

* [Create liquidity on Solana with Raydium AMM](../solana/liquidity-management/create-raydium-amm-liquidity.md)
* [Create liquidity on Solana with Raydium CPMM](../solana/liquidity-management/create-raydium-cpmm-liquidity.md)
* [Add stable-pool (CLMM) liquidity on Solana](../solana/liquidity-management/add-stablecoin-clmm-liquidity.md)
* [Create liquidity and buy on Solana with PumpSwap](../solana/liquidity-management/create-pumpswap-liquidity-and-buy.md)
* [Create liquidity on Solana with Meteora DLMM](../solana/liquidity-management/create-meteora-dlmm-liquidity.md)

### 27. **So what is a market ID?**\* An Openbook Market ID is a unique ID that lets your token trade on DeFi platforms. Trading platforms use it to find your liquidity, so one ID maps to one trading pair (USDT/SOL, for example). It is a legacy product and not required.

* [Create a market ID tool](https://sol.gtokentool.com/zh-CN/liquidityManagement/createMarket), [create a market ID guide](https://docs.gtokentool.com/solana/liquidity-management/openbook-marketplace-id-creation).

### 28. **I created a pool, but trading still says liquidity is insufficient. Why?**\* Usually there are two reasons:

* The DEX doesn't support that liquidity (the OKX wallet's DEX aggregator skips some pools);
* The trade is larger than the tokens in the pool, so add liquidity or lower the trade size.

### 29. My pool is a BNB pair. Can people buy with USDT?

* No problem. The pool swaps USDT into BNB automatically and keeps it there, so don't worry, trades go through either way.
