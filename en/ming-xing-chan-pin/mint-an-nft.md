---
description: "Deploy an ERC-721 NFT collection: set the name, symbol, description, supply, and cover image, then keep minting from it."
---

# Create an NFT

**[Open the tool](https://www.gtokentool.com/en/nft?chainId=56)** <!-- tool-cta -->

Creating an NFT deploys an ERC-721 collection on-chain. Once the collection exists you can keep minting to any address, and the name, symbol, description, and cover can all be edited later in the console.

This page only creates the collection, without paid minting or referral payouts. For paid minting, see [NFT sale](nft-sale.md).



## Before you start

1. An EVM wallet ([MetaMask install guide](../fu-zhu-xin-xi/install-metamask.md)) with native coin for the deployment fee and gas.
2. A name, symbol, and description for the NFT.
3. A cover image, either uploaded or given as an `ipfs://` or `https://` link.
4. A supply cap in mind; the page supports up to 7000.

## Steps

### 1. Connect your wallet and pick a network

Open [https://www.gtokentool.com/nft?chainId=56](https://www.gtokentool.com/nft?chainId=56) and connect your wallet. The current network must already have the NFT collection factory deployed, and the page tells you right away whether it is supported.

<figure><img src="../.gitbook/assets/en-ft-nft-collection-form.png" alt=""><figcaption><p>Fill in the collection details</p></figcaption></figure>

### 2. Fill in the collection details

<figure><img src="../.gitbook/assets/en-ft-nft-fields.png" alt=""><figcaption><p>Enter the name, symbol, supply, owner address, and cover</p></figcaption></figure>

* **NFT name:** the collection name, for example `G Token Pass`.
* **NFT symbol:** the collection ticker, for example `GTP`.
* **NFT description:** written into the contract; can be left empty.
* **NFT supply:** the maximum number of NFTs, no more than 7000.
* **Owner address:** defaults to the connected wallet and can be changed.
* **Logo Url:** upload a cover image or paste an image link.

The page works out the contract address before deployment, so you can check it first.

### 3. Create

Check the deployment fee, click `Create NFT`, and pay the fee and gas in your wallet. The NFT contract address appears once it succeeds.

<figure><img src="../.gitbook/assets/en-ft-nft-submit.png" alt=""><figcaption><p>Check the deployment fee, then click Create NFT</p></figcaption></figure>

## Results and notes

* [My NFTs](https://www.gtokentool.com/nft/mine?chainId=56) lists every collection you have created; click **Console** to manage one.
* In the console you can change the name and cover, and keep minting to any address.
* If you want a price, purchase limits, and referral payouts, deploy a separate sale contract with [NFT sale](nft-sale.md).

## FAQ

### Q: What is the difference between creating an NFT and an NFT sale?

**A:** Creating an NFT only deploys a collection you can mint from as needed. An NFT sale deploys a contract with a price, payment currency, purchase limits, and referral payouts, which suits a public drop.

### Q: How many NFTs can one collection hold?

**A:** The page caps it at 7000.

### Q: Which image formats are supported?

**A:** Common formats such as JPG, PNG, GIF, and SVG work, and you can also use `ipfs://` or `https://` links.

### Q: Can I change the name and cover after creating?

**A:** Yes. The name, symbol, description, and cover can all be edited in the console.

### Q: Which chain does the NFT live on?

**A:** Whichever network is selected. Switch networks and you create a contract on a different chain.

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
