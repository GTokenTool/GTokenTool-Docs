---
description: How a Jito Bundle runs several transactions atomically, and where it is used in GTokenTool.
---

# Jito bundles

## What is a Jito Bundle?

A Jito Bundle packs several transactions together and tries to land them in order and **atomically**: the transactions either all succeed on-chain as designed, or a failing case avoids leaving you half-executed (the final outcome is whatever the block builder produces).

A plain example: batching "create liquidity + buy" into one bundle reduces the risk of being sandwiched or jumped in the queue between the two transactions.

## How it relates to GTokenTool

1. **Tip the validators/builders:** raises the chance your transactions get included.
2. **Multi-step strategies:** for tools such as creating a pool after a token launch, buying, or relay transfers, turn on the Jito option where the page offers one and follow the prompts.
3. **Not a cure-all:** wrong parameters, insufficient balance, or incorrect account authorities will still fail in a bundle. When it fails you are usually not charged the platform success fee, but network costs can still apply.

## FAQ

### Q: Do all GTokenTool actions go through Jito?

**A:** No. Only some tools and modes offer it. Look for a bundle tip or a Jito toggle on the page.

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
