---
description: "Create an NFT staking pool: users stake NFTs from a chosen collection and earn rewards by the second, with lock-up and referral share."
---

# Create an NFT staking pool

**[Open the tool](https://www.gtokentool.com/en/pledgeNFT?chainId=56)** <!-- tool-cta -->

NFT staking puts NFTs into a pool and pays out a reward token over time. Users can stake several NFTs at once, rewards accrue by the second and can be claimed at any time, and unstaking returns the exact same NFTs.

The setup matches [Create a staking pool](create-staking.md); the only difference is that users stake NFTs from a collection instead of an ERC-20.



## Before you start

1. An EVM wallet ([MetaMask install guide](../fu-zhu-xin-xi/install-metamask.md)) with native coin for the deployment fee and gas.
2. The **NFT contract address** you accept. The pool only takes NFTs from that one collection, and users approve the NFT before staking.
3. The **reward token**: what users earn, paid from the creator wallet. Fund it in full based on daily reward × days.
4. Decide whether to set a lock-up and a referral share.

## Steps

### 1. Connect your wallet and pick a network

Open [https://www.gtokentool.com/pledgeNFT?chainId=56](https://www.gtokentool.com/pledgeNFT?chainId=56), connect your wallet, and pick a network.

<figure><img src="../.gitbook/assets/en-ft-nftstaking-form.png" alt=""><figcaption><p>Fill in the NFT staking parameters</p></figcaption></figure>

### 2. Fill in the staking parameters

<figure><img src="../.gitbook/assets/en-ft-nftstaking-fields.png" alt=""><figcaption><p>Enter the NFT contract, reward token, and daily reward</p></figcaption></figure>

* **Start time:** rewards begin accruing at this point.
* **Pool duration (days):** how many days the pool runs.
* **NFT contract address:** only NFTs from this collection are accepted.
* **Reward token:** the address of the token users earn.
* **Owner address:** the pool admin, able to edit project details and the lock-up. Defaults to the connected wallet.
* **Daily reward:** how many reward tokens are paid per day; decimals are allowed.

### 3. Optional limits

<figure><img src="../.gitbook/assets/en-ft-nftstaking-limits.png" alt=""><figcaption><p>Set optional limits such as the lock-up and per-address stakes</p></figcaption></figure>

Turn on the matching switches to set:

* **Maximum / minimum stake:** limits how many NFTs each address can stake.
* **Referral share (%):** the referrer takes a cut of the staking rewards of the wallets they referred.
* **Lock-up (days):** users wait this many days before they can unstake; enter 0 for no lock-up.

The page calculates the total rewards live, so check the reward token balance before submitting.

### 4. Check the fees and create

When the parameters are right, click `Confirm NFT staking pool creation`, approve the reward token in your wallet, and pay the deployment fee and gas. The pool appears in the [NFT staking list](https://www.gtokentool.com/miningListnft) as soon as it deploys.

<figure><img src="../.gitbook/assets/en-ft-nftstaking-submit.png" alt=""><figcaption><p>Check the fees, then confirm NFT staking pool creation</p></figcaption></figure>

## Results and notes

* Users find the pool in the [NFT staking list](https://www.gtokentool.com/miningListnft), then stake several NFTs at once, unstake, and claim rewards.
* The pool page shows participants, total staked, start and end times, total paid out, lock-up, and the accepted collection and reward token.
* In [Pool management](https://www.gtokentool.com/mining/info?chainId=56) the owner can edit the project name, description, social links, and lock-up; rewards, duration, and limits cannot be changed after creation.
* The pool holds the NFTs while they are staked and returns the same tokenIds on unstake.

## FAQ

### Q: Which NFTs can be staked?

**A:** Only the collection specified when the pool was deployed. The pool page shows the collection address, so check it before staking.

### Q: How many NFTs can be staked at once?

**A:** You can select several. The page is limited by how many NFTs from that collection you hold, and each address still has to respect the maximum and minimum stake settings.

### Q: Do I get the same NFTs back?

**A:** Yes. The pool contract holds them while staked and returns the same tokenIds.

### Q: Can users unstake during the lock-up?

**A:** No. The lock-up counts from the most recent stake, and unstaking opens when it ends. Rewards already earned can still be claimed during the lock-up.

### Q: What happens when the reward pool runs out?

**A:** Staking still works but no new rewards accrue. Payouts resume once the project tops up the reward token.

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
