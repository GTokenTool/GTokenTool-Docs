---
description: "A screen-by-screen walkthrough of creating an NFT on Solana: connect a wallet, upload the image, fill in the details, set authorities, and confirm."
hidden: true
---

# How to create an NFT on Solana

This guide follows the order of the creation page and shows how to create an NFT on Solana with GTokenTool: connect a wallet, pick NFT mode, upload the image, fill in the details, set authorities, and confirm. Every step has a screenshot, so it's easy to follow the first time you do it.

This is the same feature as [Create a Solana NFT](create-a-solana-nft.md), which also has a video walkthrough.

## Before you start

1. A Solana wallet ([Phantom wallet setup guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
2. The platform service fee is 0.05 SOL. Add account rent, network fees, and other extras and the wallet needs more than 0.05 SOL. The page shows the exact amount before you submit.
3. A VPN or proxy if the site is blocked where you are, so the connection stays stable.
4. The NFT image (uploaded as the logo) and its details.
5. On mobile, use Phantom or OKX Web3 wallet, not TP wallet: TP wallet can't upload a logo.

## Steps

### 1. Connect Phantom

Open the token creation page: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken), click **Connect wallet**, and select **Main** as the network. The screenshot uses testnet; use Main for a real NFT.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-36-13.png" alt=""><figcaption><p>Clicking connect wallet and choosing the network</p></figcaption></figure>

Clicking **Connect wallet** opens a wallet picker. Choose Phantom and approve the connection in your wallet. The wallet needs enough SOL for the 0.05 SOL service fee plus account rent, network fees, and other extras; the page shows the exact amount before you submit.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-11.png" alt=""><figcaption><p>Choosing Phantom</p></figcaption></figure>

Once connected, your wallet address appears in the top right corner.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-23.png" alt=""><figcaption><p>Wallet address in the top right corner</p></figcaption></figure>

### 2. Choose NFT mode

Open the Token mode dropdown and choose **NFT**. The page switches to the NFT fields.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-39-09.png" alt=""><figcaption><p>Choosing NFT mode</p></figcaption></figure>

### 3. Upload the NFT image

Click the logo area and pick the image for your NFT. The page recommends 1000×1000 pixels, and png, jpg, and gif are supported. If the upload fails, switch networks and try again. Once uploaded, the image and file name show in the upload area.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-40-06.png" alt=""><figcaption><p>Uploading the NFT image</p></figcaption></figure>

### 4. Enter the NFT details

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-41-36.png" alt=""><figcaption><p>Entering the NFT details</p></figcaption></figure>

**NFT name**: the name of the NFT, up to 32 characters.

**NFT symbol**: the ticker, up to 10 characters.

**NFT description**: an introduction to this NFT.

### 5. Fill in the optional fields

Everything here is optional, so leave blank whatever you don't need:

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-44-41.png" alt=""><figcaption><p>Filling in the optional fields</p></figcaption></figure>

**Website**: the project website.

**Telegram**: the Telegram link.

**Twitter**: the Twitter (X) link.

**Discord**: the Discord link.

**Tags**: up to 5. Type a tag and click **Add** to add it; remove any tag you don't want.

### 6. Set the advanced options (optional)

Switch on Advanced options to decide which authorities to revoke at creation:

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-47-21.png" alt=""><figcaption><p>Advanced options</p></figcaption></figure>

**Revoke update authority**: the NFT's metadata (name, symbol, image, and so on) can no longer be changed.

**Revoke freeze authority**: you can no longer freeze tokens in holder wallets.

### 7. Click "Confirm" to finish

Check all the details, click **Confirm**, and approve the payment in the wallet window. When creation succeeds, a "Token created" window shows the contract address, which you can copy.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-54-10.png" alt=""><figcaption><p>Created, with the contract address shown</p></figcaption></figure>

## Results and notes

* The NFT is created once the popup shows "Token created" and the contract address. You can look it up on the Solana explorer [https://solscan.io](https://solscan.io).
* Revoked authorities can't be restored, so think it through before you create.
* If the wallet doesn't show the image or name right away, its data is usually just lagging. Check the explorer in the meantime.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram group**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
