---
description: Revoke Sui token authority - give up the mint or freeze authority from the token management page.
---

# Revoke authority on Sui

**[Open the tool](https://sui.gtokentool.com/en/Token/management)** <!-- tool-cta -->

The Sui token management page has **Revoke authority** built in: open **Token management**, search for or select a token, switch to the **Revoke authority** tab, check the authorities to give up, and submit. There's no separate page. Revoking is irreversible, so confirm the token and the authority type before you submit.

There's **no service fee for this (0 SUI)**; you only pay network gas.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Before you start

1. Install Sui Wallet (now called Slush): [Sui Wallet setup guide](sui-wallet-setup-and-usage.md).
2. Keep some SUI in the wallet for network gas.
3. The connected wallet must hold the authority you want to revoke (mint / freeze).

## Steps

### 1. Open token management and connect a wallet

Token management: [https://sui.gtokentool.com/en/Token/management](https://sui.gtokentool.com/en/Token/management)

Check that the network in the top right is **Mainnet**, click **Connect wallet**, and use Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Connect wallet in the top right"><figcaption><p>Check Main in the top right, then click Connect</p></figcaption></figure>

### 2. Search for or select a token

Enter the token address under **Search token** and click **Search**, or just click the token under **My tokens**.

<figure><img src="../.gitbook/assets/sui-manage-revoke-pick.png" alt="Search for or select a token"><figcaption><p>Search for a token or pick one from My tokens</p></figcaption></figure>

### 3. Switch to Revoke authority and check the authorities

Click the **Revoke authority** tab at the top. The page shows the token address and two switches:

* **Revoke freeze authority**
* **Revoke mint authority**

Check what you want to revoke, review it, and click **Revoke selected authorities**. The page warns: "This can't be undone. Only revoke authorities you're sure you won't need."

<figure><img src="../.gitbook/assets/en-sui2-manage-revoke.png" alt="Token management actions"><figcaption><p>Revoke permission tab in Token management</p></figcaption></figure>

### 4. Confirm in your wallet

Confirm the transaction in the wallet popup. The fee is 0 SUI; you only pay network gas.

## Results and notes

* Revoking is **irreversible**: once the mint authority is gone you can't mint, and once the freeze authority is gone you can't freeze or unfreeze addresses.
* Only a wallet holding the authority can do this. If it was transferred out, the action isn't available.
* Confirm the token and authority type before you submit, so you don't revoke something you still need for operations.
* The service fee is 0 SUI; you only pay network gas.

## FAQ

### Q: Where's the revoke authority entry?

**A:** Open **Token management**, select a token, and click the **Revoke authority** tab. There's no separate page.

### Q: Can I get an authority back after revoking it?

**A:** No. On-chain authority can't be restored once revoked, so check the token and authority type first.

### Q: What's the difference between revoking the mint and freeze authorities?

**A:** After revoking mint you can't create new tokens; after revoking freeze you can't freeze or unfreeze addresses. You can revoke either one on its own.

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
