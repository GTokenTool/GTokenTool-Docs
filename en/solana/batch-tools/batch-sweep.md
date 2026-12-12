---
description: "Solana batch sweep: pull SOL or tokens out of many wallets into a single receiving address."
---

# Batch sweep

**[Open the tool](https://sol.gtokentool.com/en/batchTool/gather)** <!-- tool-cta -->

GTokenTool's batch sweep tool moves SOL or SPL tokens from **many wallets** into **one receiving address**. Import the wallets you want to sweep, choose **Send all / Collect amount / Keep balance**, and run the batch instead of transferring wallet by wallet.

The service fee is **0.0005 SOL per address**, counted on the addresses actually collected. Per the page notes, one transaction packs roughly **8** SOL wallets or **5** token wallets; the prompts you see before submitting are the final word.

## Video tutorial

{% embed url="https://youtu.be/i-dLoyQJiQg" %}

## Before you start

1. A Solana wallet ([install Phantom](../auxiliary-tutorial/phantom-wallet-setup-guide.md)), used to connect the page and check results.
2. The private keys of the wallets to sweep (or wallets already saved in the **local wallet helper**), and the final receiving address.
3. A little SOL in each sending wallet for the network fee. The service fee is charged per collected address.
4. Set the network to **Mainnet**. The screenshots here may still show "Connect"; connect and pick mainnet when you run it.
5. Before importing keys, set aside small wallets to use for collection. Keys only sign in the front end and are never uploaded, but the security of your device and environment is on you.

## Steps

### 1. Open the batch sweep page

Open [https://sol.gtokentool.com/en/batchTool/gather](https://sol.gtokentool.com/en/batchTool/gather)

Pick **Solana Mainnet** in the top right and click **Connect** if you want to connect a wallet.

<figure><img src="../../.gitbook/assets/en-solliq-gather-form-top.png" alt="Top of the Wallet Sweeper page"><figcaption><p>Wallet Sweeper: collection settings, notes and the wallet list</p></figcaption></figure>

### 2. Set the destination and the token

* **Destination address**: where the collected assets land. Check it carefully.
* **Token mint**: the address of the token to collect; **leave it empty to collect SOL**. Token-2022 (including transfer-fee tokens) is supported, per the notes on the page.

### 3. Import the wallets

Click **Import wallet** in the wallet list. You can choose:

* **Local wallet helper**: use wallets already saved on this device
* **Manual import**: paste or upload private keys, one per line

<figure><img src="../../.gitbook/assets/en-solliq-gather-import-menu.png" alt="Import Wallet menu"><figcaption><p>The Import Wallet menu: Local Wallet Assistant or Manually Import Wallet</p></figcaption></figure>

The first time you import manually, the page shows a security notice: keys are used locally for signing only and are never saved by the platform. A browser environment still carries risk, so use dedicated small wallets and check that you're on the official site.

<figure><img src="../../.gitbook/assets/en-solliq-gather-import-safety.png" alt="Safety notice before importing private keys"><figcaption><p>The safety notice shown before importing private keys</p></figcaption></figure>

In the import dialog, paste the keys or upload a file, choose whether to also save them to the local wallet helper, then confirm the import.

<figure><img src="../../.gitbook/assets/en-solliq-gather-import-dialog.png" alt="Manual wallet import dialog"><figcaption><p>The Import Wallet dialog for pasting private keys one per line</p></figcaption></figure>

After importing, the list shows addresses and SOL balances. Use **Refresh** to update balances and delete to drop wallets you don't need.

### 4. Choose how to collect

Under **Collection mode**, pick one option (the modes conflict, so don't set two):

* **Send all / Collect all**: move as much of the available token (or SOL) balance as possible
* **Collect amount**: send a fixed amount from each wallet
* **Keep balance**: leave a set amount in each wallet and send the rest

<figure><img src="../../.gitbook/assets/en-solliq-gather-mode-send-all.png" alt="Select Collection Method, Send All switched on"><figcaption><p>Select Collection Method: Send All switched on</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solliq-gather-mode-collect-amount.png" alt="Select Collection Method, Collection Amount switched on"><figcaption><p>Select Collection Method: Collection Amount switched on, with the amount each wallet sends (fee 0.0005 SOL per address)</p></figcaption></figure>

### 5. Select wallets and run the collection

Tick the wallets you want to include and click **Collect**. The tool asks you to confirm the destination once more: **on-chain transfers can't be reversed, so check it carefully**. Wait for the run to finish, then refresh to see whether the balance reached the destination.

{% hint style="warning" %}
Confirm the destination before you run. Keys are only used in the front end for signing; if that worries you, test with a new wallet and a small amount before running the batch.
{% endhint %}

## Results and notes

* The balances in the list drop, the destination balance rises, and the transactions show on Solscan. That means the collection worked.
* The fee is **0.0005 SOL per address**; a transaction packs roughly 8 SOL wallets or 5 token wallets, as the page states.
* A sending wallet without enough SOL for the network fee may fail. Top it up and retry the failed addresses.

## FAQ

### Q: Why did some addresses fail to collect

**A:** Usually the wallet didn't have enough SOL for the network fee, or the network was congested. Send a little SOL to the failed wallets, refresh, and try again.

### Q: Does the platform save my private keys

**A:** No. Signing happens in the front end and the platform doesn't store keys. Still use dedicated small wallets and check that the URL is the official site.

### Q: Can I collect Token-2022 tokens

**A:** Yes, the page supports Token-2022, including transfer-fee tokens. The notes next to the form are the final word on compatibility.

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
