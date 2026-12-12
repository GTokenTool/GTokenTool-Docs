---
description: Sell tokens held across several addresses out of a PancakeSwap V2 pool at once. Each address sets its own sell amount and everything goes into the same block, so one large sell does not crush the price.
---

# Sell all PancakeSwap V2 tokens from many wallets

**[Open the tool](https://www.gtokentool.com/en/FourSell?chainId=56)** <!-- tool-cta -->

**GTokenTool sell-all** works with PancakeSwap V2 liquidity pools: import several wallets, enter a sell amount for each one, and the approvals, sells, and service fee are submitted together so they land in the same block whenever possible.

It suits tokens that have graduated to PancakeSwap V2, or that already trade in a V2 pool. Tokens still on the FOUR.MEME bonding curve belong on [Sell all Four.meme tokens](four-sell-all.md); for a PancakeSwap V3 concentrated pool, use [Sell all PancakeSwap V3 tokens](pancakeswap-v3-sell-all.md).

## Before you start

1. A computer or a phone.
2. A BSC wallet ([MetaMask installation guide](../fu-zhu-xin-xi/install-metamask.md)).
3. The address of the token you want to sell, plus the quote token it pairs with on PancakeSwap V2, usually WBNB or USDT.
4. The private keys of the wallets holding the token, plus BNB for gas in each one.

## Steps

### 1. Open the page and check the network

Go to `https://www.gtokentool.com/FourSell?chainId=56` and check that the network in the top-right corner is **BNB Chain**.

There is no wallet connection on this page. You add the wallets by importing private keys or generating them.

<figure><img src="../.gitbook/assets/en-bz-sell-all-empty.png" alt=""><figcaption><p>Sell All page: BNB Chain in the top right, with Token address, Slippage, and the DEX buttons</p></figcaption></figure>

### 2. Enter the token address and select SWAP(V2)

Paste the token contract address, check that the token name, ticker, and decimals below it are right, then click **SWAP(V2)** under **DEX**.

<figure><img src="../.gitbook/assets/en-bz-v2-sell-01.png" alt=""><figcaption><p>DEX set to SWAP(V2) with the Quote token filled in, and the page reads "Pool found on SWAP(V2)"</p></figcaption></figure>

### 3. Pick the quote token

**Quote token** defaults to WBNB. You can pick a common token from the dropdown or paste a quote token contract address.

The wrong quote token means the pool cannot be read and the page reports "could not read the quote". Check which token it actually pairs with on PancakeSwap V2 (WBNB, USDT, BUSD, and so on) and switch to that one. The route is usable once you see "Pool found for this token on SWAP(V2)".

### 4. Set slippage

**Slippage** defaults to 10% and discounts the quote for each wallet's actual sell amount to set the floor. Too little slippage fails often; too much can fill at a poor price.

### 5. Import or generate wallets

Click **Generate wallets** or **Import wallets** to open the wallet manager:

* **Generate wallets**: set the count and click **Generate**. The wallets are encrypted and kept in your browser, so export the private keys and back them up right away.
* **Import wallets**: paste one private key per line.

Keep at least 0.001 BNB in every wallet for gas.

<figure><img src="../.gitbook/assets/en-bz-v2-sell-02.png" alt=""><figcaption><p>Wallet manager (import / generate / export): paste private keys one per line, or generate new wallets</p></figcaption></figure>

### 6. Enter a sell amount for each row

In the **Sell amount (ticker)** column, enter an amount for each wallet:

* For the same amount everywhere, type it under **Uniform sell amount** and click **Apply to all**.
* To empty a wallet, click **Max** on its row.
* Every row needs a value; the page names any wallet you leave blank.

<figure><img src="../.gitbook/assets/en-bz-v2-sell-03.png" alt=""><figcaption><p>Three wallets with their own Sell amount (Cake) rows; the Sell total (Cake) line adds them up</p></figcaption></figure>

### 7. Click **Sell all**

After you click, the page runs **get quotes → fetch nonces → simulate the batch → sign locally → submit the bundle → wait for inclusion**. If a simulation fails, it stops before signing and spends nothing.

On success, **Status** shows **On-chain** and the page lists each wallet's approval and sell plus the service fee paid by wallet 1. Click **Block explorer** next to a hash to look it up.

<figure><img src="../.gitbook/assets/en-bz-v2-sell-04.png" alt=""><figcaption><p>Status: Confirmed — "All 7 transactions in this bundle are on chain", each with a Block explorer link</p></figcaption></figure>

## Results and notes

* Selling from many addresses in one block softens the price impact of a single large sell; it does not guarantee the top price.
* The service fee is 0.008 BNB per address for 10 or fewer; above 10 it is 0.005 BNB per address for all of them, paid by wallet 1. Leave about 0.001 BNB of gas in each wallet.
* The quote token has to match the token's V2 pool or the page cannot read a quote. V2 is a standard pool with a fixed fee.
* A failed simulation sends nothing on-chain and charges no service fee. Fix the balance, approval, or quote issue first.
* Private keys sign locally only. Use dedicated fresh wallets and retire them after selling.

## FAQ

### Q: V2 or V3?

**A:** It depends on where the token's liquidity sits. PancakeSwap V2 is a standard pool with a fixed fee; V3 is a concentrated pool split by fee tier. Pick the wrong DEX and the quote cannot be read.

### Q: What goes in the quote token field?

**A:** The other token in the V2 pool pair. Most often WBNB, sometimes USDT or BUSD. If you are unsure, check the pair on the token's PancakeSwap page.

### Q: Why is there an approval transaction?

**A:** If a wallet has not approved the token to the V2 router, the page approves it first and then sells. Both show up in the results list.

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
