# Batch transfer tokens on TRON

**[Open the tool](https://tron.gtokentool.com/batchSender)** <!-- tool-cta -->

GTokenTool's batch transfer tool sends TRX or TRC-20 tokens from **one wallet** to many addresses: paste or upload the addresses and amounts, check them, then sign once and the batch goes out. It is built for airdrops, reward payouts, and transfers to a long list of addresses.

The platform fee is **30 TRX per batch** for up to **200** addresses, so you are not charged per address; network energy is separate. TRX and any TRC-20 token follow the same flow.

## Video tutorial

{% embed url="https://youtu.be/DQ1YmRUB7MM" %}

## Before you start

1. TronLink, or any browser wallet that injects a TRON provider.
2. The TRX or TRC-20 tokens you want to send, and the recipient list. The list needs only two columns: address and amount.
3. Enough TRX in the wallet: 30 TRX of service fee per batch, plus network energy. A list longer than 200 addresses is split into several batches.
4. Network set to Mainnet. The batch transfer contract is deployed on mainnet only; the feature is switched off on testnet.

## Steps

### 1. Open batch transfer and connect your wallet

Open [https://tron.gtokentool.com/batchSender](https://tron.gtokentool.com/batchSender).

Click **Connect wallet** in the top right and approve TronLink, leaving the network on Mainnet.

<figure><img src="../.gitbook/assets/en-tron2-batch-connect.png" alt="Connect wallet"><figcaption><p>Mainnet, and the connected wallet in the top right</p></figcaption></figure>

### 2. Choose the asset to airdrop

* **Leave the token address empty**: you are sending TRX.
* **Enter a TRC-20 contract address**: you are sending that token. The first time, you approve the batch total to the batch contract; after that a single call moves your allowance out row by row, with no signature per address.

<figure><img src="../.gitbook/assets/en-tron2-batch-asset.png" alt="Choose the airdrop asset"><figcaption><p>Leave the token address blank to airdrop TRX</p></figcaption></figure>

### 3. Prepare the recipient list

Two ways to load it:

* Paste straight into the box, one address per line.
* Upload a CSV, TXT, or XLSX file. The sheet needs only two columns, address and amount. Legacy `.xls` is not supported, so save it as `.xlsx` or CSV first.

A template is available for download. Before the total is calculated, duplicate addresses are merged into one payment and listed on the page.

<figure><img src="../.gitbook/assets/en-tron2-batch-address.png" alt="Prepare the recipient list"><figcaption><p>Paste one address per line, or choose a CSV, TXT or XLSX file</p></figcaption></figure>

### 4. Set the amounts

Once the list is loaded, set the amounts in one of two ways:

* **Same amount**: one figure for every address; enter it and click **Apply to all**.
* **Random in range**: give a minimum and a maximum and the amounts are assigned row by row, to at most 6 decimals.

Amounts must match the token's decimals.

<figure><img src="../.gitbook/assets/en-tron2-batch-amount.png" alt="Set the amounts"><figcaption><p>Uniform amount for every address, or a random range</p></figcaption></figure>

### 5. Check the preview and the cost

The **pairing preview** lines up each address with its amount so you can check the whole list before sending.

The cost comes in two parts:

* **Service fee**: a flat 30 TRX per batch of up to 200 addresses.
* **Network energy**: estimated row by row with an on-chain dry run, falling back to 32,000 energy when there is no data, plus a 10% buffer.

A list longer than 200 addresses is cut into consecutive batches, each charged 30 TRX.

<figure><img src="../.gitbook/assets/en-tron2-batch-fee.png" alt="Check the preview and the cost"><figcaption><p>Pair preview and fees, then Start airdrop</p></figcaption></figure>

### 6. Sign and send

One list needs one signature. Click **Start airdrop** and confirm in the TronLink popup. The bottom right of the page shows progress and transaction status, and you can check each row once it finishes.

{% hint style="info" %}
When you send a TRC-20, only this batch's total is approved to the batch contract. The rest of your balance is never touched.
{% endhint %}

## Results and notes

* If the page reports success and you can find the batch on [TronScan](https://tronscan.org) by transaction hash or by a recipient address, it is on-chain.
* A batch tops out at 200 addresses. Longer lists are split, with each batch charged 30 TRX.
* Duplicate addresses are merged before the total is calculated, so nobody gets paid twice.
* Batch transfer only works on mainnet. The feature is not open on testnet.
* Network energy is a dry-run estimate; the chain is the final word on what was used.

## FAQ

### Q: Am I charged per address?

**A:** No. A batch of up to 200 addresses costs 30 TRX, plus the network energy for that batch. Another batch means another 30 TRX.

### Q: What happens to duplicate addresses in the list?

**A:** They are merged into one payment before the total is calculated, and the merged result is listed on the page.

### Q: How many addresses can I send to at once?

**A:** 200 per batch. A longer list is split into consecutive batches automatically, each charged 30 TRX.

### Q: Why can't I batch transfer on testnet?

**A:** The batch contract is deployed and configured on mainnet only, and the feature is switched off on testnet.

### Q: Do I have to hand my private key to the platform?

**A:** No. Once you connect a wallet, your own wallet signs. The platform never stores private keys.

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
