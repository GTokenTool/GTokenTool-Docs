---
description: Sell FOUR.MEME bonding-curve tokens held across several addresses at once. Each address sets its own sell amount and everything goes into the same block, so one large sell does not crush the price.
---

# Sell all Four.meme tokens from many wallets

**[Open the tool](https://www.gtokentool.com/en/FourSell?chainId=56)** <!-- tool-cta -->

**GTokenTool sell-all** puts sells from several wallets into one bundle: you enter a sell amount per wallet, and the approvals, sells, and service fee are submitted together so they land in the same block whenever possible. This page uses FOUR.MEME bonding-curve tokens as the example. If your token has already graduated to PancakeSwap, switch to [Sell all PancakeSwap V2 tokens](pancakeswap-v2-sell-all.md) or [Sell all PancakeSwap V3 tokens](pancakeswap-v3-sell-all.md).

## Before you start

1. A computer or a phone.
2. A BSC wallet ([MetaMask installation guide](../fu-zhu-xin-xi/install-metamask.md)).
3. The address of the FOUR.MEME token you want to sell, with the token still trading on the bonding curve.
4. The private keys of the wallets holding the token, plus BNB for gas in each one.

## Steps

### 1. Open the page and check the network

Go to `https://www.gtokentool.com/FourSell?chainId=56` and check that the network in the top-right corner is **BNB Chain**.

You do not **connect a wallet** on this page. You add the wallets by importing private keys or generating them, and the keys stay on your machine.

<figure><img src="../.gitbook/assets/en-bz-sell-all-empty.png" alt=""><figcaption><p>Sell All page: BNB Chain in the top right, with Token address, Slippage, and the DEX buttons</p></figcaption></figure>

### 2. Enter the token address and select FOUR.MEME

Paste the token contract address into **Token address**. Once the contract loads, the page shows the **token name, ticker, and decimals** so you can confirm it is the token you meant to sell.

Then click **FOUR.MEME** under **DEX**. The page checks whether the token has a bonding-curve pool on FOUR.MEME that is still trading. The route is usable only when you see "Pool found for this token on FOUR.MEME".

If it says "This token has graduated from FOUR.MEME", the bonding curve is closed; pick **SWAP(V2)** or **SWAP(V3)** instead.

<figure><img src="../.gitbook/assets/en-bz-four-sell-01.png" alt=""><figcaption><p>Token address entered with its name, symbol, and decimals; DEX set to FOUR.MEME and the page reads "Pool found on FOUR.MEME"</p></figcaption></figure>

### 3. Set slippage

**Slippage** defaults to 10% and sets the floor each wallet will accept: the page discounts the quote and uses the result as the minimum fill. Anything below it will not go through.

Meme prices move fast, so too little slippage fails often. Do not push it close to 100% to force a fill either, or you may end up trading at a bad price.

### 4. Import or generate wallets

Click **Generate wallets** or **Import wallets** to open the wallet manager.

* **Generate wallets**: set the count and click **Generate**. The new wallets are encrypted and kept in your browser. Export the private keys and back them up immediately; clearing the cache, switching devices, or reinstalling the browser makes them unrecoverable.
* **Import wallets**: paste one private key per line into the **Import private keys** box.

Close the dialog when you are done and the wallets appear in the table below. Keep a little BNB in every wallet for gas, at least 0.001 BNB.

<figure><img src="../.gitbook/assets/en-bz-four-sell-02.png" alt=""><figcaption><p>Wallet manager (import / generate / export): paste private keys one per line, or generate new wallets</p></figcaption></figure>

### 5. Enter a sell amount for each row

In the **Sell amount (ticker)** column, enter the amount each wallet should sell.

* For the same amount everywhere, type it under **Uniform sell amount** and click **Apply to all**.
* To empty a wallet, click **Max** on its row and the page fills in its current token balance.
* Every row needs a value; if you skip one, the page names the wallet you left blank.

**Total sell** above the table adds up every wallet's amount, so check that the total is right.

<figure><img src="../.gitbook/assets/en-bz-four-sell-03.png" alt=""><figcaption><p>Three wallets with their own Sell amount (ORCLB) rows; the Sell total (ORCLB) line adds them up</p></figcaption></figure>

### 6. Click **Sell all**

After you click **Sell all**, the page runs these in order:

1. **Get quotes**: read the current quote for each wallet's sell amount and use it as the floor.
2. **Fetch nonces**: read the next nonce for every wallet.
3. **Simulate the batch**: run a simulation first; if any transaction fails, it stops and nothing is spent.
4. **Sign locally**: sign every transaction on your machine.
5. **Submit the bundle and wait for inclusion**: hand the batch to the bundler and wait for a block.

On success, **Status** changes to **On-chain** and the page lists every transaction in the bundle: each wallet's approval and sell, plus the service fee paid by wallet 1. Click **Block explorer** next to any hash to look it up.

<figure><img src="../.gitbook/assets/en-bz-four-sell-04.png" alt=""><figcaption><p>Status: Confirmed — "All 7 transactions in this bundle are on chain", each with a Block explorer link</p></figcaption></figure>

## Results and notes

* Selling from many addresses in one block softens the price impact of a single large sell. It only softens it; you are not guaranteed the top price.
* The service fee is 0.008 BNB per address for 10 or fewer; above 10 it is 0.005 BNB per address for all of them, paid by wallet 1. Leave about 0.001 BNB of gas in each wallet.
* A failed simulation sends nothing on-chain and charges no service fee. Fix the balance, approval, or quote issue the page points out first.
* Bonding-curve FOUR tokens belong on the FOUR page. Once a token graduates to PancakeSwap V2 or V3, use the matching V2 or V3 sell-all page.
* Private keys sign locally only. Use dedicated fresh wallets and retire them after selling.

## FAQ

### Q: Do I need to connect a wallet first?

**A:** No. Sell-all runs on imported private keys, or wallets generated on your machine, and never asks for a browser wallet connection.

### Q: Why is there an approval transaction in the results?

**A:** If a wallet has not approved the token to the sell contract, the page sends an approval first and then the sell. Both show up in the results; that is the normal flow.

### Q: How is the service fee calculated?

**A:** 0.008 BNB per address for 10 or fewer addresses; above 10 it is 0.005 BNB per address for all of them, paid by wallet 1. Each wallet also needs about 0.001 BNB for its own gas.

### Q: Are private keys safe?

**A:** Keys sign in your browser only and are never uploaded. Still, use dedicated fresh wallets, retire them after selling, and stay away from any wallet that holds long-term assets.

### Q: What if I get "could not read the quote"?

**A:** First check the DEX. FOUR tokens still on the bonding curve need **FOUR.MEME**; graduated tokens need **SWAP(V2)/(V3)**. If the DEX is right, the pool is probably too thin or the node cannot read it right now; try again later.

### Q: How many wallets can I use?

**A:** Up to 46. More wallets means more transactions per bundle, so run a small batch first.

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
