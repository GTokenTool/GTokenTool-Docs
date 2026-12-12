---
description: Pull liquidity out of direct pools on Raydium / PumpSwap / Meteora and other DEXes. Service fee 0.005 SOL per withdrawal.
---

# Remove liquidity on Solana

**[Open the tool](https://sol.gtokentool.com/en/liquidityManagement/remove)** <!-- tool-cta -->

GTokenTool's **remove liquidity** tool finds your direct positions by token contract, quote token, and pool type. Once you sign, it sends the matching SOL and tokens back to your wallet.

The platform fee is **0.005 SOL per withdrawal** (the page shows `Fee 0.005 SOL`). Network fees are extra.

Supported: **Raydium AMM V4, CPMM, CLMM, PumpSwap, Meteora DAMM V2**.

## Before you start

1. The Solana wallet that holds the position ([Phantom install guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)), on **Solana Mainnet**.
2. **0.005 SOL** plus network fees set aside.
3. The pool type and quote token (SOL / USDT / USDC) you used when you added liquidity.

## Steps

### 1. Open the remove liquidity page and connect your wallet

Open [https://sol.gtokentool.com/en/liquidityManagement/remove](https://sol.gtokentool.com/en/liquidityManagement/remove)

<figure><img src="../../.gitbook/assets/en-solliq-remove-liquidity.png" alt="Remove liquidity page with no wallet connected"><figcaption><p>Remove liquidity, waiting for a token address (fee: 0.005 SOL)</p></figcaption></figure>

### 2. Enter the token, quote token, and pool type

Pick the same **V4 / CP / CL / PS / D2** you used to create the pool, then enter the token contract and the quote token. The tool only matches direct pools of that type.

### 3. Review the position and set the amount to remove

Once the pool ID, total LP supply, and your LP balance show up:

* AMM / CPMM / PumpSwap: withdraw by **LP amount**. The 25/50/75/100% shortcuts work here.
* CLMM / DAMM V2: withdraw by **percentage, 0-100%**. At 100% the position NFT is closed.

### 4. Sign to confirm

Check the **0.005 SOL** fee and sign. The withdrawn assets go to the connected wallet. The page does not preview the exact amount you will receive; the on-chain settlement is what counts.

## Results and notes

* No position found: usually the quote token or pool type is wrong, or the position sits on another DEX.
* To give up withdrawal permanently, use [burn liquidity](burn-liquidity-on-solana.md) instead.
* For several PumpSwap positions, use [batch remove](batch-remove-liquidity-on-solana.md).

## FAQ

### Q: Can I see what I will get back before removing?

**A:** The page shows the pool and LP details; the actual amounts settle at the pool ratio when the transaction fills.

### Q: What else do I pay besides 0.005 SOL?

**A:** Solana network and priority fees, paid from the connected wallet.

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
