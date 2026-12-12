---
description: Block and unblock on Sui - freeze or unfreeze accounts from the token management page.
---

# Block and unblock addresses on Sui

**[Open the tool](https://sui.gtokentool.com/en/Token/management)** <!-- tool-cta -->

The Sui token management page has freezing and unfreezing built in: open **Token management**, search for or select a token, then switch to the **Freeze account / Unfreeze account** tabs to add an address to or remove it from the blocklist. Global block and global unblock are there too, with no separate page.

This requires the token to have the blocklist feature enabled at launch and the managing wallet to hold the freeze authority. The platform fee is **1 SUI per transaction**, and you pay network gas on top.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Before you start

1. Install Sui Wallet (now called Slush): [Sui Wallet setup guide](sui-wallet-setup-and-usage.md).
2. Keep at least **2 SUI** in the wallet: 1 SUI for the fee plus enough for network gas.
3. The token must have had the **Blocklist** feature enabled at launch, and the connected wallet must hold the freeze authority.

## Steps

### 1. Open token management and connect a wallet

Token management: [https://sui.gtokentool.com/en/Token/management](https://sui.gtokentool.com/en/Token/management)

Check that the network in the top right is **Mainnet**, click **Connect wallet**, and use Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Connect wallet in the top right"><figcaption><p>Check Main in the top right, then click Connect</p></figcaption></figure>

### 2. Search for or select a token

Enter the token address under **Search token** and click **Search**, or just click the token under **My tokens**.

<figure><img src="../.gitbook/assets/sui-manage-freeze-pick.png" alt="Search for or select a token"><figcaption><p>Search for a token or pick one from My tokens</p></figcaption></figure>

### 3. Freeze an account (block an address)

Click the **Freeze account** tab and enter the address to block:

* **Block:** add the address to the blocklist
* **Global block:** stop every transfer of the token at once, useful for an emergency stop
* **Global unblock:** resume all transfers

<figure><img src="../.gitbook/assets/en-sui2-manage-freeze.png" alt="Token management actions"><figcaption><p>Freeze account tab in Token management</p></figcaption></figure>

Check the address, click the matching button, and confirm the transaction in the wallet popup (1 SUI fee).

### 4. Unfreeze an account (unblock)

Click the **Unfreeze account** tab, enter the address to unblock, click **Unblock**, and confirm in your wallet.

<figure><img src="../.gitbook/assets/en-sui2-manage-unfreeze.png" alt="Token management actions"><figcaption><p>Unfreeze account tab in Token management</p></figcaption></figure>

### 5. Check the result

When the action succeeds, the page shows a transaction hash. Click it to see the result on Suiscan.

## Results and notes

* Success shows a transaction hash, and the transaction can be found on Suiscan.
* A blocked address can't send or receive the token; unblocking restores normal transfers.
* Only tokens that had the blocklist enabled at launch, with a managing wallet holding the freeze authority, can do this.
* The fee is **1 SUI per transaction** (check the page), plus network gas. A global block and a single-address block are charged separately.

## FAQ

### Q: Where's the block entry?

**A:** Open **Token management**, select a token, and click the **Freeze account** or **Unfreeze account** tab. There's no separate page.

### Q: Why does it say I can't block?

**A:** The token must have had the **Blocklist** feature enabled at launch, and the connected wallet must hold the freeze authority. You need both.

### Q: Can I undo a block?

**A:** Yes. Switch to **Unfreeze account**, enter the address, and submit once.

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
