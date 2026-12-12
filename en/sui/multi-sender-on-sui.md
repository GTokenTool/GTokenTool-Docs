---
description: "Multi-sender on Sui: pair sending wallets and recipient addresses freely."
---

# Multi-sender on Sui

**[Open the tool](https://sui.gtokentool.com/en/batchTool/batchTransfer/manyToMany)** <!-- tool-cta -->

The multi-sender mode in GTokenTool's batch tools pairs **any number of sending wallets with any number of recipient addresses**. Send the same amount to everyone, set a custom amount per recipient, or have each sending wallet send its full available balance. It fits a project team running several batches of wallets and addresses at once.

The platform fee is shown on the page, and network gas is extra.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Before you start

1. Install Sui Wallet (now called Slush): [Sui Wallet setup and usage](sui-wallet-setup-and-usage.md).
2. Private keys of the sending wallets, one per line (Ed25519 Sui private keys only).
3. The list of recipient addresses, one per line; duplicates are removed automatically.
4. A little SUI in each sending wallet to cover gas.

## Steps

### 1. Open the multi-sender page

Multi-sender: [https://sui.gtokentool.com/en/batchTool/batchTransfer/manyToMany](https://sui.gtokentool.com/en/batchTool/batchTransfer/manyToMany)

Check that the network in the top right is **Mainnet**; you can also switch over from the **This module** panel on the right. The page runs in three stages: prepare, confirm, send.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Connect wallet in the top right"><figcaption><p>Main network and Connect in the top right</p></figcaption></figure>

### 2. Choose the token and amount mode

* **Token**: the SUI or specific token you want to send.
* **Amount mode**:
  * **Fixed amount**: the same quantity to every recipient address.
  * **Custom amount**: set the amount for each recipient address individually.
  * **Use full balance**: send the entire available balance of each sending wallet.

### 3. Enter the sending wallets and recipient addresses

* **Sending wallets (private keys)**: one key per line, or upload a file; Ed25519 Sui keys only.
* **Recipient addresses**: one address per line, or upload a file; duplicates are removed automatically.

<figure><img src="../.gitbook/assets/en-sui3-multisender-setup.png" alt="Multi-sender settings"><figcaption><p>Fixed amount mode, sender wallets and receiver addresses</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-multisender-amounts.png" alt="Amounts and send"><figcaption><p>Amount per receiver, the balance check, and the send/receive mapping</p></figcaption></figure>

### 4. Set the amount per recipient

Under **Amount per recipient**, enter how much each sending wallet sends to each recipient address (fixed amount mode).

### 5. Check balances and send

Click **Check balances** to review each sending wallet's balance and the send/receive breakdown, then move on to **Confirm → Send in batches** and approve every transaction in your wallet.

## Results and notes

* After sending, you can check each transaction on Suiscan; the page shows the send/receive mapping and the results.
* Private keys are used only in this browser for local signing and are never uploaded. Export and back them up before you start.
* If a sending wallet cannot cover gas, its transactions may fail; top it up and try again.
* The service fee and how transactions are batched are shown on the page, and network gas is extra.

## FAQ

### Q: Do I need the same number of sending wallets and recipient addresses?

**A:** No. They pair freely; the amount mode and **Amount per recipient** decide who sends to whom.

### Q: Which private key formats are supported?

**A:** Ed25519 Sui private keys only, one per line. Export them from your wallet, then paste them or upload a file.

### Q: Will addresses be duplicated?

**A:** Recipient addresses are de-duplicated automatically, so there is nothing to clean up.

## Connect with GTokenTool

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
