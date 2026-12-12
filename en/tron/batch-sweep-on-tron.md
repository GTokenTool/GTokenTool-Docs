# Batch sweep on TRON

**[Open the tool](https://tron.gtokentool.com/collect)** <!-- tool-cta -->

GTokenTool's batch sweep tool sweeps TRX or TRC-20 assets from many wallets into one address: paste the private keys of the source wallets, set the target and the amount, and the tool signs and sends each transfer.

The platform fee is **2 TRX per collected address**, with network energy on top. When a source address has no energy, the tool rents **65,000** energy before sending. Private keys stay in page memory and are used for local signing only.

## Video tutorial

{% embed url="https://youtu.be/yYtEoT5L_wA" %}

## Before you start

1. A destination address to receive the assets.
2. The private keys of the source wallets, one per line. Use throwaway wallets set aside for collection; never paste the private key of your main wallet.
3. Each source wallet pays its own network cost. An address whose balance cannot cover the service fee is flagged instead of signed.
4. The token contract address if you are collecting a TRC-20; leave it empty to collect TRX.

## Steps

### 1. Open the collect page

Open [https://tron.gtokentool.com/collect](https://tron.gtokentool.com/collect).

Batch sweep does not need your main wallet connected: the assets come from the private keys you paste below, and the destination is a separate field.

### 2. Set the target

* **Token contract address**: leave it empty to collect TRX; enter a TRC-20 contract address to collect that token. Collecting a TRC-20 does not sweep the wallet's TRX along with it.
* **Collect to**: the address that receives the assets. Every source wallet sends here.
* **Amount per wallet**: leave it empty to collect the **full balance** of the asset; or enter a fixed amount.

When you collect TRX, the service fee and bandwidth cost are deducted from the source wallet.

<figure><img src="../.gitbook/assets/en-tron2-collect-target.png" alt="Set the collection target"><figcaption><p>Collect to and Amount per wallet; the token address stays blank for TRX</p></figcaption></figure>

### 3. Import the source wallets

Paste the private keys into the key box, one per line; commas or spaces work too.

Keys stay in page memory for local signing only: they are not uploaded, not written to browser storage, and not sent to any server. Only paste throwaway wallets set aside for collection, never the private key of your main wallet.

<figure><img src="../.gitbook/assets/en-tron2-collect-import.png" alt="Import the source wallets"><figcaption><p>One private key per line; keys stay in the tab and sign locally</p></figcaption></figure>

### 4. Check the cost and any flagged addresses

* **Service fee**: 2 TRX per collected address, totalled on the page first.
* **Network energy**: separate. When a source address has no energy, the tool rents 65,000 energy before sending; when collecting TRX that cost comes out of the source wallet.

An address whose balance cannot cover the service fee is flagged up front rather than signed.

<figure><img src="../.gitbook/assets/en-tron2-collect-fee.png" alt="Check the cost"><figcaption><p>Service fee 2 TRX per address and the total, then Start collecting</p></figcaption></figure>

### 5. Start the collection

Click **Start collecting** and confirm the prompts. Transactions go out 5 at a time, and balance checks run 4 addresses in parallel.

With **Amount per wallet** empty, the whole balance moves. With a fixed amount, each source wallet sends only that much and keeps the rest.

{% hint style="warning" %}
Leave the amount empty and this tool moves every asset out of the wallet. On your first run, use one small wallet to confirm the destination and amount are right before you scale up.
{% endhint %}

## Results and notes

* The service fee is 2 TRX per collected address; network energy is separate.
* Collecting a TRC-20 does not sweep the wallet's TRX. Collecting TRX deducts the service fee and the bandwidth cost.
* An empty **Amount per wallet** means the full balance; a fixed amount leaves the remainder in the source wallet.
* A source address with no energy gets 65,000 energy rented first; when collecting TRX that cost is deducted from the source wallet.
* Private keys live in page memory for signing only. They are never uploaded to a server or written to browser storage.

## FAQ

### Q: Are my private keys uploaded?

**A:** No. The keys exist only in page memory, the transaction is built and signed in your browser, and only the signed transaction is broadcast.

### Q: Why test with one small address first?

**A:** Collection moves real assets using the keys you paste. One small address confirms the destination and the amount are right before you run the whole list.

### Q: What is the 2 TRX for?

**A:** It is the service fee for collecting one address. The network energy for the transfer is a separate cost, rented on the spot when the source address has none.

### Q: Can I leave some balance behind?

**A:** Yes. Enter a fixed amount in **Amount per wallet** and the rest stays in the source wallet.

### Q: Does collecting a TRC-20 also sweep TRX?

**A:** No. Collecting a TRC-20 moves only that token; only collecting TRX touches the wallet's TRX.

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
