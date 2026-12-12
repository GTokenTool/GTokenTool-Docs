---
description: Batch remove the PumpSwap LP positions in a wallet. Service fee 0.001 SOL per selected position.
---

# Batch remove liquidity on Solana

**[Open the tool](https://sol.gtokentool.com/en/liquidityManagement/batchRemove)** <!-- tool-cta -->

GTokenTool's **batch remove liquidity** tool scans the current wallet for **PumpSwap** LP positions and lets you select several and pull them in one go. Locked LP is skipped; handle it in Lock management once it matures.

The platform fee is **0.001 SOL per selected position** (the page summary reads `Service fee 0.001 SOL × N`). Network fees are extra.

## Before you start

1. The wallet holding PumpSwap LP ([Phantom install guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)), on **Solana Mainnet**.
2. `0.001 SOL × number of positions` plus network fees.
3. If you only need to pull a single pool and it is not on PumpSwap, use [remove liquidity](remove-liquidity-on-solana.md).

## Steps

### 1. Open the batch remove page and connect your wallet

Open [https://sol.gtokentool.com/en/liquidityManagement/batchRemove](https://sol.gtokentool.com/en/liquidityManagement/batchRemove)

<figure><img src="../../.gitbook/assets/en-solliq-batch-remove.png" alt="Batch remove liquidity with no wallet connected"><figcaption><p>Batch remove liquidity: position list and remove summary before connecting (service fee 0.001 SOL × 0)</p></figcaption></figure>

### 2. Review the overview and the position list

After you connect, the page lists every PumpSwap position with an LP balance above 0 and marks each one as removable, partly locked, or fully locked. Locked LP is left out of the batch.

### 3. Tick the positions to remove

Each position has its own checkbox. The batch page removes **all** LP in the selected positions; it cannot take part of one. For a partial withdrawal, use the single-pool page.

### 4. Check the summary and sign

Check **Selected** and **Service fee 0.001 SOL × N**, click the action button, and confirm in your wallet. Each pool is usually a separate transaction, so the wallet may ask you to sign several times in a row.

## Results and notes

* The withdrawn SOL and tokens go back to the connected wallet.
* Locked LP has to be claimed or handled in [Lock management](https://sol.gtokentool.com/en/locks/managementLock) after it matures.

## FAQ

### Q: Can I select only some of the positions?

**A:** Yes, tick as many as you need.

### Q: Why are there several transactions?

**A:** Each pool goes on-chain on its own; the page sends them one by one.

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
