---
description: Create a token on Sui in one pass - connect a wallet, fill in the details, sign once.
---

# Create a token on Sui

GTokenTool's Sui launcher needs no code: connect a wallet, enter a name and symbol, upload a logo, and sign once to put the token on Sui. The name, symbol, and decimals are written into the on-chain metadata and can't be changed after launch, and the total supply sets how many tokens are minted up front.

The platform fee is **10 SUI per transaction**, and you pay network gas on top.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Before you start

1. Install Sui Wallet (now called Slush): [Sui Wallet setup guide](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. If you don't have either wallet, OKX Web3 wallet works too.
3. Keep at least **11 SUI** in the wallet: 10 SUI for the fee plus enough for network gas. A short balance makes the launch fail.
4. On a phone, use OKX Web3 wallet rather than TP wallet; TP can't upload a logo.

## Steps

### 1. Open the create token page and connect a wallet

Create a token: [https://sui.gtokentool.com/zh-CN/Token/createToken](https://sui.gtokentool.com/zh-CN/Token/createToken)

Check that the network in the top right is **Mainnet**, click **Connect wallet**, and approve in the wallet popup. Once it connects, your wallet address shows in the top right.

<figure><img src="../.gitbook/assets/token-step1.png" alt="Connect wallet in the top right"><figcaption><p>Check Mainnet in the top right, then click Connect wallet</p></figcaption></figure>

### 2. Fill in the basics

The **Basic info** section asks for four things:

* **Token name:** Up to 32 characters. English letters, numbers, and English punctuation only.
* **Token symbol:** 8 characters max, and the first character can't be a number.
* **Decimals:** 9 is recommended; with 9 decimals the maximum total supply is 10,000,000,000.
* **Total supply:** Whole numbers only. The whole amount is minted to the connected wallet.

<figure><img src="../.gitbook/assets/token-step2.png" alt="Fill in the basics"><figcaption><p>Basic info: name, symbol, decimals, total supply</p></figcaption></figure>

### 3. Upload a logo and description (optional)

* **Token logo (required):** PNG / JPG / GIF / WebP. Upload an image or paste an image link; a square image (1000×1000) looks best.
* **Token description (optional):** A short intro to the project, up to 320 characters. It goes into the metadata with the logo.

### 4. Choose the feature options

**Feature options** changes what the on-chain contract can do, and you can't add features after launch, so pick what you need now:

* **Enable blocklist:** After launch you can add addresses to the blocklist under **Token management → Block**.
* **Custom suffix:** The suffix becomes part of the module name and can only use lowercase letters.

<figure><img src="../.gitbook/assets/token-step4.png" alt="Feature options"><figcaption><p>Feature options: blocklist, custom suffix</p></figcaption></figure>

### 5. Confirm and sign

Check **Deployment fee: 10 SUI** (network gas is extra), click **Issue**, and approve the payment in your wallet:

<figure><img src="../.gitbook/assets/token-step5.png" alt="Issue button and fee"><figcaption><p>Issue section: 10 SUI deployment fee</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-32-18.png" alt="Confirm the transaction in your wallet"><figcaption><p>Confirm the transaction in your wallet</p></figcaption></figure>

Once the signature goes through, the page shows a transaction hash, which means the token is live on-chain:

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-32-47.png" alt="Created"><figcaption><p>Launch succeeded, the page shows a transaction hash</p></figcaption></figure>

Click the hash to view the transaction and the token on [Suiscan](https://suiscan.xyz/):

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-44-43.png" alt=""><figcaption><p>Token page on Suiscan</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-44-26.png" alt="" width="497"><figcaption><p>Token info on Suiscan</p></figcaption></figure>

## Results and notes

* A transaction hash on the page that you can also look up on Suiscan means the launch worked.
* The fee is **10 SUI per transaction** plus network gas. A short balance just fails the transaction.
* The name, symbol, decimals, and feature options are written into the on-chain contract and **can't be changed or added to after launch**, so check everything before you submit.
* The whole initial supply is minted to the connected wallet. After launch you can mint more or edit the metadata under **Token management**.
* For a first run, launch with a small set of values, confirm it looks right, then do the real one.

## FAQ

### Q: Can I change the name, symbol, or supply after launch?

**A:** The name, symbol, and decimals are fixed, and the initial supply is set at launch. You can mint more later under **Token management → Mint token**, but you need to still hold the mint authority.

### Q: Why is a logo required?

**A:** The logo is written on-chain as part of the metadata, and wallets and block explorers read it to show the token icon. Leaving it empty makes the launch fail.

### Q: What do the blocklist and custom suffix give me?

**A:** The blocklist lets the token block addresses, which you manage under **Token management → Block** after launch. The custom suffix is written into the module name so the token is easy to spot in an explorer. Neither can be added after launch.

### Q: What's the service fee to create a token?

**A:** Currently **10 SUI per transaction**, plus network gas. The **Deployment fee** shown on the page is what you actually pay.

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
