---
description: Adding and removing liquidity on Raydium's standard/CPMM interfaces, with a comparison to GTokenTool CreatePool.
---

# Raydium V3: add and remove liquidity

**[Open the tool](https://sol.gtokentool.com/en/liquidityManagement/CreatePool)** <!-- tool-cta -->

In community docs, "Raydium V3" usually refers to the route that uses **standard pools (CPMM and similar), with no OpenBook market to set up yourself and lower fees**. Button labels follow Raydium's current UI; on GTokenTool the equivalent is the **CPMM** option in CreatePool (along with CLMM and others).

## Video tutorial

{% embed url="https://youtu.be/AEkgk44asBI" %}

## Before you start

1. A Solana wallet. Handle your token's freeze and mint authorities the way Raydium requires; revoking the freeze authority is the usual step.
2. Budget for the pool creation fee (the official CPMM fee is typically around **0.2 SOL**) and network fees. GTokenTool charges a separate platform fee of **0.08 SOL per pool**.
3. Keep in mind that some third-party sniper and dashboard tools only partly support CPMM/CLMM.

## Steps

### Recommended: GTokenTool

1. Open [https://sol.gtokentool.com/en/liquidityManagement/CreatePool](https://sol.gtokentool.com/en/liquidityManagement/CreatePool).
2. Choose **CPMM** (standard constant product) or **CLMM**.
3. Enter the token pair and the amounts or price, then sign. See the [Raydium CPMM guide](../liquidity-management/create-raydium-cpmm-liquidity.md) and the [CLMM guide](../liquidity-management/add-stablecoin-clmm-liquidity.md).

### Create a pool on the official interface (optional)

1. Open [https://raydium.io/liquidity-pools/](https://raydium.io/liquidity-pools/) (or the liquidity entry in the site navigation) and connect your wallet. You can switch the language from the settings in the top-right corner:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-settings-language.png" alt=""><figcaption><p>Settings, with Language set to English</p></figcaption></figure>

2. Choose create, then standard AMM / CPMM. For concentrated liquidity pick CLMM, which has a more involved flow.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-pools-page.png" alt=""><figcaption><p>Liquidity Pools, with Create in the top right</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-create-pool-type.png" alt=""><figcaption><p>Pick Standard AMM under Pool type</p></figcaption></figure>

3. Enter the token amount, quote amount, start time, and initial price, then initialize and confirm in your wallet.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-initial-liquidity.png" alt=""><figcaption><p>Enter the base token amount and the quote token amount</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time.png" alt=""><figcaption><p>Switch Start time to Custom to set a launch time</p></figcaption></figure>

For the start time, Raydium usually shows UTC alongside your local time zone:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time-calendar.png" alt=""><figcaption><p>The calendar sets the date and the time field is in UTC</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-price-range.png" alt=""><figcaption><p>Set Price Range, with the ± 10% preset selected</p></figcaption></figure>

4. Save the pool details from the success message.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-deposit-amount.png" alt=""><figcaption><p>Add Deposit Amount, with the total and the deposit ratio</p></figcaption></figure>

### Remove liquidity

* Official: find the standard pool under Portfolio / your positions and remove by percentage.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-portfolio-positions.png" alt=""><figcaption><p>My Portfolio, with the positions under Liquidity</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (325).png" alt=""><figcaption></figcaption></figure>

* Or use GTokenTool's [remove liquidity](https://sol.gtokentool.com/en/liquidityManagement/remove) tool.

If you set a future start time, your position may not appear until trading opens.

## FAQ

### Q: What does V3/CPMM do better than the old V2?

**A:** You usually don't need to build a Market ID by hand, pool creation costs less, and Token-2022 support is better. The downside is that some older tooling may not be adapted yet.

### Q: What if I didn't revoke the freeze authority?

**A:** Revoke it in [Token management](https://sol.gtokentool.com/en/Token/management) and try again. If it still fails, clear your cache or switch networks and retry.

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
