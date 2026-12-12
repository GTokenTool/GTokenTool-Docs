---
description: "Batch sweep on Sui: sweep assets from many wallets into a single address."
---

# Batch sweep on Sui

**[Open the tool](https://sui.gtokentool.com/en/batchTool/batchTransfer/manyToOne)** <!-- tool-cta -->

The many-to-one mode in GTokenTool's batch tools sweeps assets from **many wallets** into **one destination address**. Import the source wallet private keys, enter the destination, and run it: the quick way to pull back SUI or tokens that are spread across wallets.

The platform fee is **0.1 SUI per source wallet**, and network gas is extra. Every source wallet needs at least 0.102 SUI (0.1 service fee + 0.002 gas buffer); wallets below that balance are skipped.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Before you start

1. Install Sui Wallet (now called Slush): [Sui Wallet setup and usage](sui-wallet-setup-and-usage.md).
2. The private key of each wallet you are collecting from, one per line.
3. The destination address (assets from every source wallet end up here).
4. A little SUI in every source wallet to cover gas and the service fee.

## Steps

### 1. Open the many-to-one page

Batch sweep: [https://sui.gtokentool.com/en/batchTool/batchTransfer/manyToOne](https://sui.gtokentool.com/en/batchTool/batchTransfer/manyToOne)

Check that the network in the top right is **Mainnet**; you can also switch over from another mode in the **This module** panel on the right.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Connect wallet in the top right"><figcaption><p>Main network and Connect in the top right</p></figcaption></figure>

### 2. Choose the token and enter the destination address

* **Token**: the SUI or specific token you want to collect.
* **Destination address**: tokens collected from every wallet are sent here.
* **Amount per wallet**: leave it empty to take everything; for native SUI, gas is deducted first.

<figure><img src="../.gitbook/assets/en-sui3-sweep-settings.png" alt="Collection settings"><figcaption><p>Collection settings: token, destination address and amount per wallet</p></figcaption></figure>

### 3. Check the service fee

The fee is charged per source wallet (0.1 SUI each) and paid together with that wallet's collect transaction. The page shows the estimated total; wallets that are skipped for a low balance or that fail are not charged.

<figure><img src="../.gitbook/assets/en-sui3-sweep-fee.png" alt="Service fee"><figcaption><p>Service fee: 0.1 SUI per source wallet, and the 0.102 SUI minimum balance</p></figcaption></figure>

### 4. Import the source wallets

Under **Import source wallets**, paste one private key per line or upload a file. `suiprivkey…`, Base64, and Hex formats are supported. Keys are used only in local memory for signing; they are never uploaded or written to browser storage.

<figure><img src="../.gitbook/assets/en-sui3-sweep-import.png" alt="Import source wallets"><figcaption><p>Import source wallets: keys are used for local signing only</p></figcaption></figure>

### 5. Start the collect

Click **Start collect**. Wallets are signed locally and sent in batches, and the page shows how many wallets it found plus the result of each one.

## Results and notes

* Once a collect succeeds, the destination balance goes up and the transaction shows on Suiscan.
* The fee is **0.1 SUI per source wallet**. Every source wallet needs at least 0.102 SUI; anything below that is skipped.
* For native SUI, gas is simulated and deducted precisely so the source wallet is swept to 0.
* You are only charged for wallets whose collect transaction actually goes out; wallets that are skipped for a low balance or that fail are not charged.
* Private keys stay local, but use dedicated throwaway wallets: run a small batch first, then scale up.

## FAQ

### Q: Is the source wallet left at 0 after a collect?

**A:** When you collect native SUI, gas is simulated and deducted precisely, so the goal is to sweep the source wallet to 0.

### Q: Why were some wallets skipped?

**A:** Source wallets below 0.102 SUI (service fee plus gas buffer) are skipped. Top up the balance and run again.

### Q: Are private keys uploaded?

**A:** No. Keys stay in this page's memory for local signing and are never uploaded or written to browser storage.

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
