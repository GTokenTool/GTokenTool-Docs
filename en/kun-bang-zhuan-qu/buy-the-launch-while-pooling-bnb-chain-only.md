---
description: Create a PancakeSwap V2 liquidity pool and make the first buys from multiple wallets at once, with pool creation and buys packed into the same block.
---

# Create a pool and snipe-buy (BNB only)

**[Open the tool](https://www.gtokentool.com/en/createLiquidityAndBuy?chainId=56)** <!-- tool-cta -->

A freshly issued token has no price because there is no pair yet. Price only exists inside a liquidity pool. **Create pool + snipe-buy** batches "create the V2 liquidity pool" and "first buys from several wallets" into one bundle, so pool creation and each wallet's buy land in the same block as far as possible, shrinking the window bots use to jump the queue.

The whole flow **doesn't need a browser wallet**: pool creation and the platform fee are sent by the private key of the creating wallet you enter, and the buying wallets are added by importing a private key or generating one. Private keys are signed locally only.

## Before you start

1. A computer or a phone.
2. A BSC wallet ([MetaMask setup guide](../fu-zhu-xin-xi/install-metamask.md)).
3. The creating wallet's private key: it creates the pool and pays the platform fee and gas.
4. The addresses and deposit amounts for TokenA (quote token) and TokenB (project token).
5. The private keys of the wallets joining the first buy, and the buy amount for each.
6. Platform service fee of 0.005 BNB per address, paid by the creating wallet; leave about 0.001 BNB of gas in each buying wallet.

## Steps

### 1. Open the page and confirm the network

Go to [https://www.gtokentool.com/createLiquidityAndBuy?chainId=56](https://www.gtokentool.com/createLiquidityAndBuy?chainId=56) and check that the network in the top right is **BNB Chain**.

The page needs no wallet connection; the creating wallet comes from the private key you enter in step 2.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-page.png" alt=""><figcaption><p>Create Pool + Snipe Buy: BNB Chain in the top right, with the private key and Liquidity settings cards</p></figcaption></figure>

### 2. Enter the creating wallet's private key

Enter the private key under Create-liquidity wallet private key (64 hex characters, with or without 0x).

Below it, the page shows the **wallet address** and **BNB balance** for that key. Pool creation, the platform fee, and the creating wallet's own buy gas all come out of this balance, so it needs to cover everything.

{% hint style="danger" %}
Use a fresh wallet for pool creation, not one holding long-term assets. Private keys are signed locally only and are never uploaded or written to disk.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-liqbuy-creator-key.png" alt=""><figcaption><p>The private key entered; the card shows its Address and Balance 1.2 BNB</p></figcaption></figure>

### 3. Fill in the liquidity parameters

* **TokenA**: the quote token, WBNB by default; pick a common token from the dropdown or paste an ERC-20 contract address.
* **TokenA amount**: how much of the quote token goes into the pool.
* **TokenB address**: the contract address of the token you issued.
* **TokenB amount**: how many project tokens go into the pool.

The two amounts set the opening price: `TokenA amount ÷ TokenB amount` is the starting price. Once both are filled in, the page shows the ticker, decimals, and wallet balance.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-liquidity-params.png" alt=""><figcaption><p>TokenA, TokenA amount, TokenB address, and TokenB amount; the page reads back "Cake · 18 decimals" with the wallet balances</p></figcaption></figure>

### 4. Set the trading switch (optional)

If the TokenB contract has a no-argument method that enables trading, such as `openTrading`, tick Trading switch and enter the method name. The page calls it after creating the pool, so you don't have to go and turn trading on by hand.

If you're not sure whether TokenB has such a method, leave it unticked.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-trading-switch.png" alt=""><figcaption><p>Trading switch ticked, with the no-argument method name openTrading entered</p></figcaption></figure>

### 5. Import or generate buying wallets

Under Buy settings · Toolbox, click Generate wallet or Import wallet:

* enter each wallet's buy amount directly in the Buy amount column; every row needs one;
* if the amounts are the same, use Uniform buy amount + Apply to all;
* leave about 0.001 BNB per wallet for gas;
* the platform service fee and pool creation are paid by the creating wallet above; the wallets in the table only cover their own buy and gas.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-buy-wallets.png" alt=""><figcaption><p>Three generated wallets with a Buy amount (BNB) in each row, and Service fee total 0.015 BNB</p></figcaption></figure>

### 6. Click "Confirm"

Check Total service fee (0.005 BNB per address) and the combined buy amount, then click Confirm.

The page simulates the whole bundle first and stops if any transaction fails, without spending anything. If the simulation passes, it signs locally and submits:

1. the platform service fee;
2. approve TokenB (if needed);
3. create the V2 liquidity pool;
4. the first buy from each wallet.

On success, Status shows **On-chain**, and the page lists every transaction in the bundle (6 for 3 wallets, for example); click Block explorer next to a hash to check it.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-on-chain.png" alt=""><figcaption><p>Status: Confirmed — all 7 transactions in this bundle are on chain, from the platform fee to each wallet's buy</p></figcaption></figure>

## Results and notes

* Pool creation and each wallet's first buy land in the same block as far as possible, which gets you an earlier entry. This narrows the time gap; it doesn't guarantee the lowest price.
* The platform service fee is 0.005 BNB per address, paid by the creating wallet; keep extra gas in every buying wallet.
* The whole bundle is simulated before pool creation. If any transaction fails it stops without spending anything, and only submits once the simulation passes.
* Private keys are signed locally only and never sent to a server. Use fresh wallets and rotate them once you're done.
* The page supports BNB Chain mainnet and testnet, but the testnet has no real same-block bundling service; for a live launch, go by mainnet.

## FAQ

### Q: Why does create pool + snipe-buy fail?

**A:** Usually the creating wallet doesn't have enough BNB to cover the platform fee, pool creation, and gas, or one of the buying wallets is short on BNB. The page tells you which transaction failed; simulation never spends anything.

### Q: How is the service fee calculated?

**A:** 0.005 BNB per address, paid by the creating wallet; pool creation gas and each buying wallet's own gas are on top. Up to 46 wallets are supported.

### Q: Is there a required ratio between the deposit amounts?

**A:** No hard requirement. TokenA amount ÷ TokenB amount is the opening price, so match it to your tokenomics and the launch price you expect.

### Q: Do I have to fill in the trading switch?

**A:** Only if TokenB has a no-argument method that enables trading. Leave it empty otherwise; it doesn't affect pool creation or the buys.

### Q: Does this page support testnet?

**A:** It supports BNB Chain mainnet and testnet, but go by mainnet for a real launch. The testnet has no real same-block bundling service, so behavior can differ.

### Q: Are private keys safe?

**A:** Private keys are signed locally and never sent to a server. Use dedicated fresh wallets and rotate them once the pool is created.

## Connect with GTokenTool

* **Telegram community:** [Join the official group](https://t.me/gtokentool)
* **Twitter (X):** [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs:** [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code:** [Visit the GitHub repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video tutorials:** [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool may change, update, or withdraw this notice at any time at its sole discretion and for any reason, without prior notice.
>
> The information above is for reference only. GTokenTool does not recommend or guarantee any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries substantial risk. **Invest with caution.**
