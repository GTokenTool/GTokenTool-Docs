---
description: Add or remove V2 liquidity for your token with GTokenTool; if the pool doesn't exist yet, it is created at the ratio you deposit.
---

# Add / remove V2 liquidity

**[Open the tool](https://www.gtokentool.com/en/addliquidity?chainId=56)** <!-- tool-cta -->

GTokenTool's V2 liquidity tool puts pool creation and removal on one page: enter your token address and it loads the quote token and router, then you fill in both amounts and add liquidity. You can also pull the LP from the same page later. If the pool doesn't exist yet, adding liquidity creates the pair at the ratio you deposit.

## Video tutorial

{% embed url="https://youtu.be/eJKsIdWNktY" %}

## Before you start

1. An EVM wallet ([MetaMask setup guide](../fu-zhu-xin-xi/install-metamask.md)), funded with the native coin for the platform fee and gas.
2. The contract address of the token you already created.
3. A quote token: prefer a standard, zero-tax token such as USDT, USDC, or WBNB.
4. The amounts for both sides. A V2 pool prices off the ratio, so the first deposit sets the starting price.
5. The platform fee (check the page for the current figure): 0.01 BNB to add liquidity on BSC. Removing liquidity has no platform fee, only gas.

{% hint style="warning" %}
Tokens with a transfer tax, callback, dividend, or per-address holding limit can make adding liquidity, refunds, or dividend processing fail. Don't use that kind of token as the quote token; if your own token has these mechanics, test with a small amount first.
{% endhint %}

## Steps

### 1. Open the page and connect your wallet

Open: [https://www.gtokentool.com/addliquidity?chainId=56](https://www.gtokentool.com/addliquidity?chainId=56)

Connect your wallet in the top right and make sure the network is the chain you want to pool on. The page has two tabs at the top: Add liquidity and Remove liquidity.

### 2. Enter the token address and read the quote token / router

Paste your ERC-20 token address into Token address and click `Read quote token / router`.

* A standard token created on the platform that has a quote token on record loads both the quote token and the router for you.
* If no quote token is on record, the page asks you to pick the quote token and router yourself.
* An existing pair shows its pair address directly; if there isn't one, it gets created at your ratio when you add liquidity.

<figure><img src="../.gitbook/assets/en-evm-addliquidity-form.png" alt=""><figcaption><p>Adding V2 liquidity: token address, router, both amounts, and the platform fee</p></figcaption></figure>

### 3. Pick the quote token, enter the amounts and slippage

* **Quote token address**: choose a common token from the dropdown, or paste an ERC-20 contract address.
* **Token amount / Quote token amount**: the two amounts you want to deposit. If the pool exists, changing one side recalculates the other from the on-chain reserve ratio.
* **Slippage (%)**: leave it empty or set 0 for no minimum; 1 is a normal setting.

The page shows the current price and the LP you can expect.

### 4. Approve and add liquidity

The first time you pool a given ERC-20 you need to approve it; the native coin side needs no approval and is paid along with the add-liquidity transaction. Once the approval lands, click `Add liquidity` and confirm in your wallet. The LP tokens go to your wallet when it succeeds.

### 5. Remove liquidity (optional)

Switch to the Remove liquidity tab:

1. Enter the LP (pair) address and click `Read pool`; the page reads both tokens, your LP balance, and the amounts you'd get back at your share.
2. Enter the amount of LP to remove; click `All` to take everything.
3. The first removal needs an approval for the LP token; then click `Remove liquidity` and confirm in your wallet.

The router unwraps the native coin side and returns it to you as BNB.

<figure><img src="../.gitbook/assets/en-evm-removeliquidity-form.png" alt=""><figcaption><p>Removing V2 liquidity: read the pool, then take back both sides at the current ratio</p></figcaption></figure>

## Results and notes

* You get LP tokens for the pool, which represent your share; removing liquidity burns them and returns both tokens at the current ratio.
* If the pool doesn't exist, adding liquidity creates the pair, and the first deposit's ratio sets the starting price. Check it once more before you submit.
* The platform fee for adding liquidity on BSC is 0.01 BNB; other chains follow what the page shows, and removal has no platform fee.
* The amounts you get back shift with price and with the pool's fee income, so the value stays roughly the same. Impermanent loss is possible.
* Every step costs gas. For a token with taxes or dividends, confirm the quote token is a standard token first, so adding liquidity doesn't fail or dividend processing doesn't break.

## FAQ

### Q: How many of each token do I need?

**A:** If the pool exists, both sides are matched to the on-chain reserve ratio; a new pool is created at whatever ratio you enter. The page shows the expected amounts, so follow its numbers.

### Q: Can I remove liquidity right after adding it?

**A:** Yes. Removal has no platform fee, only gas. You get both tokens back at the current ratio, so the amounts may differ from what you put in.

### Q: Why USDT, USDC, or WBNB as the quote token?

**A:** They are standard, zero-tax tokens, which makes pooling and later swaps the most reliable. Tokens with a transfer tax, callback, or per-address limit can make adding liquidity, refunds, or dividend processing fail.

### Q: Will my token have a price automatically after I add liquidity?

**A:** Yes. A V2 pool prices off the ratio of the two reserves, so the first deposit sets the opening price. The deeper the pool, the smaller the slippage on trades.

### Q: Is the platform fee the same as gas?

**A:** No. The platform fee is GTokenTool's service fee for adding liquidity; gas is the network fee for packing the transaction. You need both.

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

