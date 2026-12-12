---
description: Create an Orca stable pool from the unified create liquidity page. Platform fee 0.08 SOL per pool.
---

# Create a stable pool on Orca

**[Open the tool](https://sol.gtokentool.com/en/liquidityManagement/CreatePool)** <!-- tool-cta -->

GTokenTool's **create liquidity pool** tool puts pool creation for several platforms on one page: connect a wallet, pick the platform **Orca** at the top, enter the pair and the amounts (or the price), and sign to put it on-chain. Every entry now goes through [CreatePool](https://sol.gtokentool.com/en/liquidityManagement/CreatePool), and this guide covers the **Orca** flow only. The platform fee is **0.08 SOL per pool**, charged once at creation. On-chain creation fees and account rent come on top: go by the note under that option on the CreatePool page, since the on-chain cost differs by pool type. **Orca** stable pools. Once created, you can view the pool on the Orca front end, and aggregators can route trades through it once they list it.

## Before you start

1. A Solana wallet ([Phantom install guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)), connected to **Solana Mainnet**.
2. **0.08 SOL per pool** for the platform fee, plus the on-chain creation costs below; leave a little SOL for network fees.
3. The **target token** you want to pool (fungible SPL or Token-2022; NFTs cannot be pooled) and a balance of the quote token.
4. Keep **0.08 SOL** for the platform fee, plus the Orca account and pool creation costs the page lists, plus network fees (go by the figures shown before you submit).
5. A stable connection (a VPN or accelerator if needed).

## Steps

### 1. Open the create liquidity page and connect your wallet

Open [https://sol.gtokentool.com/en/liquidityManagement/CreatePool](https://sol.gtokentool.com/en/liquidityManagement/CreatePool)

In the top right, check that the network is **Solana Mainnet**, then click **Connect** and pick the wallet that holds your tokens.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-orca.png" alt="Create liquidity pool with the Orca venue selected"><figcaption><p>Create liquidity pool, Orca · Whirlpool selected (fee: 0.08 SOL per pool)</p></figcaption></figure>

### 2. Pick the platform tab "Orca"

Select the platform **Orca** from the pool type options at the top of the page (the chip on the live site reads Orca, not "Orca stable pool", though the form description may still say "stable pool"). Each platform maps to a different DEX and pool contract, and positions do not carry across.

Fill in the initial price and deposit amounts in the concentrated/stable pool form, and check them before signing.

### 3. Pick the pair and fill in the parameters

* **Initial price**: enter it as the page defines it
* **Deposit amounts**: as the page requires
* **Other pool parameters**: as labelled on the live form

### 4. Check the fee, click create, and sign

The fee line on the page shows the platform fee (**0.08 SOL per pool**). Once the initial price and amounts look right, click the create/confirm button and sign in your wallet.

{% hint style="warning" %}
Creating a pool produces a tradable pool immediately. For your first pool, use only funds you can afford to lose; if a Token-2022 token carries an extension the platform does not support, the page blocks it before you sign.
{% endhint %}

\### 5. Save the pool details

After it succeeds, save the **pool address** and the transaction signature, confirm the LP tokens or position NFT landed in your wallet, and only then consider adding more liquidity, locking, or burning.

## Results and notes

* Platform fee **0.08 SOL** per pool, plus the on-chain creation fee and network fee.
* Creating a pool is not a permanent lock: you can pull it later with [remove liquidity](remove-liquidity-on-solana.md). To prove liquidity cannot be pulled, use [burn liquidity](burn-liquidity-on-solana.md) or [create a lock](../lock/create-a-lock.md).
* A position created on one platform will not show up in another platform's entry point.

## FAQ

### Q: How much does creating a liquidity pool cost?

**A:** The platform charges **0.08 SOL per pool**, once. Add the chosen DEX's on-chain creation fee and rent plus network fees; see Before you start on this page and the notes on the live site.

### Q: Does it support Token-2022?

**A:** Fungible SPL and Token-2022 both work, but each exchange only accepts allowlisted extensions; unsupported ones are rejected before the pool is created. NFTs (0 decimals, total supply of 1) cannot be pooled.

### Q: Do I need to create an OpenBook market ID first?

**A:** With **AMM V4** the creation flow builds it for you, so there is no Market ID to enter. CPMM / CLMM / DLMM / DAMM V2 / PumpSwap / Orca do not use OpenBook markets.

### Q: Does creating a pool lock the tokens forever?

**A:** No. You get LP tokens or a position NFT and can remove liquidity later. Only burning the LP or using the lock tool limits withdrawal.

## Connect with GTokenTool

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
