---
description: Move tokens from your connected wallet or imported wallets to a destination address; service fee about 0.001 SOL per wallet.
---

# Solana migrate assets

**[Open the tool](https://sol.gtokentool.com/en/walletManagement/migrateAssets)** <!-- tool-cta -->

GTokenTool's **asset migration** tool moves tokens out of source wallets into a destination address. It works with a **single wallet** (the connected one) and with **multiple wallets** (import them and migrate in one run). Useful when you switch wallets, collect funds, or isolate risk.

The page currently charges **about 0.001 SOL per wallet**. The help text says 0.001 SOL per token account migrated, and the page estimates 0.001 SOL per wallet. If the recipient has no token account yet, the sender also pays about **0.00204 SOL** of rent per account. This tool **doesn't close** empty token accounts and **doesn't refund** their rent.

## Before you start

1. A Solana wallet ([install Phantom](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
2. Enough SOL in the source wallet: service fee, network fee, and rent for any token accounts the recipient has to create.
3. The correct destination address. Check it more than once, because on-chain transfers can't be reversed.
4. Set the network to **Mainnet**. The screenshots here may show "Connect" without a real connection; connect and pick mainnet when you run it.

## Steps

### 1. Open the migration page and connect your wallet

Open [https://sol.gtokentool.com/en/walletManagement/migrateAssets](https://sol.gtokentool.com/en/walletManagement/migrateAssets)

Pick **Solana Mainnet** in the top right and click **Connect**.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-source.png" alt="Single wallet asset migration"><figcaption><p>Source wallets: Single Wallet or Multiple Wallets</p></figcaption></figure>

### 2. Single wallet: select assets and enter the destination

The default **Single wallet** mode scans the connected wallet. Click **Refresh list**, then **Select all** or tick items one by one. Turn on **Include SOL transfer** if you want SOL moved as well.

Enter the destination under **Enter destination address**. The footer totals the selected wallets, the number of tokens, and the estimated fee.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-list.png" alt="Token list"><figcaption><p>Token List: Refresh List, the Contains Transfer SOL toggle, and the empty state</p></figcaption></figure>

### 3. Multiple wallets: import first, then migrate (optional)

Switch to **Multiple wallets** and click **Import wallet**. You can choose:

* **Local wallet helper**
* **Manual wallet import**

For a manual import, paste private keys one per line or upload a file; duplicates are removed. You can also tick **Also save to local wallet helper**.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-multi-wallet.png" alt="Multiple wallet mode"><figcaption><p>Multiple Wallets mode: Import Wallet, then migrate in one run</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-menu.png" alt="Import wallet menu"><figcaption><p>Import Wallet menu: Local Wallet Assistant or Manually Import Wallet</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-modal.png" alt="Import wallet dialog"><figcaption><p>Import Wallet dialog: one private key per line, or upload a file</p></figcaption></figure>

{% hint style="warning" %}
Private keys are used locally for signing only. Once an operation that took your keys is done, switch to a new wallet; never paste keys into an environment you don't trust.
{% endhint %}

### 4. Check the fees and confirm the migration

When the destination and the selected assets look right, click the migrate button and approve the signature in your wallet. Actual network fees drift a little, so the on-chain result is what counts.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-receive.png" alt="Destination address and fees"><figcaption><p>Destination Wallet, the selected summary, and the fee line</p></figcaption></figure>

## Results and notes

* The assets show up at the destination on [Solscan](https://solscan.io), which means the migration worked.
* Fees are as stated at the bottom of the page (about 0.001 SOL per wallet; about 0.00204 SOL per ATA the recipient has to create, paid by the sender).
* Migration only moves assets around. It doesn't change any token contract permissions, and it doesn't close empty accounts or refund their rent. To get rent back, use [reclaim rent](solana-reclaim-rent.md).

## FAQ

### Q: Does migrating affect token permissions or airdrop eligibility

**A:** Generally no. It just moves your holdings to a new address, and the contract and its permissions stay as they were. As long as you haven't burned or sold, holder benefits follow the address.

### Q: Why is the estimate different from what I actually paid

**A:** Rent for token accounts the recipient lacks adds to the cost, and network fees fluctuate. Go by what the executed transaction shows.

### Q: Can it close empty accounts and get the rent back too

**A:** No, this tool doesn't close empty accounts. Do that on the reclaim rent page.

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
