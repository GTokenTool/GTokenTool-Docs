---
description: Send tokens from one address to many recipients at once. CSV import supported. Many transfers in a single transaction, saving up to 90% on gas fees.
---

# Batch send NFTs

**GTokenTool**'s **batch NFT sending tool** takes the pain out of sending NFTs at scale. It imports many addresses at once, runs the whole batch automatically, and tracks the status of each send in real time. The payoff is far less gas and time, with every asset landing in the right wallet. It's aimed at **NFT projects, digital artists, and community managers** running airdrops and community rewards, where reaching a lot of holders quickly is the whole job.

## Before you start

* Connect your wallet, confirm the network, and keep native coin in it for gas.
* Have the NFT contract address ready.
* Prepare the receiving addresses and tokenIds, one per line.
* Make sure the connected wallet actually holds these NFTs.

## Steps

### 1. Connect your wallet and enter the NFT contract

Open [Batch send NFTs](https://gtokentool.com/sendernft?chainId=56), connect your wallet, and enter the ERC-721 contract address you want to send from.

<figure><img src="../.gitbook/assets/en-batch2-nft-contract.png" alt=""><figcaption><p>Enter the NFT contract address</p></figcaption></figure>

### 2. Approve and fill in the receiving addresses

First approve the batch tool contract to transfer this NFT contract (one time only), then fill in "receiving address,TokenID" row by row, up to 200 rows per batch.

<figure><img src="../.gitbook/assets/en-batch2-nft-list.png" alt=""><figcaption><p>Enter the receiving addresses and TokenIDs</p></figcaption></figure>

### 3. Check and send

Check the service fee, click send, and confirm the transaction in your wallet.

<figure><img src="../.gitbook/assets/en-batch2-nft-submit.png" alt=""><figcaption><p>Check everything, then send</p></figcaption></figure>

## Results and notes

* Batch sending NFTs carries no platform fee; you only pay gas.
* Each tokenId can only be sent once, and the number of addresses must match the number of tokenIds.
* Do a small test run first to confirm the contract and tokenIds are right.

## FAQ

### Q: How is the fee calculated?

**A:** It's free to use; you only pay gas.

### Q: Can I undo a wrong transfer?

**A:** On-chain transactions can't be reversed. Check everything before you send.

### Q: Are failed sends refunded?

**A:** NFTs that fail to send are returned to the original wallet automatically.

### Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
