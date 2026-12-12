---
description: "Deploy an NFT sale contract with paid minting and up to 8 referral levels; set the price, payment currency, and per-address limit."
---

# NFT sale

**[Open the tool](https://www.gtokentool.com/en/nft/sale?chainId=56)** <!-- tool-cta -->

An NFT sale deploys an on-chain contract with paid minting: users mint at the price and in the payment currency you set, and referrers earn payouts by level. Price, payment currency, max supply, and the per-address limit are all set at creation and stay adjustable in the console.

If you just want a collection you can keep minting from, with no price or referral payouts, use [Create an NFT](mint-an-nft.md).



## Before you start

1. An EVM wallet ([MetaMask install guide](../fu-zhu-xin-xi/install-metamask.md)) with native coin for the deployment fee and gas.
2. A name, symbol, and description for the sale.
3. An NFT image, uploaded or given as an `ipfs://` or `https://` link.
4. A mint price, payment currency, max supply, and per-address limit in mind.
5. If you want referral payouts, plan the percentages for up to 8 levels.

## Steps

### 1. Connect your wallet and pick a network

Open [https://www.gtokentool.com/nft/sale?chainId=56](https://www.gtokentool.com/nft/sale?chainId=56) and connect your wallet. The page checks whether the NFT sale factory is deployed on the current network.

<figure><img src="../.gitbook/assets/en-ft-sale-form.png" alt=""><figcaption><p>Fill in the NFT sale parameters</p></figcaption></figure>

### 2. Fill in the basics

<figure><img src="../.gitbook/assets/en-ft-sale-basics.png" alt=""><figcaption><p>Enter the sale name, NFT contract, and payment currency</p></figcaption></figure>

* **Sale name:** for example `G Token Pass`.
* **Sale symbol:** for example `GTP`.
* **Sale description:** shown on the mint page.

### 3. Add the visuals

<figure><img src="../.gitbook/assets/en-ft-sale-artwork.png" alt=""><figcaption><p>Upload the cover and visuals</p></figcaption></figure>

* **NFT image:** the image shown on the mint page; upload it or paste a link.
* **Group link:** a Telegram group link, for example `https://t.me/gtoken`, shown to participants.

### 4. Set the sale rules

<figure><img src="../.gitbook/assets/en-ft-sale-rules.png" alt=""><figcaption><p>Set the price, purchase limits, and timing</p></figcaption></figure>

* **Mint price:** what a user pays to mint one NFT.
* **Payment currency:** pick a common payment token on that chain, or enter an ERC-20 address.
* **Max supply:** the most NFTs sold in this drop.
* **Receiving address:** funds users pay arrive here in real time; defaults to the connected wallet.
* **Per-address mint limit:** how many each address can mint; leave empty for no limit.

### 5. Set referral payouts (optional)

Up to 8 levels, each paying a percentage of the mint amount to the referrer at that level. Click `Add level` to add another, or `✕` on the right to remove one.

### 6. Check the fees and create

The bottom of the page shows:

* **Deployment service fee:** priced in the current chain's coin; the page shows the amount.
* **Platform fee:** 2% of NFT sales.

Confirm, click `Create NFT sale`, and pay the fee and gas in your wallet. The sale contract address appears once it succeeds.

<figure><img src="../.gitbook/assets/en-ft-sale-submit.png" alt=""><figcaption><p>Check the fees, then create the sale</p></figcaption></figure>

## Results and notes

* [My NFT sales](https://www.gtokentool.com/nft/sales?chainId=56) lists every sale contract you have created; click **Console** to manage one.
* In the console you can change the mint price, referral payouts, and mint allowance, and keep minting.
* Send the sale link out and users can mint under the rules you set.

## FAQ

### Q: What is the difference between an NFT sale and creating an NFT?

**A:** Creating an NFT only deploys a collection. An NFT sale deploys a contract with a price, payment currency, purchase limits, and referral payouts, which suits a public drop.

### Q: Can I accept my own token?

**A:** Yes. The payment currency supports common tokens on the chain, or you can enter any ERC-20 address.

### Q: How many referral levels are allowed?

**A:** Up to 8, each paying a percentage of the mint amount to the referrer at that level.

### Q: Can I change the price and limits after creating?

**A:** Yes. Mint price, referral payouts, and mint allowance all stay adjustable in the console.

### Q: How is the platform fee charged?

**A:** 2% of NFT sales, settled when the user pays to mint. Deployment costs a separate deployment service fee.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee regarding any virtual asset, product, or promotion on this platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest with caution.**
