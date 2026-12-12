---
description: Destroy the LP tokens or position NFTs of Raydium / PumpSwap / Meteora and other pools, giving up the right to withdraw for good. Service fee 0.01 SOL.
---

# Burn liquidity on Solana

**[Open the tool](https://sol.gtokentool.com/en/liquidityManagement/burnToken)** <!-- tool-cta -->

GTokenTool's **burn liquidity** tool destroys LP tokens or position NFTs in a supported pool, permanently giving up the claim on that liquidity. The pool reserves stay in the pool for trading, but the burned share can never be pulled out again.

The platform fee is **0.01 SOL** (the page shows `Fee 0.01 SOL`). Solana network fees are extra.

Supported pool types: **Raydium AMM V4, CPMM, CLMM, PumpSwap, Meteora DAMM V2**.

## Before you start

1. A Solana wallet ([Phantom install guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)) that holds the LP tokens or position you want to burn.
2. **0.01 SOL** set aside for the service fee, plus network fees.
3. The **pool type** and **quote token** (SOL / USDT / USDC) you used when you added liquidity.
4. Certainty that you want to give up withdrawal for good. The action cannot be undone.

## Steps

### 1. Open the burn liquidity page and connect your wallet

Open [https://sol.gtokentool.com/en/liquidityManagement/burnToken](https://sol.gtokentool.com/en/liquidityManagement/burnToken)

Check that the network is **Solana Mainnet**, then click **Connect**.

<figure><img src="../../.gitbook/assets/en-solliq-burn-liquidity.png" alt="Burn liquidity page with no wallet connected"><figcaption><p>Burn liquidity, waiting for a token address (fee: 0.01 SOL)</p></figcaption></figure>

### 2. Enter the token and choose the quote token and pool type

* Enter the **token contract**. An LP or pool address works too; the page detects it automatically.
* Choose the quote token: **SOL / USDT / USDC**.
* Choose the pool type: **V4 / CP / CL / PS / D2**. It must match the one used to create the pool.

### 3. Check the position details

Once a pool matches, the page shows the pool ID, the LP details, and your balance. If it says there is no position, check whether the type or quote token is wrong.

### 4. Set the burn amount and confirm

* AMM V4 / CPMM / PumpSwap: enter any LP amount up to your balance, or use the **25% / 50% / 75% / 100%** shortcuts.
* CLMM / DAMM V2: the position is an NFT and is burned as a **whole position**, so there is no amount field.

Check the **0.01 SOL** fee, submit, and sign in your wallet.

{% hint style="danger" %}
Burning cannot be undone. Once the LP is destroyed or the position NFT is sent to the burn address, that liquidity can never be recovered and no longer earns fees.
{% endhint %}

## Results and notes

* Burning is not removing: the reserves stay in the pool and the price curve does not move. What disappears is your claim on the LP.
* If you only want your tokens back, use [remove liquidity](remove-liquidity-on-solana.md) instead of burning.

## FAQ

### Q: What is the difference between burning and removing?

**A:** Removing sends SOL and tokens back to your wallet in proportion. Burning destroys the LP claim and returns no principal; it is how you show that the liquidity cannot be pulled.

### Q: Can I burn only part of the position?

**A:** Yes on fungible LP pools. CLMM / DAMM V2 positions can only be burned whole.

### Q: What does it cost?

**A:** **0.01 SOL** service fee plus network fees on every burn.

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
