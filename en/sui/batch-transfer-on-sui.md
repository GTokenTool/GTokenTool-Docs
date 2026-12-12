---
description: "Batch transfer on Sui: send SUI or tokens from one wallet to many addresses."
---

# Batch transfer on Sui

**[Open the tool](https://sui.gtokentool.com/en/batchTool/batchTransfer/Token)** <!-- tool-cta -->

GTokenTool's batch distribution tool has four modes: **one-to-many, many-to-one, multi-sender, and relay transfer**. This guide covers the most common one, one-to-many: sending SUI or a token from a single wallet to many addresses at once. You can paste addresses or upload an Excel / CSV / TXT list, and send the same amount to every address or a random amount within a range.

The platform fee is **2 SUI per transfer** (check the page for the current rate). Network gas is extra.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Before you start

1. Install Sui Wallet (now called Slush): [Sui Wallet setup and usage](sui-wallet-setup-and-usage.md).
2. Fund the wallet with enough SUI to cover the transfer amount plus the service fee and network gas.
3. Prepare the list of recipient addresses, one per line, with amounts if needed.

## Steps

### 1. Open the batch transfer page

Batch transfer: [https://sui.gtokentool.com/en/batchTool/batchTransfer/Token](https://sui.gtokentool.com/en/batchTool/batchTransfer/Token)

Check that the network in the top right is **Mainnet**, then click **Connect wallet**. The **This module** panel on the right switches between the four modes; this one is one-to-many.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Connect wallet in the top right"><figcaption><p>Main network and Connect in the top right</p></figcaption></figure>

### 2. Choose the token to send

In **Airdrop target**, click the token field and pick SUI or the token you want to send. The panel on the right shows the token type, decimals, and wallet balance.

<figure><img src="../.gitbook/assets/en-sui3-batch-airdrop-token.png" alt="Choose the airdrop token"><figcaption><p>Airdrop target: pick a token and check the coin type, decimals and wallet balance</p></figcaption></figure>

### 3. Fill in the recipient addresses

In **Recipient address**, enter one address and amount per line (`address,amount`). You can also:

* **Upload a file**: import an Excel / CSV / TXT file with an address column and an amount column.
* **Paste directly**: one per line, or separated by commas or spaces.
* If you only paste addresses, use **Same amount** on the right to fill every amount in one go.

<figure><img src="../.gitbook/assets/en-sui3-batch-recipients.png" alt="Fill in recipient addresses"><figcaption><p>Recipients: upload a spreadsheet, or paste addresses and amounts one per line</p></figcaption></figure>

### 4. Set the amounts

In the **Amount** section, choose **Same amount** or **Random in range**, enter the value, then click **Apply to all N**:

* **Same amount**: every address gets the same quantity.
* **Random in range**: each address gets a random amount between the minimum and the maximum.

<figure><img src="../.gitbook/assets/en-sui3-batch-amounts.png" alt="Set the amounts"><figcaption><p>Amount: uniform amount or a random range, applied to every address</p></figcaption></figure>

### 5. Send and confirm in your wallet

Check the addresses and amounts (the amount list has to line up with the address list line by line), click send, and confirm the transaction in your wallet.

<figure><img src="../.gitbook/assets/en-sui3-batch-fee.png" alt="Fee and send"><figcaption><p>Fee: airdrop total, the 2 SUI service fee, and the send progress</p></figcaption></figure>

## Results and notes

* The batch has gone out when the page reports success and you can find the transaction on Suiscan.
* The service fee is **2 SUI per transfer** (check the page for the current rate). Network gas is extra.
* Addresses and amounts must match line by line. A different count fails validation.
* Excel / CSV / TXT lists and direct paste both work; check the addresses on the page before submitting.
* Large lists are processed in batches, so you confirm several times in your wallet.

## FAQ

### Q: Can each address get a different amount?

**A:** Yes. Enter one `address,amount` pair per line, or use **Random in range** to generate different amounts in bulk.

### Q: Which list formats are supported?

**A:** Paste, Excel, CSV, and TXT. A spreadsheet needs an address column and an amount column; the page has a template you can download.

### Q: Where are the other three modes?

**A:** Use the **This module** panel on the right to switch to many-to-one, multi-sender, or relay transfer.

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
