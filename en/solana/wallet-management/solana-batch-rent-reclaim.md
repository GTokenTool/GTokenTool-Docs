---
description: Close accounts and reclaim rent in bulk in the Batch import wallets mode of the rent reclaim page; 5% service fee.
---

# Solana batch rent reclaim

**[Open the tool](https://sol.gtokentool.com/en/walletManagement/rentRecovery?mode=batch)** <!-- tool-cta -->

Batch rent reclaim is the **same tool** as current-wallet rent reclaim, on a different tab. The batch entry point redirects to:

[https://sol.gtokentool.com/en/walletManagement/rentRecovery?mode=batch](https://sol.gtokentool.com/en/walletManagement/rentRecovery?mode=batch)

(`/walletManagement/batchRentRecovery` also redirects to the address above.)

In this mode you import private keys for many wallets and scan and close idle accounts in one run. The service fee is still **5%** of what you reclaim. The page notes that each address needs about **0.00001 GAS** and a balance above **0.001 SOL** to reclaim; it **recommends a payer wallet** that covers GAS for the rest. **USDC is never reclaimed.**

## Video tutorial

{% embed url="https://youtu.be/gRyFP1W362k" %}

## Before you start

1. A Solana wallet ([install Phantom](../auxiliary-tutorial/phantom-wallet-setup-guide.md)), to connect and optionally pay gas.
2. The private keys of the wallets to reclaim from, one per line, or a file you can upload.
3. Enough SOL in the payer wallet or in each target wallet (the payer is recommended).
4. Set the network to **Mainnet**. The screenshots here may not show a live connection; pick mainnet when you run it.

## Steps

### 1. Open batch mode

Open [https://sol.gtokentool.com/en/walletManagement/batchRentRecovery](https://sol.gtokentool.com/en/walletManagement/batchRentRecovery)

Make sure you've landed on the **Batch import wallets** tab. The title still reads "Close accounts - reclaim Solana", and the subtitle describes closing idle accounts in bulk and getting the rent back.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-top.png" alt="Batch rent reclaim form"><figcaption><p>Imported wallets mode: service fee, Import Wallet, and Close All Accounts</p></figcaption></figure>

You can also switch tabs from the [reclaim rent](solana-reclaim-rent.md) page.

### 2. Import wallets

Click **Import wallet** and choose **Local wallet helper** or **Manual wallet import**. For a manual import, paste keys one per line or upload a file; duplicates are removed. You can tick **Also save to local wallet helper**.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-import-modal.png" alt="Batch import dialog"><figcaption><p>The Import Wallet dialog, one private key per line</p></figcaption></figure>

{% hint style="warning" %}
Private keys only sign locally. After using a feature that takes your keys, switch to a new wallet soon; don't skip it because it's a hassle.
{% endhint %}

After importing, you can see each wallet's address, all accounts, empty accounts, reclaimable SOL, status, and balance. Click **Refresh wallets** to rescan.

### 3. Choose what to close

Empty accounts are handled by default. Turn on **Close all accounts** and every account found gets closed: **non-empty accounts have their tokens burned first**, so it isn't limited to the empty ones. Make sure nothing of value is in there before you enable it.

### 4. Payer for gas and destination (recommended)

Turn on **Payer gas (recommended)** to have a well-funded wallet pay the GAS each address needs.

**Destination address** sends the reclaimed SOL to a specific address; leave it empty and each account returns to its own wallet. You can also pick **Current wallet**.

### 5. Confirm the reclaim

Check the summary (total accounts, reclaimable SOL, how many are selected, and so on), click **Reclaim**, and sign. When it finishes, click **Refresh wallets** to check the status.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-list.png" alt="Batch wallet list"><figcaption><p>Wallet List: address, account counts, available SOL, and status</p></figcaption></figure>

{% hint style="danger" %}
1. Closing a non-empty account burns its tokens or NFTs, and that can't be undone.
2. The payout doesn't depend on how many tokens an account holds, only on the rent released by closing it.
3. Estimates can differ slightly from the actual result.
4. Each address needs about 0.00001 GAS and a balance above 0.001 SOL; a payer wallet is recommended.
5. USDC is never reclaimed.
{% endhint %}

## Results and notes

* The status updates and SOL arrives (to the original address or the destination you set); verify on [Solscan](https://solscan.io).
* Service fee 5%; the **Fee** line on the page is the final word.
* It uses the same close-account logic as current-wallet mode, just with many private keys at once.

## FAQ

### Q: Can I have all the rent sent to one address

**A:** Yes. Fill in **Destination address**. Leave it empty and each account returns to its own wallet.

### Q: Can I reclaim from wallets that hold no SOL

**A:** Yes, if you turn on the gas payer and that wallet covers the network fee. Make sure the payer has enough balance.

### Q: How is this different from current-wallet rent reclaim

**A:** They're two tabs of the same page. Current-wallet mode handles the connected wallet; batch mode takes many private keys in one run.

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
