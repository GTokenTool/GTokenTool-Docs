---
description: Creating and withdrawing DLMM / DAMM liquidity on Meteora's own app or in GTokenTool.
---

# Meteora Swap: create and remove a pool

**[Open the tool](https://sol.gtokentool.com/en/liquidityManagement/CreatePool)** <!-- tool-cta -->

Meteora provides liquidity infrastructure on Solana, including dynamic pools and DLMM. Once your pool exists, aggregators such as Jupiter may route trades through your token; whether they show it depends on Jupiter's rules and on the quality of the pool.

## Before you start

1. A Solana wallet with enough of your token and of the quote token (SOL/USDC and so on).
2. If you want aggregators to pick the pool up more easily, you need to meet their requirements on liquidity depth and so on; check Jupiter's docs.
3. You can also go straight to GTokenTool CreatePool and choose **DLMM** or **DAMM V2**.

## Steps

### Recommended: GTokenTool

Open [https://sol.gtokentool.com/en/liquidityManagement/CreatePool](https://sol.gtokentool.com/en/liquidityManagement/CreatePool), choose **DLMM** or **DAMM V2**, and fill in the form as described in the matching tutorial. Platform fee: **0.08 SOL per pool**.

### Official app (optional)

1. Open the Meteora app at [https://app.meteora.ag](https://app.meteora.ag) (follow the site navigation for the pool types). Find Create Pool:

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pools-page.png" alt=""><figcaption><p>Create in the Meteora top navigation, next to Discover and Exchange</p></figcaption></figure>

2. Choose Create Pool and pick the pool type that fits your project: volatile, stable, and so on. Some meme presets lock liquidity permanently, so read the description carefully.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-choose-pool-type.png" alt=""><figcaption><p>Pick DLMM or DAMM V2, then Standard Pool</p></figcaption></figure>

3. Select Base (your token) and Quote (SOL/USDC and so on), then enter the initial amounts, which set the price.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-create-pool-form.png" alt=""><figcaption><p>Base Token, Quote Token, and the initial amounts on the DAMM v2 Standard Pool form</p></figcaption></figure>

4. Confirm in your wallet and you land on the pool page, where you can manage it with Deposit, Withdraw, and Swap.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pool-page.png" alt=""><figcaption><p>The pool page with the Create Position and Swap tabs</p></figcaption></figure>

### Remove the pool

Choose **Withdraw** on the official pool page, or use GTokenTool's [remove liquidity](https://sol.gtokentool.com/en/liquidityManagement/remove) tool. For DAMM V2 and similar, make sure you select the right pool type.

## FAQ

### Q: Do I really need $500 of liquidity?

**A:** That was a rule of thumb from older docs for getting onto Jupiter more easily, not an on-chain requirement for creating a pool. Go by Jupiter's current listing and routing requirements.

## Connect with GTokenTool

* **Telegram community**: [join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [follow us for updates](https://x.com/gtokentool)
* **Docs**: [read the GitBook docs](https://docs.gtokentool.com/)
* **Open source**: [visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
