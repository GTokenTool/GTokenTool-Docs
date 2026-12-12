---
description: "Solana multi-sender: several sending wallets matched row by row to several recipients."
---

# Multi-sender

**[Open the tool](https://sol.gtokentool.com/en/batchTool/batchTransfer/ManyToManyTransfer)** <!-- tool-cta -->

GTokenTool's multi-sender moves assets from **many sending wallets to many recipients**: the private key on row N sends to the address on row N. Each pair signs and pays for itself, which suits moving funds between a set of accounts. You can pair it with [batch transfer](solana-batch-transfer.md) (one to many) and then run [batch sweep](batch-sweep.md) when you want the funds back in one place.

The service fee is **0.001 SOL per pair**, paid by **the sending wallet in that pair** (the network fee is on top).

## Video tutorial

{% embed url="https://youtu.be/vBxTNOHb1wE" %}

## Before you start

1. A Solana wallet ([install Phantom](../auxiliary-tutorial/phantom-wallet-setup-guide.md)), used to connect the page if it asks for a connection.
2. The **private key of each sending address**, plus the **recipient** it maps to. Row order has to line up: private key on row N goes to recipient on row N.
3. Enough SOL in every sending wallet to cover the **0.001 SOL** service fee, the network fee, and the assets being sent.
4. Set the network to **Mainnet**. The screenshots here may show "Connect" without a real connection; pick mainnet when you actually run it.
5. Imported private keys only sign in the front end and are never uploaded. Still use small dedicated wallets and check you're on the official site.

## Steps

The page runs in three stages: **Prepare → Confirm → Send**. Step 1 below has a screenshot from the current platform; steps 2 and 3 were written from the live page copy and have no new screenshots, so follow the form in front of you.

### 1. Open the page and fill in "Prepare"

Open [https://sol.gtokentool.com/en/batchTool/batchTransfer/ManyToManyTransfer](https://sol.gtokentool.com/en/batchTool/batchTransfer/ManyToManyTransfer)

Pick **Solana Mainnet** in the top right. In **Prepare**, fill in:

* **Token address**: the mint of the token you're sending; **leave it empty to send SOL**
* **From addresses (private keys)**: one private key per line; you can upload a file, or clear the box and start over
* **To addresses**: one public address per line, matched row by row with the keys on the left

Check that both sides have the same number of rows and that no address is wrong, then click **Next**. The bottom of the page shows a fee of about **0.001 SOL**, counted per pair.

<figure><img src="../../.gitbook/assets/en-solliq-m2m-prepare.png" alt="Many-to-Many Batch Send, Prepare step"><figcaption><p>Many-to-Many Batch Send: step 1, Prepare</p></figcaption></figure>

### 2. "Confirm": set amounts and interval

On **Confirm** the page summarizes the token, the number of pairs, and the estimated fee. Here you set:

**Amount (pick one):**

* **Fixed amount**: the same amount for every pair
* **Full balance**: send the available balance of that token (or SOL)
* **Keep a fixed amount**: leave a set amount behind and send the rest
* **Random range**: random between a minimum and maximum
* **Custom amount**: set the amount for each pair individually

**Interval (optional):**

* **No interval**: send concurrently where possible
* **Fixed / random interval**: send **in sequence** with a delay, which avoids a burst of requests

Refresh the balances and confirm each sending wallet holds enough, then click through to the next step.

{% hint style="warning" %}
On-chain transfers can't be reversed. A wrong recipient means the assets are gone, so check every row before you send.
{% endhint %}

### 3. "Send" and check the results

Run the transactions on the **Send** step. The more pairs you have, the longer it takes, so don't refresh the page while it runs. When it finishes you can see the status and transaction hash of each pair; paste the hash into [Solscan](https://solscan.io) to verify.

{% hint style="info" %}
Private keys are used locally for signing only; the platform never collects or uploads them. No one from GTokenTool will ever ask you for a private key. Use a small dedicated wallet, and mind your surroundings when you copy keys.
{% endhint %}

## Results and notes

* A successful status with a hash the explorer can find means that pair is on-chain.
* The fee is **0.001 SOL per pair**, paid by the sending wallet for that pair. If any sending wallet runs short of SOL, its pair fails.
* No interval sends concurrently; an interval sends in sequence. The exact control labels are the ones on the page (steps 2 and 3 have no new screenshots here).

## FAQ

### Q: How do the keys and recipients line up

**A:** By row: the key on row N sends to the recipient on row N. Both sides should have the same number of rows.

### Q: Can each pair send a different amount

**A:** Yes. Use **Custom amount**, or **Random range** to generate different values.

### Q: Are private keys safe

**A:** They only sign in the front end and are never saved to a server. Still use a dedicated small wallet and confirm you're on the official site.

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
