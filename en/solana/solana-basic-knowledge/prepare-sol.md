---
description: Why you need SOL to use GTokenTool, and what the fees you pay are made of.
---

# Prepare SOL

## What is SOL?

SOL is Solana's native token. It pays network transaction fees and can also be staked. **1 SOL = 10⁹ lamports** (0.000000001 SOL = 1 lamport).

## Why you need SOL

Creating a token, creating a pool, locking, batch transfers, and most other actions on GTokenTool all consume:

* **Network fee / priority fee** (paid to validators)
* **Account rent** (for ATAs, markets, lock accounts and so on; part of it is refundable once the account is closed)
* **Platform service fee** (priced per tool page, e.g. 0.08 SOL to create a pool, 0.02 SOL to create a lock)

The wallet therefore has to hold enough SOL. Tokens without SOL will not get you anywhere.

## Recommended practice

1. Withdraw SOL from a regulated exchange to your Phantom **Solana** address.
2. Add up the service fees shown for the tools you are about to use, plus a little buffer, and transfer that amount.
3. Before you submit, check the fee line on the page and the estimate in your wallet once more.

## FAQ

### Q: Am I still charged the service fee if the transaction fails?

**A:** Most tools do not charge the platform service fee when a transaction fails, but you may still lose a small amount on network fees. The on-chain result is what counts.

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
