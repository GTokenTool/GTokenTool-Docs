---
description: Generate multiple brand-new EVM wallets (address + private key) in your browser at once, then copy them or download a CSV.
---

# Batch-generate wallets

**[Open the tool](https://www.gtokentool.com/en/wallet/generate?chainId=56)** <!-- tool-cta -->

Batch wallet generation gives you a batch of brand-new addresses in one run. Each one has its own private key and address, and you can copy the whole batch or download it as a spreadsheet to use later. Everything happens in your browser: no wallet connection, no on-chain transactions, no fee. The trade-off is that the keys are created only on this device, the page offers no encryption, so export them the moment they exist.

## Before you start

1. A wallet tools page: [https://www.gtokentool.com/wallet/generate?chainId=56](https://www.gtokentool.com/wallet/generate?chainId=56).
2. Decide how many wallets you need: whole numbers of 1 or more, with no cap on the page. A very large number makes a very long table, so generate in batches.
3. Have somewhere offline to store them: a local folder or a password manager. Never send private keys through a chat app.
4. These are freshly generated hot wallets, so only put funds you need right now in them. Generating is free; you only need gas once you send coins to the addresses.

## Steps

### 1. Enter how many wallets to generate

Open the page and enter a number in **Generate amount** on the Batch-generate wallets card. The field only accepts whole numbers, 1 or more. If it is empty or set to 0, a red message appears and **Generate** is blocked.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-form.png" alt=""><figcaption><p>Enter the number of wallets; before you generate, **Copy all** and **Download private key table** are greyed out</p></figcaption></figure>

### 2. Generate, then take the addresses and private keys

Click **Generate** and your browser creates that many wallets locally. Each row shows an address and its private key, with **Copy private key** on the right. The keys never touch a server, so the speed depends only on your device.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-result.png" alt=""><figcaption><p>Results: one wallet per row, address on top and private key below (keys are redacted in this screenshot)</p></figcaption></figure>

### 3. Export a backup

Export right away. There are two ways:

* **Copy all**: copies every wallet to your clipboard, one row per wallet, as `private key,address`.
* **Download private key table**: downloads `wallets-N.csv` with the header `private key,address`. Double-click it in Excel or WPS and you get two columns.

A toast confirms the copy or the download. The results live only in the current page: refresh it or close it and the list is gone, so export first and do everything else after.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-toast.png" alt=""><figcaption><p>The toast after you click **Copy all**</p></figcaption></figure>

There is also a security note at the bottom of the page making the same point: keys are generated locally and never uploaded, but a key kept on this device is a key exposed on this device.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-security.png" alt=""><figcaption><p>Security note at the bottom of the page</p></figcaption></figure>

## Results and notes

* Generating is the only time you get the private keys; the platform does not store them. Refresh or close the page and the list is gone for good, so export on the spot.
* There is no password or encryption option: both the copied text and the CSV are plain text. Do not put them in a synced folder or send them over a chat app.
* No wallet connection, no fee, no on-chain transactions. You only need gas when you send coins to these addresses.
* Every wallet is a standard EVM wallet: the same private key works on BNB Chain, Ethereum, Base, Arbitrum, and other EVM chains, and imports straight into MetaMask.
* There is no limit on the number, but a huge batch makes a huge table. Generating in batches is easier to manage.
* If the new addresses will claim tokens or run bots, test with a small amount first, confirm the key imports and the backup works, then move real funds.

## FAQ

### Q: Does generating wallets cost anything?

**A:** No. It runs locally in your browser, sends no transaction, and carries no platform service fee.

### Q: Are private keys uploaded to a server?

**A:** No. Keys are generated and displayed only on your machine, and the browser saves the export file straight to your device.

### Q: Do the wallets survive a page refresh?

**A:** No. The results exist only on the current page and are cleared when you refresh or close the tab, so use **Copy all** or **Download private key table** right after generating.

### Q: Can I import the wallets into MetaMask?

**A:** Yes. They are standard EVM wallets, so import them with the private key; there is no difference from a wallet you created by hand.

### Q: Which chains are supported?

**A:** One private key works on every EVM chain: BNB Chain, Ethereum, Base, Arbitrum, Polygon, and more. You never need to generate per chain.

### Q: How many wallets can I generate at once?

**A:** The only limit is a minimum of 1; there is no maximum. In practice the longer the table, the harder it is to check, so batches of a few dozen to a few hundred work well: export one batch, then generate the next.

## Connect with GTokenTool

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
