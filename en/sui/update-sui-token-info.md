---
description: Update Sui token info - change the name, symbol, and logo from the token management page.
---

# Update Sui token info

**[Open the tool](https://sui.gtokentool.com/en/Token/management)** <!-- tool-cta -->

The Sui token management page has **Change info** built in: open **Token management**, search for or select a token, then switch to the **Change info** tab to edit the name, symbol, logo, and description without leaving the page. Whether you can edit anything depends on whether the token kept its metadata update authority.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Before you start

1. Install Sui Wallet (now called Slush): [Sui Wallet setup guide](sui-wallet-setup-and-usage.md).
2. Keep some SUI in the wallet for network gas.
3. The connected wallet must hold the token's metadata update authority.

## Steps

### 1. Open token management and connect a wallet

Token management: [https://sui.gtokentool.com/en/Token/management](https://sui.gtokentool.com/en/Token/management)

Check that the network in the top right is **Mainnet**, click **Connect wallet**, and use Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Connect wallet in the top right"><figcaption><p>Main network and Connect in the top right</p></figcaption></figure>

### 2. Search for or select a token

Enter the token address under **Search token** and click **Search**, or just click the token you want to edit under **My tokens**. Once it's selected, the info panel shows the token name, creator address, total supply, and each authority.

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="Search for or select a token"><figcaption><p>Search for a token or pick one from My tokens</p></figcaption></figure>

### 3. Switch to Change info

Click the **Change info** tab at the top. If the token shows that the metadata update authority isn't held, the tab won't appear and nothing can be edited.

### 4. Edit the details and confirm

Change what you need under **Change info** (name, symbol, logo, description, and so on), check it, then confirm and sign and pay gas in the wallet popup.

### 5. Check the result

When the transaction succeeds, the page shows a transaction hash. Click it to see the updated info on Suiscan.

## Results and notes

* A transaction hash on the page that you can also look up on Suiscan means the update worked.
* Editing depends on the token's metadata authority. If that authority was revoked or transferred out, **Change info** won't show.
* Wallets and block explorers display the metadata you changed, but they may cache the old values for a while.
* You pay network gas; the page shows the exact amount.

## FAQ

### Q: Where's the change info entry?

**A:** Open **Token management**, select a token, and click the **Change info** tab. If the tab isn't there, the connected wallet doesn't hold the metadata update authority.

### Q: What can I change?

**A:** Usually the name, symbol, logo, and description. Whatever fields are editable in the **Change info** form is the full list.

### Q: I changed it but my wallet still shows the old info

**A:** Wallets and explorers often cache the old icon or name. Wait a while or re-import the token and it will refresh.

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
