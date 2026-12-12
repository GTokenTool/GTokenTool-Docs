---
description: Understand the common on-chain address types on Solana, and use an explorer or a tool to check mints, ATAs, pools, and transaction signatures.
hidden: true
---

# Solana address mapping guide

**[Open the tool](https://sol.gtokentool.com/en/walletManagement/walletAssistant)** <!-- tool-cta -->

When you create a token, add liquidity, or lock tokens on Solana, you run into several kinds of "address": wallet addresses, token mints, associated token accounts (ATAs), liquidity pools, market IDs, transaction signatures, and so on. Knowing how they map to each other keeps you from sending funds to the wrong account or opening the wrong pool.

## Video tutorial

{% embed url="https://youtu.be/KfXJ33sZi3Y" %}

## Before you start

1. Open [Solscan](https://solscan.io) or [Solana Explorer](https://explorer.solana.com) in your browser.
2. Have the string you want to check ready; copy it from GTokenTool's success dialog or from your wallet activity.
3. Set the network to **Mainnet**.

## Steps

### 1. Know the common address types

| Type                  | What it is                                   | Typical use                                                                  |
| --------------------- | -------------------------------------------- | ---------------------------------------------------------------------------- |
| Wallet address        | A user account                               | Receiving funds, connecting to dApps                                         |
| Mint                  | Identifies the token "contract"              | Token creation results, picking a token when adding liquidity                |
| ATA                   | The token account a wallet holds for one mint | Holding balances, reclaiming rent                                            |
| Pool / AMM ID         | The liquidity pool account                   | Trading, removing liquidity, burning                                         |
| OpenBook Market ID    | The order book market (if you still see one) | Legacy official AMM; GTokenTool usually creates it automatically for AMM V4  |
| Transaction signature | The ID of a single transaction               | Looking up details in an explorer                                            |

### 2. Paste it into a block explorer

Paste the address or signature into the Solscan search box:

* The mint page shows supply, authorities, and holders.
* The transaction page lists the instructions and the inner accounts, which often include the newly created market or pool account.
* The account page shows the token balance and the owner.

### 3. Cross-check against GTokenTool

* Token created: save the **mint**.
* CreatePool succeeded: save the **pool address / LP** (and the market account too, if the transaction details show one).
* Locking: verify the lock account under manage lock and in the transaction details.
* Tools such as rent reclaim and migration work on **ATAs / token accounts**, not on the mint itself.

### 4. Local wallet assistant (optional)

If you use the [local wallet assistant](https://sol.gtokentool.com/en/walletManagement/walletAssistant), keep the encrypted private key on a trusted device only. It saves you from re-entering the key across tools, but you still need your own backup.

## Results and notes

* Solana addresses are Base58 and typically 32-44 characters long. **Change one character and the result may still look like a valid address, but the funds cannot be recovered**, so check the whole string before you transfer. See [precautions for using Solana addresses](../solana-basic-knowledge/solana-address-precautions.md).
* Don't send tokens to a "pool address" to top it up. Adding liquidity has to go through the add liquidity instruction in the official app or in a tool.

## FAQ

### Q: Why doesn't the video match the current menus?

**A:** Some tools were merged after a product redesign; pool creation, for example, now lives in CreatePool. Go by the live URLs and the table on this page, and treat the video as a conceptual reference.

## Connect with GTokenTool

* **Telegram community**: [join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [follow us for updates](https://x.com/gtokentool)
* **Docs**: [read the GitBook docs](https://docs.gtokentool.com/)
* **Open source**: [visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
