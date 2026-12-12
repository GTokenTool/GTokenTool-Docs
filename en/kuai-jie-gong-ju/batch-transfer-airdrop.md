---
description: Send tokens from one address to many recipients at once. Import a CSV and choose equal or variable amounts. Many transfers in one transaction, saving up to 90% on gas fees.
---

# Batch transfer / airdrop

The batch transfer tool is built for developers and teams that hand out tokens often and at scale. One clean interface takes you from importing addresses to confirming the transfer in under a minute.

## Video tutorial

{% embed url="https://youtu.be/_h8hc6uVms8" %}

## Before you start

* Connect your wallet, confirm the network, and keep native coin in it for gas and the service fee.
* Prepare the asset: leave the token address empty to send the native coin, or enter an ERC-20 / BEP-20 token address.
* Sort out addresses and amounts: a CSV / TXT file, or paste "address,amount" pairs, one per line.
* Service fee 0.01 native coin per 200 addresses per batch, charged per batch.

## Steps

### 1. Connect your wallet

Open [Batch airdrop](https://gtokentool.com/sendertoken?chainId=56), connect your wallet, and confirm the network.

<figure><img src="../.gitbook/assets/en-batch2-send-connect.png" alt=""><figcaption><p>Connect your wallet and confirm the network</p></figcaption></figure>

### 2. Fill in the recipients and the list

Leave the token address empty to airdrop the native coin; enter an ERC-20 address and the tool approves the total amount once before sending. Upload a CSV/TXT file or paste the list directly, one entry per line.

<figure><img src="../.gitbook/assets/en-batch2-send-list.png" alt=""><figcaption><p>Enter the addresses and amounts; the number of valid rows shows on the right</p></figcaption></figure>

### 3. Check the service fee and send

Lists over 200 addresses split into batches automatically, and the service fee is charged per batch. Check the total, click send, and confirm each batch in your wallet.

<figure><img src="../.gitbook/assets/en-batch2-send-submit.png" alt=""><figcaption><p>Check the service fee, then send</p></figcaption></figure>

## Results and notes

* Each batch holds up to 200 addresses; bigger lists split automatically, with one confirmation per batch.
* ERC-20 is approved once, in batch 1, and reused for the rest. The native coin needs no approval.
* The service fee is charged per batch, regardless of how many addresses it holds. Gas is paid on top.
* Addresses and amounts are validated before sending; bad rows are flagged before you pay.

## FAQ

### Q: What is a batch transfer?

**A:** Sending tokens to many addresses at once, which is faster and cheaper on gas than sending one by one.

### Q: How is the fee calculated?

**A:** Every 200 addresses costs 0.01 BNB, which is cheaper than sending one transaction at a time.

### Q: Can I send BNB?

**A:** Yes. Both tokens and BNB can be batch transferred.

### Q: Are failed transfers refunded?

**A:** Failed amounts are refunded automatically. What already went through is not reversed.

GTokenTool is an efficient, secure Solana automation tool that lets you airdrop SOL and SPL tokens to a large number of addresses without writing any code.

### Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**

