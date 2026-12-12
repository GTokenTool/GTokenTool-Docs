---
description: "Create an NFT on Solana: choose NFT mode, upload the image, enter the name and description, and set authorities."
---

# Create a Solana NFT

**[Open the tool](https://sol.gtokentool.com/en/Token/createToken)** <!-- tool-cta -->

GTokenTool's NFT creation feature mints an NFT (non-fungible token) on Solana: upload an image, enter the name, symbol, and description, and confirm to generate a unique on-chain collectible. The tool follows the official Metaplex standard, so you don't need to know the protocol details or write code.

It works for artists releasing work, projects issuing NFT tickets or membership cards, and anyone minting their own on-chain keepsake. For the screen-by-screen version, see [How to create an NFT on Solana](how-to-create-an-nft-on-solana.md).

## Video tutorial

{% embed url="https://youtu.be/Ld5lywJEUQw?si=qwP-sdUb3izH-Psy" %}

## Before you start

1. A Solana wallet ([Phantom wallet setup guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)).
2. The platform service fee is 0.05 SOL. Add account rent, network fees, and other extras and the wallet needs more than 0.05 SOL, in practice around 0.07 SOL. The page shows the exact amount before you submit.
3. A VPN or proxy if the site is blocked where you are, so the connection stays stable.
4. The NFT image (uploaded as the logo) and its details.
5. On mobile, use Phantom or OKX Web3 wallet, not TP wallet: TP wallet can't upload a logo.

## Steps

### 1. Connect Phantom

Open the token creation page: [https://sol.gtokentool.com/en/Token/createToken](https://sol.gtokentool.com/en/Token/createToken)

Click **Connect wallet**, approve the connection in your wallet, and select **Main** as the network. The screenshot uses testnet; use Main for a real NFT.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Connect a wallet with Solana Mainnet selected</p></figcaption></figure>

### 2. Choose NFT mode and enter the NFT details

Choose **NFT** in Token mode and the page switches to the NFT fields. Upload the NFT image, then fill in the details:

<figure><img src="../../.gitbook/assets/en-soltokb-nft-mode.png" alt=""><figcaption><p>Choose NFT under Select Token Type</p></figcaption></figure>

**NFT name**: the name of the NFT, up to 32 characters.

**NFT symbol**: the ticker, up to 10 characters.

**NFT description**: an introduction to this NFT.

### 3. Add contact links (optional)

To show the project's social links, switch on **Add contact info** and fill in the ones you need.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-social.png" alt=""><figcaption><p>Add Social Links opens the website, Telegram, Twitter and Discord fields</p></figcaption></figure>

**Website**: the project website.

**Telegram**: the Telegram link.

**Twitter**: the Twitter (X) link.

**Discord**: the Discord link.

### 4. Set the advanced options (optional)

Switch on Advanced options to decide which authorities to revoke at creation:

<figure><img src="../../.gitbook/assets/en-soltokb-nft-advanced.png" alt=""><figcaption><p>Advanced Options holds Revoke Update, Revoke Freeze and Revoke Mint</p></figcaption></figure>

* **Revoke update authority**: the NFT's metadata (name, symbol, image, and so on) can no longer be changed.
* **Revoke freeze authority**: you can no longer freeze tokens in holder wallets.
* **Revoke mint authority**: no more supply can be minted.

### 5. Click "Confirm" to create the NFT

Check all the details, then click **Confirm**. Your wallet asks you to approve the transaction. Approve it and pay the fee to finish.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-deploy.png" alt=""><figcaption><p>Confirm sends the creation transaction and shows the 0.05 SOL fee</p></figcaption></figure>

### 6. Check the NFT details

When creation succeeds, the page shows the NFT's contract address. Click to copy it.

<figure><img src="../../.gitbook/assets/image (438).png" alt=""><figcaption><p>Contract address</p></figcaption></figure>

Next, open **Manage tokens**, find the NFT you just created in the NFT list, and manage it from there. You can also paste the contract address into the search box at the top of the page. The address can also be searched on the Solana explorer [https://solscan.io](https://solscan.io).

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_13-07-10.png" alt=""><figcaption><p>Token details on the explorer</p></figcaption></figure>

## Results and notes

* The NFT is created once the page shows the contract address and you can find it in the NFT list under Manage tokens or on Solscan.
* Revoked authorities can't be restored, so think it through before you create.

## FAQ

### Q: Do I need to open-source a contract to create an NFT on Solana?

**A:** No. A Solana token is an account created by a contract that Solana has already published, and every SPL token uses the same contract.

### Q: Why does my wallet show an unknown token or no image after creating?

**A:** Phantom sometimes lags before it shows the logo and name. Search the contract address in a Solana explorer in the meantime.

### Q: Does uploading an image cost anything?

**A:** No. Images are stored on IPFS and uploads are free.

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
