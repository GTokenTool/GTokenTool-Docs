---
description: Mint more of a Sui token right from the token management page.
---

# Mint a Sui token

**[Open the tool](https://sui.gtokentool.com/en/Token/management)** <!-- tool-cta -->

The Sui token management page has minting built in: open **Token management**, search for or select a token, then switch to the **Mint token** tab and mint more without leaving the page. You can mint to several addresses in one go, which suits reward payouts and topping up liquidity.

The platform fee is **1 SUI per transaction** (check the page for the current figure), and you pay network gas on top.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Before you start

1. Install Sui Wallet (now called Slush): [Sui Wallet setup guide](sui-wallet-setup-and-usage.md).
2. Keep at least **2 SUI** in the wallet: 1 SUI for the fee plus enough for network gas.
3. The connected wallet must hold the token's mint authority (TreasuryCap).

## Steps

### 1. Open token management and connect a wallet

Token management: [https://sui.gtokentool.com/en/Token/management](https://sui.gtokentool.com/en/Token/management)

Check that the network in the top right is **Mainnet**, click **Connect wallet**, and use Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Connect wallet in the top right"><figcaption><p>Check Main in the top right, then click Connect</p></figcaption></figure>

### 2. Search for or select a token

Enter the token address under **Search token** and click **Search**, or just click the token under **My tokens**.

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="Search for or select a token"><figcaption><p>Search for a token or pick one from My tokens</p></figcaption></figure>

### 3. Switch to Mint token and enter addresses and amounts

With the token selected, click the **Mint token** tab at the top. In the editor, enter one `address,amount` pair per line, or click **Upload file** to import them. **Auto-fill amount** fills the same amount for every address.

<figure><img src="../.gitbook/assets/en-sui2-manage-mint.png" alt="Token management actions"><figcaption><p>Mint Token tab in Token management</p></figcaption></figure>

### 4. Click Mint and confirm in your wallet

Double-check the addresses and amounts (mind the token decimals), click the mint button, then confirm the transaction and pay the fee in the wallet popup.

### 5. Check the result

When the transaction succeeds, the page shows a transaction hash. Click it to see the transaction and the mint result on Suiscan.

## Results and notes

* A transaction hash on the page that you can also look up on Suiscan means the mint worked.
* Only a wallet holding the mint authority (TreasuryCap) can mint. If the authority was revoked or transferred out, the action isn't available.
* Amounts are converted using the token's decimals, so check the decimals before you enter anything to avoid over- or under-minting.
* The fee is whatever the page shows (currently 1 SUI per transaction), plus network gas.

## FAQ

### Q: Where's the mint entry?

**A:** Open **Token management**, search for or select a token, and click the **Mint token** tab at the top. There's no separate page.

### Q: Can I mint to several addresses at once?

**A:** Yes. Enter one `address,amount` pair per line and sign once.

### Q: Why is the mint button disabled?

**A:** Usually because no token is selected, no wallet is connected, or the connected wallet doesn't hold the token's mint authority.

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
