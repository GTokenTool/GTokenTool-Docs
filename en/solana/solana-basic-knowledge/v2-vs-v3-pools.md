---
description: Understanding V2 standard pools and V3 concentrated liquidity in the Solana / Raydium context.
---

# What's the difference between V2 and V3 pools?

**[Open the tool](https://sol.gtokentool.com/en/liquidityManagement/CreatePool)** <!-- tool-cta -->

When the community says V2 or V3, it is usually borrowing Uniswap's naming:

* **V2 style:** full-range constant product. Adding liquidity is simple, and both tokens go in proportionally.
* **V3 style:** **concentrated liquidity**. The market maker picks a price range; capital efficiency is higher, but the concept and the operation are more involved.

On Raydium / GTokenTool the mapping is roughly:

* Standard **AMM V4 / CPMM:** closer to the full-range constant product experience (CPMM also saves you from building an OpenBook market by hand).
* **CLMM / some DLMM pools:** closer to concentrated liquidity, so you need to understand price ranges and fee tiers.

## Key points

1. **Authorities and contract features:** dividend-style mechanics are implemented differently in each pool type; on Solana, judge by the specific token extension and the DEX allowlist, and do not carry EVM dividend contract conclusions over.
2. **How locking works:** concentrated liquidity positions are often NFTs, so locking and burning work differently from a regular LP token (GTokenTool's burn and remove pages distinguish the two).
3. **Single-sided liquidity:** some concentrated pools let you deposit just one asset to start (single-token pool), but you only keep earning fees while the price stays inside your range.
4. **Do not mix chains:** the Uniswap V2/V3 rules on EVM chains such as Arbitrum have nothing to do with Solana. This page covers Solana only.

## FAQ

### Q: Should I pick CPMM or CLMM?

**A:** For a first meme token or standard pool, most people start with **CPMM or AMM V4**. Move to CLMM once you have a clear market-making range and some experience. You can switch between them on [CreatePool](https://sol.gtokentool.com/en/liquidityManagement/CreatePool) to compare the fee notes.

## Connect with GTokenTool

* **Telegram community:** [Join the official group](https://t.me/gtokentool)
* **Twitter (X):** [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs:** [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code:** [Visit the GitHub repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials:** [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool may change, update, or withdraw this notice at any time at its sole discretion and for any reason, without prior notice.
>
> The information above is for reference only. GTokenTool does not recommend or guarantee any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries substantial risk. **Invest with caution.**
