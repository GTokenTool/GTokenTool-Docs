# Batch-generate wallets on TRON

**[Open the tool](https://tron.gtokentool.com/wallet)** <!-- tool-cta -->

GTokenTool's batch-generate wallets tool creates several TRON addresses and private keys at once: enter how many you need, click **Generate**, and the key pairs are created locally in your browser. The table lists every address with its private key and exports to XLSX in one file. It is the tool for preparing a set of small wallets before a batch transfer or a batch sweep.

There is no cap on how many you generate at once; the more you ask for, the longer it takes. A new wallet starts at **0 TRX, 0 energy**, so you have to send TRX in before it can send a transaction.

## Before you start

1. Disconnect from the internet before generating, which lowers the risk of keys being exposed while you are online.
2. Decide how many wallets you need. There is no per-run cap; a large run takes longer, so split it into batches if the page starts to lag.
3. Have an offline place to keep the file (a USB stick, an offline computer). The export is plain text.
4. Understand that the exported file is control of the wallets: whoever holds the file can move the assets in those addresses.

## Steps

### 1. Open the batch-generate wallets page

Open [https://tron.gtokentool.com/wallet](https://tron.gtokentool.com/wallet).

No wallet connection is needed; just enter a count and generate.

<figure><img src="../.gitbook/assets/en-tron2-wallet-page.png" alt="Batch-generate wallets"><figcaption><p>How many wallets to generate, then Generate</p></figcaption></figure>

### 2. Enter how many to generate

Fill in the number of wallets under **Number of wallets**; there is no cap for a single run.

### 3. Click Generate

Click **Generate**. Key pairs are created in the page with local randomness along the same secp256k1 path TronWeb uses, and nothing is uploaded to a server. While it runs, the page shows "Generating... x / total" with a progress bar; on a large run you can click **Stop** at any point and the wallets already generated are kept. When it finishes, the table lists the address and private key of every wallet.

<figure><img src="../.gitbook/assets/en-tron2-wallet-result.png" alt="Generated wallets"><figcaption><p>Generated wallets; the private keys are masked in this screenshot</p></figcaption></figure>

### 4. Export or copy

* **Download**: click **Download** to export the whole result as XLSX, with two columns, address and private key.
* **Copy a single address**: click the address cell in a row to copy just that address.

### 5. Store it offline

The export is plain text, so treat it like cash: keep it on an offline device, don't send it through chat apps or cloud drives, and only import the wallets you are about to use.

{% hint style="warning" %}
The server stores nothing about these wallets. If the exported file is lost or leaks, it cannot be recovered or revoked, so back it up before you use the wallets.
{% endhint %}

## Results and notes

* Addresses and private keys are generated in your browser. The platform never receives a private key.
* The exported XLSX is plain text with an address column and a private key column; holding the file means holding the assets in those addresses.
* New wallets start at 0 TRX and 0 energy. Send TRX in first to transfer or to pay service fees.
* There is no per-run cap; larger runs are slower and use more memory, so split them up if the page starts to lag.
* Progress is shown while generating and you can stop at any time. Wallets already generated are kept and can still be exported.
* Disconnect from the internet while generating, and move the file offline as soon as it is done.

## FAQ

### Q: Do the wallets really belong to me?

**A:** Yes. The key pairs are created in your browser and never leave it; whoever holds the exported file controls the assets in those addresses.

### Q: Can I recover the export if I lose it?

**A:** No. The server stores nothing about these wallets, so losing the file means losing the wallets.

### Q: Do new wallets come with a balance?

**A:** No. A new wallet has 0 TRX and 0 energy, and you need to send TRX in before it can transfer.

### Q: How many can I generate in one run?

**A:** There is no cap. Bigger runs are slower and use more memory, so split them into batches if the page starts to lag.

### Q: Are private keys uploaded to the server?

**A:** No. Key pairs are generated locally in the page. The platform servers take no part and store no private keys.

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
