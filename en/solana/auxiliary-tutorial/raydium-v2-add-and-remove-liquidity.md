---
description: Creating and removing liquidity on Raydium's legacy (V2 / AMM) interface, with GTokenTool CreatePool as the recommended route.
---

# Raydium V2: add and remove liquidity

**[Open the tool](https://sol.gtokentool.com/en/Token/management)** <!-- tool-cta -->

This page walks through creating and removing a pool on **Raydium's legacy liquidity interface** (usually called V2 / standard AMM, which relies on an OpenBook market). If you mostly use GTokenTool, go straight to the platform's pool creation page; fees and steps follow the live site.

## Before you start

1. A Solana wallet such as Phantom, on mainnet.
2. Your token usually needs its **freeze authority revoked** first, otherwise the official pool creation may return `freeze authority enabled`. You can do that in [Token management](https://sol.gtokentool.com/en/Token/management).
3. The official legacy V2 route usually needs an **OpenBook Market ID** first. On GTokenTool, use [CreatePool](https://sol.gtokentool.com/en/liquidityManagement/CreatePool) with **AMM V4** instead; the flow creates the market for you, so there is no separate create/query market ID page to deal with.
4. Budget for the official pool creation fee, market rent, and network fees. The amounts depend on Raydium/OpenBook settings, so go by what each page shows.

## Steps

### Recommended: create the pool in GTokenTool

Open [https://sol.gtokentool.com/en/liquidityManagement/CreatePool](https://sol.gtokentool.com/en/liquidityManagement/CreatePool), choose **AMM V4** (or CPMM and so on), and follow the matching tutorial under [Liquidity management](../liquidity-management/README.md). The platform fee is **0.08 SOL per pool**.

### Create a pool on the official V2 interface (optional)

1. With the Market ID ready, open Raydium's liquidity page. The official domain and entry points change from time to time, so follow the current navigation on [raydium.io](https://raydium.io); older docs often mention `v2.raydium.io/pools`. If you didn't save the Market ID, search the creation transaction hash in a Solana explorer and look for it in the transaction details:

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-market-id-explorer.png" alt=""><figcaption><p>The Market ID on Solana Explorer, with OpenBook Dex as the assigned program</p></figcaption></figure>

2. Connect your wallet, create a pool, then enter the OpenBook market ID.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pools-connect.png" alt=""><figcaption><p>Liquidity Pools, with Connect Wallet and Create in the header</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-create-pool-type.png" alt=""><figcaption><p>Pick Legacy AMM v4 under Create pool</p></figcaption></figure>

3. Set the amounts on both sides and the start time, then confirm the initialization. You normally approve **several** transactions in your wallet; miss one and the setup fails.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-amm-amounts.png" alt=""><figcaption><p>Enter the base and quote amounts, the initial price and the start time</p></figcaption></figure>

4. Save the AMM / pool ID. If the start time hasn't arrived, your position may not show up in the interface yet.

### Remove liquidity on the official interface

1. Find your position under Liquidity / Portfolio on Raydium.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-portfolio-positions.png" alt=""><figcaption><p>My Portfolio, where your positions are listed under the Liquidity tab</p></figcaption></figure>

2. Choose remove, enter the LP amount or percentage (MAX takes all), and confirm in your wallet.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pool-position.png" alt=""><figcaption><p>A standard pool page, with the My Position card on the right</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-remove-liquidity.png" alt=""><figcaption><p>Set the percentage on the Remove Liquidity tab</p></figcaption></figure>

You can also use GTokenTool's [remove liquidity](https://sol.gtokentool.com/en/liquidityManagement/remove) tool (service fee **0.005 SOL**).

## Results and notes

* The official UI stalls now and then. If it hangs for a long time, refresh the page, switch nodes, or use GTokenTool instead.
* On Solana, "locking a pool" usually means [burning the LP tokens](../liquidity-management/burn-liquidity-on-solana.md) or [creating a lock](../lock/create-a-lock.md), rather than using a centralized locking platform.

## FAQ

### Q: I get "base token freeze authority enabled"?

**A:** Revoke the freeze authority first, then create the pool.

### Q: I get "base lot size is zero"?

**A:** The quote side balance is too low, or the amount is too small. Increase the quote token amount.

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
