---
description: Creating and removing liquidity on Orca's own app or in GTokenTool.
---

# Orca: create and remove liquidity (create a pool)

**[Open the tool](https://sol.gtokentool.com/en/liquidityManagement/CreatePool)** <!-- tool-cta -->

Orca is one of the main DEXs on Solana. You can add liquidity in Orca's own interface, or choose **Orca** in GTokenTool [CreatePool](https://sol.gtokentool.com/en/liquidityManagement/CreatePool).

## Before you start

1. A Solana wallet. Set aside the platform fee (**0.08 SOL per pool** on GTokenTool) plus Orca's account and network fees.
2. Balances of your token and of the quote token, and a grasp of what the stable pool / concentrated liquidity parameters mean.

## Steps

### Recommended: GTokenTool

1. Open [https://sol.gtokentool.com/en/liquidityManagement/CreatePool](https://sol.gtokentool.com/en/liquidityManagement/CreatePool).
2. Choose **Orca**.
3. Enter the initial price and deposit amounts on the page, then sign. See the [Orca pool creation guide](../liquidity-management/create-a-stable-pool-on-orca.md).

### Official interface (optional)

1. Open the liquidity/pool entry on [https://www.orca.so](https://www.orca.so) (older docs often mention `orca.so/create-pool`) and connect your wallet. Enter the token details:

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-pool-types.png" alt=""><figcaption><p>Create Pool, with Splash Pool and Concentrated Pool</p></figcaption></figure>

2. Pick the token pair and pool type, then enter the amount or the price range.

<figure><img src="../../.gitbook/assets/en-solaux-orca-concentrated-pool-range.png" alt=""><figcaption><p>The token pair, the initial price, and a custom price range</p></figcaption></figure>

3. Confirm the transaction and save the position details. You can check them under Liquidity / Portfolio:

<figure><img src="../../.gitbook/assets/en-solaux-orca-liquidity-pools.png" alt=""><figcaption><p>Liquidity Pools on Orca, with Create Pool in the top right</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-portfolio-positions.png" alt=""><figcaption><p>Portfolio, where open positions are listed</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-position-panel.png" alt=""><figcaption><p>Create Position, with the range, the presets and the deposit amount</p></figcaption></figure>

4. To exit, reduce the liquidity or close the position on the position page, and confirm in your wallet.

<figure><img src="../../.gitbook/assets/image (315).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (316).png" alt=""><figcaption></figcaption></figure>

## FAQ

### Q: Can I use the same position for a Raydium pool?

**A:** No. Positions don't carry across DEXs, so you have to remove liquidity on the platform where you created it.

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
