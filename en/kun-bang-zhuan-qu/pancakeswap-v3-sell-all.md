---
description: Sell tokens held across several addresses out of a PancakeSwap V3 concentrated pool at once. Each address sets its own sell amount and everything goes into the same block, so one large sell does not crush the price.
---

# Sell all PancakeSwap V3 tokens from many wallets

**[Open the tool](https://www.gtokentool.com/en/FourSell?chainId=56)** <!-- tool-cta -->

**GTokenTool sell-all** works with PancakeSwap V3 concentrated liquidity pools: import several wallets, enter a sell amount for each one, and the approvals, sells, and service fee are submitted together so they land in the same block whenever possible.

What sets V3 apart from V2 is that **one pair can exist at several fee tiers** (0.01%, 0.05%, 0.25%, 1%), so pick the tier that matches the actual pool or the quote will not load. Tokens still on the FOUR.MEME bonding curve belong on [Sell all Four.meme tokens](four-sell-all.md); for a V2 standard pool, use [Sell all PancakeSwap V2 tokens](pancakeswap-v2-sell-all.md).

## Before you start

1. A computer or a phone.
2. A BSC wallet ([MetaMask installation guide](../fu-zhu-xin-xi/install-metamask.md)).
3. The address of the token you want to sell, its quote token, and the fee tier of the V3 pool it trades in.
4. The private keys of the wallets holding the token, plus BNB for gas in each one.

## Steps

### 1. Open the page and check the network

Go to `https://www.gtokentool.com/FourSell?chainId=56` and check that the network in the top-right corner is **BNB Chain**. There is no wallet connection on this page.

<figure><img src="../.gitbook/assets/en-bz-sell-all-empty.png" alt=""><figcaption><p>Sell All page: BNB Chain in the top right, with Token address, Slippage, and the DEX buttons</p></figcaption></figure>

### 2. Enter the token address and select SWAP(V3)

Paste the token contract address and check the token name, ticker, and decimals; then click **SWAP(V3)** under **DEX**.

<figure><img src="../.gitbook/assets/en-bz-v3-sell-01.png" alt=""><figcaption><p>DEX set to SWAP(V3) with Quote token and Fee Tier 0.25%, and the page reads "Pool found on SWAP(V3)"</p></figcaption></figure>

### 3. Pick the quote token

**Quote token** defaults to WBNB. You can pick a common token from the dropdown or paste a quote token address.

It has to match the pool the token actually trades in on V3; if it does not, the page reports that it cannot read a quote.

### 4. Choose the fee tier

Under **Fee tier**, pick the pool's tier: **0.01% / 0.05% / 0.25% / 1%**.

The same pair can have pools at several tiers, but the liquidity usually sits in one of them. The wrong tier means no quote; the route is usable once you see "Pool found for this token on SWAP(V3)".

If you are not sure which tier it is, check the pool's fee on the token's PancakeSwap page.

### 5. Set slippage

**Slippage** defaults to 10% and discounts the quote for each wallet's actual sell amount to set the floor. Concentrated pools can reprice faster, so widen it a little on a thin pool, but do not push it to extreme values to force a fill.

### 6. Import or generate wallets

Click **Generate wallets** or **Import wallets**:

* **Generate wallets**: set the count and click **Generate**. The wallets are encrypted and kept on your machine, so export the private keys right after generating.
* **Import wallets**: one private key per line.

Keep at least 0.001 BNB in every wallet for gas.

<figure><img src="../.gitbook/assets/en-bz-v3-sell-02.png" alt=""><figcaption><p>Wallet manager (import / generate / export): paste private keys one per line, or generate new wallets</p></figcaption></figure>

### 7. Enter a sell amount for each row

In the **Sell amount (ticker)** column, enter an amount for each wallet. For the same amount everywhere, use **Apply to all**; to empty a wallet, click **Max** on its row. Every row needs a value.

<figure><img src="../.gitbook/assets/en-bz-v3-sell-03.png" alt=""><figcaption><p>Three wallets with their own Sell amount (Cake) rows; the Sell total (Cake) line adds them up</p></figcaption></figure>

### 8. Click **Sell all**

After you click, the page runs **get quotes → fetch nonces → simulate the batch → sign locally → submit the bundle → wait for inclusion**. If a simulation fails, it stops before signing and spends nothing.

On success, **Status** shows **On-chain** and the page lists each wallet's approval and sell plus the service fee paid by wallet 1.

<figure><img src="../.gitbook/assets/en-bz-v3-sell-04.png" alt=""><figcaption><p>Status: Confirmed — "All 7 transactions in this bundle are on chain", each with a Block explorer link</p></figcaption></figure>

## Results and notes

* Selling from many addresses in one block softens the price impact of a single large sell; it does not guarantee the top price.
* The service fee is 0.008 BNB per address for 10 or fewer; above 10 it is 0.005 BNB per address for all of them, paid by wallet 1. Leave about 0.001 BNB of gas in each wallet.
* On V3 you have to pick the right fee tier (0.01% / 0.05% / 0.25% / 1%); the wrong one means no quote.
* A failed simulation sends nothing on-chain and charges no service fee. Widen slippage a little for a thin pool, but never push it to extreme values to force a fill.
* Private keys sign locally only. Use dedicated fresh wallets and retire them after selling.

## FAQ

### Q: How do I find the fee tier?

**A:** Open the token's pool page on PancakeSwap and look at its fee (0.01%, 0.05%, 0.25%, or 1%), then select that same tier here. The wrong tier usually shows up as "could not read the quote".

### Q: V3 or V2?

**A:** It depends on where the token's liquidity sits. V3 is a concentrated pool split by fee tier; V2 is a standard pool with a fixed fee. Pick the wrong DEX and the quote cannot be read.

### Q: Why is there an approval transaction?

**A:** If a wallet has not approved the token to the V3 router, the page approves it first and then sells. Both show up in the results list.

### Q: How is the service fee calculated?

**A:** 0.008 BNB per address for 10 or fewer addresses; above 10 it is 0.005 BNB per address for all of them, paid by wallet 1. Leave about 0.001 BNB of gas in each wallet as well.

### Q: Are private keys safe?

**A:** Keys sign locally only and are never uploaded. Use dedicated fresh wallets and retire them after selling.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
