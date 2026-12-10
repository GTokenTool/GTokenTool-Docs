---
description: Common Program Error messages on Solana and in GTokenTool, and how to work through each one.
---

# Common Solana on-chain errors

An on-chain error usually means one instruction failed. `Instruction #N Failed` in your wallet or on the page means instruction number N is the one that broke. Here are the ones that come up most and what they mean.

## Before you start

1. Copy the full error text, including the instruction number.
2. Open the transaction signature on [Solscan](https://solscan.io) and read the logs.
3. Confirm you are on Mainnet and the wallet balance is enough.

## Common errors

### Account is frozen

**What it means:** the token account is frozen. While the freeze authority is still active, whoever holds it can freeze an ATA, which blocks transfers and trades.

**What to do:** if you issued the token, check whether you froze it by accident. If the other side's account is frozen, the trade cannot fill. If the token needs to be listed on a DEX, you should normally renounce the freeze authority after creating it.

### Instruction #N Failed - InvalidInput / null

**What it means:** instruction N has invalid parameters or empty input.

**What to do:** check the token address, amount, pool type, slippage, and opening time for typos. Refresh the page and try again. Never submit a testnet address on mainnet.

### insufficient funds

**What it means:** not enough balance (SOL or the SPL token in question).

**What to do:** top up SOL (service fee + rent + priority fee) or add more of the token, then submit again.

### If none of these fit

1. Switch to an official RPC or try again later (things time out easily when the network is congested).
2. Clear the site cache (see [how to clear your browser cache](../auxiliary-tutorial/gu-ge-liu-lan-qi-qing-chu-huan-cun-jiao-cheng.md)).
3. Check that you picked the right pool type (removing liquidity from the wrong DEX returns a no-position error).
4. When you ask in the Telegram group, include the **transaction signature** and a screenshot.

## FAQ

### Q: Do #3 and #5 always mean the same thing?

**A:** The number only tells you the order of the instruction. Read that instruction's program logs for the actual cause; the number on its own tells you nothing.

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
