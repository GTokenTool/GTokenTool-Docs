---
description: Batch-generate Sui wallets - addresses and private keys are created locally and exported to Excel.
---

# Batch-generate Sui wallets

**[Open the tool](https://sui.gtokentool.com/en/walletManagement/batchCreateWallet)** <!-- tool-cta -->

Generating a pile of Sui wallets by hand takes forever, and backing up every mnemonic is worse. GTokenTool's batch wallet generator just asks how many you want: it creates the addresses and private keys in your browser and exports them to an Excel sheet you can feed into batch transfer or market-making tools.

Generation happens entirely in your browser. Nothing goes through a server, and there's no fee.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Before you start

1. A computer you trust. Disconnecting from the network before you generate is a good idea.
2. Use Chrome, Edge, or another mainstream browser to open [https://sui.gtokentool.com](https://sui.gtokentool.com/).
3. The tool doesn't need a wallet connection and doesn't spend SUI.
4. Export the Excel file and back up the keys offline straight away; wallets you didn't export can't be recovered after a refresh.

## Steps

### 1. Open the batch create wallet page

Open [https://sui.gtokentool.com/en/walletManagement/batchCreateWallet](https://sui.gtokentool.com/en/walletManagement/batchCreateWallet)

<figure><img src="../.gitbook/assets/en-sui3-wallet-batch-form.png" alt="Batch create wallet page"><figcaption><p>Generate wallets: enter how many you need</p></figcaption></figure>

### 2. Enter a count and generate

Enter how many wallets you need and click **Generate wallets**. Your browser creates the addresses and private keys locally and lists them in the table below.

<figure><img src="../.gitbook/assets/en-sui3-wallet-batch-generated.png" alt="Generated wallets"><figcaption><p>3 wallets generated: address and private key list, then export to Excel</p></figcaption></figure>

### 3. Export to Excel and back up

Click **Export to Excel** to save the addresses and private keys locally. Back the file up offline; don't upload it to cloud storage or a chat app.

## Results and notes

* Batch-generating wallets is a free public tool: **no fee**.
* The private keys are used only for generation and later imports. Everything happens in your browser, and the platform doesn't store them.
* Treat generated wallets as temporary and don't keep core assets in them.
* Wallets you didn't export can't be recovered after a refresh or after you close the page, so export a backup first.
* Once you've imported them into batch transfer, the volume bot, or another tool, run a small test first.

## FAQ

### Q: Are the wallets generated locally?

**A:** Yes. The browser creates the addresses and private keys, with no server involved. Going offline is still worth doing, on a device you trust.

### Q: What format are the exported private keys in?

**A:** The sheet has two columns, wallet address and Base64 private key, and imports straight into this platform's batch tools.

### Q: Is batch-generating wallets safe?

**A:** Generation happens locally and the platform doesn't store keys, so the risk mostly comes from your device and how you handle the keys. Use a dedicated machine, export right away, keep the file offline, and never screenshot or forward a private key.

## Connect with GTokenTool

* **Telegram community**: [join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [follow us for updates](https://x.com/gtokentool)
* **Docs**: [read the GitBook docs](https://docs.gtokentool.com/)
* **Open source**: [visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
