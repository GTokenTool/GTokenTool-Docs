---
description: "Solana batch transfer: send SOL or SPL tokens to many addresses in one go."
---

# Batch transfer

**[Open the tool](https://sol.gtokentool.com/en/batchTool/batchTransfer)** <!-- tool-cta -->

GTokenTool's batch transfer tool sends SOL or SPL tokens from **one wallet** to many addresses: fill in the token, then paste or upload recipients and amounts, confirm, and sign batch by batch. It fits airdrops, reward distribution, and topping up a set of addresses.

The service fee is **0.004 SOL per transaction**. One SOL transaction carries up to **19** addresses and one SPL token transaction up to **8**; past that, the tool splits the work into several transactions, so you sign more than once.

## Video tutorial

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## Before you start

1. A Solana wallet ([install Phantom](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
2. The SOL or SPL token you want to send, plus the list of recipients.
3. Enough SOL in the wallet to cover the network fee on top of the service fee. If a recipient is a brand-new address, sending SOL also locks about **0.001 SOL** of rent for its account.
4. Set the network to **Mainnet**. The screenshots here may say "Connect" without a real connection; in practice, connect your wallet and pick mainnet.

## Steps

### 1. Open batch transfer and connect your wallet

Open [https://sol.gtokentool.com/en/batchTool/batchTransfer](https://sol.gtokentool.com/en/batchTool/batchTransfer)

Pick **Solana Mainnet** in the top right, then click **Connect**. Once connected, the confirmation panel shows your balance and other details.

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-form.png" alt="Batch Send page: transfer asset, wallet list and summary"><figcaption><p>Batch Send: transfer asset, wallet list and summary</p></figcaption></figure>

### 2. Choose the asset

Enter the token mint under **Transfer asset**; **leave it empty to send SOL**. The matching balance appears once you fill it in. SPL Token-2022 transfer-fee tokens are supported.

The page notes that a new address needs about **0.001 SOL** of rent the first time it receives SOL, and suggests sending more than **0.002 SOL** to a new address so it isn't left with too little to transact.

### 3. Enter recipients and amounts

Fill in the **Recipients** box one entry per line, in this format:

```
address,amount
```

You can also paste addresses only and use **Autofill amounts** to fill in the values. The box supports:

* **Upload file**: import a list of addresses, or of `address,amount` pairs
* **Clear**: empty the box
* **+ Random address**: add a sample random address (swap in real recipients before an actual transfer)

Duplicate addresses are removed and the remaining count is shown. The **Confirm** panel on the right totals what the transfer needs, your balance, and the number of addresses.

### 4. Autofill amounts (optional)

Click **Autofill amounts** and pick one:

* **Same amount**: every address gets the same value
* **Random in range**: each address gets a random amount between the minimum and maximum

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-same.png" alt="Fill amount with one amount for every address"><figcaption><p>Fill amount: Same amount for all</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-range.png" alt="Fill amount with a random range"><figcaption><p>Fill amount: Random within range</p></figcaption></figure>

### 5. Review and send

Once the summary on the right looks right, click the send button next to **Connect** (it sends the transaction once connected). Your wallet asks for approval; sign each batch.

* SOL: up to 19 addresses per transaction
* SPL: up to 8 addresses per transaction

When you have more addresses than one transaction allows, you sign several batches. The page reports the result when they all finish.

{% hint style="info" %}
Private keys stay in the front end and signing happens there too; the platform never stores your keys. If you'd rather be careful, run it from a new wallet holding a small amount.
{% endhint %}

## Results and notes

* The page reports success, and you can look up the transaction hash or the recipient on [Solscan](https://solscan.io). That means the batch is on-chain.
* Fees and limits are as stated at the bottom of the page (currently 0.004 SOL per transaction; 19 addresses for SOL, 8 for SPL).
* A new recipient locks rent when it receives SOL; too small an amount can leave it unable to send transactions afterwards.

## FAQ

### Q: Can each address get a different amount

**A:** Yes. Enter `address,amount` line by line, or let **Random in range** fill in different values.

### Q: How do I import recipients

**A:** Paste them in, or click **Upload file**. Both a plain address list and the `address,amount` format work.

### Q: The addresses and balance look right, so why did it fail

**A:** Usually a node or network hiccup. Switch nodes, refresh, and retry; also check the SOL balance covers both the service fee and the network fee.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [follow us for updates](https://x.com/gtokentool)
* **Docs**: [read the GitBook docs](https://docs.gtokentool.com/)
* **Open source**: [visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
