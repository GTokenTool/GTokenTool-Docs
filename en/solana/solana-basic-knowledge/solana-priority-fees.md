---
description: How Solana priority fees affect how fast a transaction lands, and what the presets in GTokenTool mean.
---

# Solana priority fees

A priority fee is extra SOL you pay validators to **move your transaction up the ordering queue**. When the network is congested, paying more usually makes a long pending time less likely.

## Key points

* It is Solana's version of a tip to the validator, but the model is not the same as Ethereum's gas auction.
* Some GTokenTool tools offer priority fee presets or a Jito tip option; the exact cap and default values are whatever **the current page** shows.
* Older docs gave rough figures: a low preset came to around **0.00015 SOL** per transaction and a high preset to around **0.003 SOL**. Treat these as order-of-magnitude only and go by the quote shown before you submit.

## Recommended practice

1. On a normal day, the default preset is enough.
2. Raise the tip or priority fee for things like racing a token launch or a bundled buy.
3. However high the priority fee, an instruction with wrong parameters still fails. Get the parameters right first.

## FAQ

### Q: Is the priority fee the same as the service fee?

**A:** No. The service fee is what the platform charges; the priority fee or Jito tip goes to the network or the block builders to speed things up.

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
