---
description: Solana addresses have almost no checksum, so check every character before you send funds or they can end up in a black hole.
---

# Solana address precautions

Solana wallet addresses are Base58 encoded and are usually 43 or 44 characters long. Both lengths can be valid.

This is where Solana differs from chains with a strong checksum: it is **very hard to spot a missing character from the format of an address**. An edited string is often still a "valid looking" address, but it has nothing to do with your key, and funds sent to it usually **cannot be recovered** (it is effectively a black hole).

## Recommended practice

1. Before sending, compare the first and last 4-6 characters, or use the wallet's address book.
2. Send a small test amount first, then the full amount.
3. When withdrawing from an exchange, take care to select the **Solana** network and the right address.
4. Never add or remove characters by hand to "fix" the length.

## FAQ

### Q: Which is correct, 43 or 44 characters?

**A:** Either can be correct, depending on how the address encodes. Go by the full address your wallet shows and never pad or trim it yourself.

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
