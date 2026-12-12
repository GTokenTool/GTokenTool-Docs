---
description: Batch-generate TON V4R2 wallet addresses and private keys in your browser, then export them to Excel.
---

# Batch-generate wallets on TON

**[Open the tool](https://ton.gtokentool.com/send?tab=2)** <!-- tool-cta -->

The batch wallet generator creates many TON wallet addresses and private keys at once: enter a count, click **Generate wallets**, and the keypairs are created locally in your browser. Progress updates live, you can stop at any point, and the whole result exports to Excel. It is meant for preparing burner wallets before batch transfers or batch sweeps.

There is no 500 cap on the count. Generating again replaces the current table with a new batch rather than adding to it. New wallets start at 0 TON, so you need to send TON in before they can make a transaction.

## Before you start

1. Disconnect from the network before generating, to reduce the risk of private keys being exposed while online.
2. Decide how many to generate. There is no fixed cap, but try a small batch first; for a few thousand, generate them in several rounds and export each round.
3. Have an offline place to save the file (a USB drive, an offline computer, and so on). The exported Excel is plain text.
4. Understand that the export file is control over the wallets: whoever has the file can move the assets in those addresses.

## Steps

### 1. Open the batch wallet page

Open the page: [https://ton.gtokentool.com/send?tab=2](https://ton.gtokentool.com/send?tab=2)

You don't need to connect a wallet; just enter a count and generate.

<figure><img src="../.gitbook/assets/en-ton2-batch-wallets-open.png" alt="Wallet generator"><figcaption><p>Wallet generator page with the Enter quantity field, the Generate wallet button and the empty WALLET / PRIVATE KEY table</p></figcaption></figure>

### 2. Enter how many to generate

In **Count**, enter how many wallets you want. There is no 500 cap, and the more you generate, the longer it takes.

<figure><img src="../.gitbook/assets/en-ton2-batch-wallets-count.png" alt="Enter a count"><figcaption><p>The Enter quantity field filled with the number of wallets to generate</p></figcaption></figure>

### 3. Click Generate wallets

After you click **Generate wallets**, the page shows "Generating x / total" with a progress bar, and the table updates every 25 wallets. You can click **Stop** at any time; wallets already generated are kept.

<figure><img src="../.gitbook/assets/en-ton2-batch-wallets-progress.png" alt="Generation progress"><figcaption><p>GENERATING progress bar with the counter, the Stop button and the wallet table below</p></figcaption></figure>

When it finishes, the table lists each wallet's address and private key (mnemonic). Next, export to Excel.

### 4. Export to Excel and save it offline

Click **Export Excel** to export everything generated so far. The file contains addresses and private keys in plain text, so keep it offline, not in cloud storage, chat history or a public repo.

If you are about to generate another batch, export the current one first; a new batch replaces the table rather than adding to it.

<figure><img src="../.gitbook/assets/en-ton2-batch-wallets-export.png" alt="Export Excel"><figcaption><p>The Export Excel button next to the generated WALLET and PRIVATE KEY table</p></figcaption></figure>

## Results and notes

* Addresses and private keys showing in the table, with the Excel export working, means generation is done.
* There is no fixed cap on the count. Generating again replaces the current table rather than adding to it, so with large counts work in rounds and export each round first.
* Private keys are generated and stored locally only; the page never uploads them. Even so, generate with the network off and keep the export file on an offline device.
* New wallets hold no TON and have no on-chain account yet, so you need to send TON in before they can send transactions or collect assets.

## FAQ

### Q: Do I really own the wallets this generates?

**A:** Yes. The private keys are generated locally in your browser, and whoever holds a private key controls that wallet. The platform does not store your private keys.

### Q: Can I recover the wallets if I lose the export file?

**A:** No. The export file is the only way to restore these wallets; without it they are gone, so back it up offline.

### Q: How many can I generate at once?

**A:** There is no 500 cap; how many you can actually generate depends on your browser and device. Try a small batch first, then generate a few thousand in several rounds and export each round to Excel.

### Q: Do the new wallets have a balance?

**A:** No. They start at 0 TON, so you need to send TON from another wallet before they can make a transaction.

### Q: Are the private keys uploaded to a server?

**A:** No. Generation happens locally in your browser and the keys are never uploaded. The export file is plain text, though, so look after it.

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
