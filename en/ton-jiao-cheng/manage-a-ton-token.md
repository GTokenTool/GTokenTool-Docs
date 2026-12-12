---
description: View token info and transfer tokens, plus mint more, burn, update metadata and renounce ownership.
---

# Manage a TON token (view, transfer, mint more, burn, renounce ownership)

**[Open the tool](https://ton.gtokentool.com/management)** <!-- tool-cta -->

The token management page lists the Jettons your wallet holds or manages. Open a token to see its balance, total supply, admin and metadata. The token detail page also handles transfers, minting more, burning, updating metadata and renouncing ownership; minting more and renouncing ownership each cost a 2 TON platform service fee, with gas on top.

## Before you start

1. A Tonkeeper wallet ([Install the Tonkeeper wallet](install-the-tonkeeper-wallet.md)).
2. A wallet that holds or manages the token. If you only want to view token info, you don't need to connect a wallet.
3. The token's name or symbol, or its Jetton master contract address.
4. Minting more and renouncing ownership each cost a 2 TON service fee. Transfers, burns and metadata updates only cost on-chain gas, at whatever your wallet confirmation screen shows.

## Steps

### 1. Open token management and connect a wallet

Open the page: [https://ton.gtokentool.com/management](https://ton.gtokentool.com/management)

Click **Connect wallet** in the top right, choose Tonkeeper and confirm. Once connected, the page lists the Jettons your wallet holds or manages.

<figure><img src="../.gitbook/assets/en-ton2-manage-list.png" alt="Token management list"><figcaption><p>Manage tokens: the Token list, the search box and the Open button</p></figcaption></figure>

### 2. Find the token

* **From the list:** with a wallet connected, find the token in **Token list** by name, symbol or balance, then click it to open the detail page.
* **By address:** paste the Jetton master contract address into the search box and click **Open**. You can view token info this way without connecting a wallet.

### 3. View the token info

The token detail page shows the token name, symbol, total supply, holder count, decimals, admin address and metadata status. The admin also sees **Mint more**, **Edit token** and **Renounce ownership**; the **My wallet** panel on the right handles transfers directly.

<figure><img src="../.gitbook/assets/en-ton2-manage-token.png" alt="Token detail page"><figcaption><p>Token page: Total Supply, Holders, Decimals, Address, Admin, Metadata and the My wallet panel</p></figcaption></figure>

### 4. Transfer

Fill in the **My wallet** panel on the right:

* **Recipient wallet address**: TON addresses come in several formats, so check the whole address carefully;
* **Amount**: enter it in the token's decimals; the page shows your available balance.

Click **Transfer** and confirm in Tonkeeper. Transfers only cost on-chain gas; the platform charges nothing extra.

<figure><img src="../.gitbook/assets/ton-manage-transfer-2026-12.png" alt="Token transfer"><figcaption><p>Red boxes: recipient address and amount, then click Transfer to confirm</p></figcaption></figure>

### 5. Admin actions

The token detail page shows actions according to what the connected wallet is allowed to do. If you are not the admin, minting more, editing the token and renouncing ownership are not shown.

#### Mint more

Click **Mint more** at the top and enter the amount to add. The page shows the 2 TON platform service fee, with gas on top. Click **Submit** and confirm in your wallet, and total supply goes up.

<figure><img src="../.gitbook/assets/ton-manage-mint-2026-12.png" alt="Mint more tokens"><figcaption><p>Mint more: enter the amount; the platform service fee is 2 TON</p></figcaption></figure>

#### Update metadata

Click **Edit token** to replace the logo and change the token name, symbol and description. When it all looks right, click **Save** and confirm the transaction in your wallet.

<figure><img src="../.gitbook/assets/ton-manage-edit-2026-12.png" alt="Edit token"><figcaption><p>Edit token: replace the logo and change the name, symbol or description</p></figcaption></figure>

#### Renounce ownership

Click **Renounce ownership** next to the admin address. The dialog lists what you can no longer do afterwards: change the logo, mint more, and change the name or description. Click **Renounce** to confirm; the platform service fee is 2 TON with gas on top, and it cannot be undone.

<figure><img src="../.gitbook/assets/ton-manage-revoke-2026-12.png" alt="Renounce ownership"><figcaption><p>Renounce ownership: it cannot be undone once confirmed</p></figcaption></figure>

#### Burn

Burning reduces the token supply and only costs on-chain gas. Check the amount and the token contract before signing.

## Results and notes

* After a transfer or any other action succeeds, the balance, total supply and admin status on the token detail page update, and you can check the transaction in a TON explorer.
* Minting more and renouncing ownership each cost a 2 TON platform service fee; other actions only cost on-chain gas, at whatever your wallet confirmation screen shows.
* After renouncing ownership, the admin shows **Ownership renounced**, and you can no longer mint more, change token info or get the rights back.
* Transfers, burns and renouncing ownership are all irreversible, so check the address, amount and token contract before signing.

## FAQ

### Q: Why can't I see my token on the management page?

**A:** First check that the connected wallet is the one that created or holds the token. You can also paste the Jetton master contract address, click **Open** and go straight to the detail page.

### Q: How much do minting more and renouncing ownership cost?

**A:** Each costs a 2 TON platform service fee, with on-chain gas on top, at whatever your wallet confirmation screen shows.

### Q: Can I change the token info after renouncing ownership?

**A:** No. Renouncing ownership cannot be undone, and afterwards you can't mint more or change the name, symbol, description or logo.

### Q: Does a transfer cost a platform service fee?

**A:** No, only on-chain gas. Check the recipient address and amount, then confirm in your wallet.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram group**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to change, suspend or cancel this announcement at any time and for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee regarding any virtual asset, product or promotion on this platform. Virtual asset prices are highly volatile and trading them carries substantial risk. **Invest with caution.**
