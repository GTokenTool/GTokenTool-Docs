---
description: Sweep TON or Jettons from multiple TON wallets into one address.
---

# Batch sweep on TON

**[Open the tool](https://ton.gtokentool.com/collection)** <!-- tool-cta -->

The batch sweep tool moves TON or Jettons from multiple wallets into a single receiving address: paste the source wallets' mnemonics or private keys, set the destination and amount, and the tool signs and sends from each wallet locally. It is meant for pulling balances out of burner wallets back into your main wallet.

One page handles up to **200** wallets. Each wallet that collects successfully costs a **0.02 TON** platform service fee, and the network fee budget is about **0.001 TON per wallet**. Private keys live only in page memory for local signing and are never uploaded.

## Before you start

1. A TON address to receive the assets.
2. The mnemonics or private keys of the source wallets, one per line. Use temporary wallets set aside for collecting and never paste your main wallet's private key.
3. A little TON in each source wallet to pay the network fee; when collecting TON, the tool leaves a small gas reserve automatically.
4. The token's master contract address when collecting Jettons; leave it empty to collect TON.

## Steps

### 1. Open the batch sweep page

Open the page: [https://ton.gtokentool.com/collection](https://ton.gtokentool.com/collection)

Batch sweep doesn't need your main wallet connected: the assets come from the wallets you paste below, and you enter the receiving address separately.

<figure><img src="../.gitbook/assets/en-ton2-batch-collect-open.png" alt="Collection settings"><figcaption><p>Wallet sweeper: the Sweep settings card with Token contract address, Send to, Amount per wallet and Asset</p></figcaption></figure>

### 2. Set the collection target

* **Token contract address**: leave it empty to collect TON, or enter a Jetton master contract address to collect that token.
* **Collect to**: the address that receives the assets; every selected source wallet sends here.
* **Amount per wallet**: leave it empty to collect the **whole balance**, or enter a fixed amount.
* **Asset to collect**: shows whether the current selection is TON or a Jetton, along with the expected service fee.

When collecting TON, the platform service fee and network gas come out of the source wallets; with a full-balance collect, the last transaction takes the remaining balance, so the source wallets end at 0.

<figure><img src="../.gitbook/assets/en-ton2-batch-collect-target.png" alt="Set the collection target"><figcaption><p>Receiving address entered in Send to, with a fixed Amount per wallet and the service fee summary</p></figcaption></figure>

### 3. Import the source wallets

Paste the mnemonics or private keys under **Import source wallets**, one per line. The keys stay in page memory only, for local signing; they are not uploaded, written to disk or sent anywhere.

After importing, the page shows "N wallets detected" and "N wallets ready" and lists each address, wallet version and balance. The screenshot only captures the detection counts and the wallet list, with no mnemonic shown.

Freshly generated wallets may show **Not activated**: the first collect deploys and activates the wallet automatically, so the wallet needs enough TON for that deployment plus gas, and the page shows the minimum balance.

<figure><img src="../.gitbook/assets/en-ton2-batch-collect-wallets.png" alt="Import source wallets"><figcaption><p>Import source wallets: Recognized and Executable wallet counts above the list of addresses, wallet versions and balances</p></figcaption></figure>

### 4. Check the fees and start collecting

* **Service fee**: 0.02 TON per wallet that collects successfully;
* **Network fee budget**: about 0.001 TON per wallet;
* only wallets that collect successfully are charged, and addresses that fail are not billed.

Once the receiving address, the number of ready wallets and the total service fee all look right, click **Start collecting**. The tool signs and sends for each wallet in turn, and the page shows the result for each one when it finishes.

<figure><img src="../.gitbook/assets/en-ton2-batch-collect-ready.png" alt="Start collecting"><figcaption><p>The wallet list with the fee notice and the Sweep wallets button under Import source wallets</p></figcaption></figure>

## Results and notes

* A success status on the page and a higher balance at the receiving address means that wallet has finished collecting.
* One page handles up to 200 wallets; beyond that, work in several rounds.
* Each wallet that collects successfully costs 0.02 TON, with network gas on top; wallets that fail are not charged.
* After a full-balance TON collect the source wallets end at 0. To keep some gas, enter a fixed amount under **Amount per wallet**.
* Private keys are only used locally, but use dedicated temporary wallets and try a few wallets first.

## FAQ

### Q: Are the private keys uploaded?

**A:** No. The keys stay in page memory only, for local signing, and are never uploaded, written to disk or sent to a server.

### Q: Why did some wallets fail to collect?

**A:** The usual causes are not enough balance to cover the service fee and gas, an address or key in the wrong format, or network congestion. Fix the failing entries and run it again.

### Q: What is the 0.02 TON for?

**A:** It is the platform service fee for each wallet that collects successfully, with network gas on top. Wallets that fail are not charged.

### Q: Can I leave some balance in the source wallets?

**A:** Yes. Enter a fixed amount under **Amount per wallet** and the tool sends only that amount, leaving the rest in the source wallet.

### Q: Does collecting Jettons also move the TON out?

**A:** No, your TON is left alone, but each source wallet still needs TON to pay the network gas.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram group**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to change, suspend or cancel this announcement at any time and for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee regarding any virtual asset, product or promotion on this platform. Virtual asset prices are highly volatile and trading them carries substantial risk. **Invest with caution.**
