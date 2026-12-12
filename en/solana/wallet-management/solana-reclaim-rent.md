---
description: Close the token accounts in your wallet and reclaim their rent; the service fee is 5% of what you reclaim.
---

# Solana reclaim rent

**[Open the tool](https://sol.gtokentool.com/en/walletManagement/rentRecovery)** <!-- tool-cta -->

On Solana, every token account locks about **0.00204 SOL** of rent. GTokenTool's **rent reclaim** tool scans for token accounts that are empty or no longer needed, closes them, and returns the rent to your wallet. Token-2022 is supported. The page has two modes, **Current wallet** and **Batch import wallets**; for the batch workflow see [batch rent reclaim](solana-batch-rent-reclaim.md).

The service fee is **5%** of what you reclaim, about **0.0001 SOL** per account. Your wallet balance has to be above **0.001 SOL** to reclaim (that covers the network fee).

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=uTVSuehvnR8" %}

## Before you start

1. A Solana wallet ([install Phantom](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
2. A wallet that has received tokens before, so it holds empty or closable accounts.
3. At least about **0.001 SOL** in the wallet for the network fee.
4. Set the network to **Mainnet**. The screenshots here may show "Connect" without a real connection; connect and pick mainnet when you run it.

## Steps

### 1. Open rent reclaim and connect your wallet

Open [https://sol.gtokentool.com/en/walletManagement/rentRecovery](https://sol.gtokentool.com/en/walletManagement/rentRecovery)

Choose **Solana Mainnet** and click **Connect**. You land on the **Current wallet** tab.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-top.png" alt="Rent reclaim, current wallet"><figcaption><p>Current wallet tab on the Close Accounts - Reclaim SOL page</p></figcaption></figure>

### 2. Read the safety notice and filter accounts

Open **Safety notice, read this first** before anything else:

1. Reclaiming an empty account generally changes nothing, so take the rent.
2. Reclaiming a **non-empty account** burns the token or NFT first and then closes the account, so make sure it holds nothing of value.
3. The amount you get back comes from closing the account itself, not from how many tokens it holds (1 token or 100,000, the rent is the same).
4. The estimate may differ slightly from the actual payout; the transaction is what counts.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-safety-notice.png" alt="Safety notice"><figcaption><p>The Safety reminder, must read! popover</p></figcaption></figure>

Filter with **All / Empty accounts**, then **Select all** or tick items one by one. Turn on **Reclaim empty accounts** to close empty ones in the same run.

### 3. Confirm and sign the reclaim

Check **Estimated reclaim** and the number of accounts to close, start the reclaim with the page button, and confirm in your wallet. The fee line shows the 5% service fee for this transaction.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-list.png" alt="Token list and reclaim empty accounts"><figcaption><p>Token List and the Close Vacant Account toggle</p></figcaption></figure>

{% hint style="danger" %}
Burning a non-empty account can't be undone. Check once more that the list holds no tokens or NFTs you still want.
{% endhint %}

### 4. When you need a batch of private keys

Switch to the **Batch import wallets** tab (the URL becomes `rentRecovery?mode=batch`); the workflow is in the batch guide. You can also start from the [batch entry point](https://sol.gtokentool.com/en/walletManagement/batchRentRecovery), which redirects to the batch mode of the same page.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-batch-mode.png" alt="Batch import wallets tab"><figcaption><p>Switched to the Imported wallets mode on the same page</p></figcaption></figure>

## Results and notes

* The page reports success and your SOL balance rises; verify the transaction on [Solscan](https://solscan.io).
* Each closed account returns about **0.00204 SOL**, of which about 5% is the service fee.
* Rules for USDC and similar tokens follow the batch mode page; in current-wallet mode, go by the accounts the list offers.

## FAQ

### Q: What is Solana account rent

**A:** Every token account has to lock some SOL to exist; closing the account releases that rent.

### Q: What's the difference between an empty and a non-empty account

**A:** An empty account holds a zero balance, so closing it just returns the rent. A non-empty account has its balance destroyed first, and that can't be undone.

### Q: Why does it say my balance is too low

**A:** The wallet needs more than about 0.001 SOL for the network fee. Send a little SOL in and try again.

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
