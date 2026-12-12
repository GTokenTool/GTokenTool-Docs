---
description: "Create a staking pool: set the daily reward, duration, lock-up, and referral share; users stake tokens and earn rewards by the second."
---

# Create a staking pool

**[Open the tool](https://www.gtokentool.com/en/mining?chainId=56)** <!-- tool-cta -->

Staking means putting tokens into a pool and earning another token over time. The more users stake and the longer they leave it, the more they earn. Rewards accrue by the second, can be claimed at any time, and the staked tokens come back on unstake.

The GTokenTool staking tool deploys a pool in one go: set the start time, duration, daily reward, and lock-up. Users then stake, unstake, and claim on the pool page, while the project can add details and change the lock-up on the management page.



## Before you start

1. An EVM wallet ([MetaMask install guide](../fu-zhu-xin-xi/install-metamask.md)) with native coin for the deployment fee and gas.
2. Two tokens:
   * **Staking token:** what users deposit.
   * **Reward token:** what users earn, paid from the creator wallet.
3. Fund the reward token in full: **total rewards = daily reward × days of the pool**. Deployment approves the new pool first, and the pool then pulls the tokens from the creator wallet.
4. Decide whether to set a minimum and maximum stake per address, a referral share, and a lock-up.

## Steps

### 1. Connect your wallet and pick a network

Open [https://www.gtokentool.com/mining?chainId=56](https://www.gtokentool.com/mining?chainId=56), connect your wallet, and pick a network. The deployment fee shows in the current network's currency.

<figure><img src="../.gitbook/assets/en-ft-staking-form.png" alt=""><figcaption><p>Fill in the staking settings</p></figcaption></figure>

### 2. Fill in the staking parameters

<figure><img src="../.gitbook/assets/en-ft-staking-tokens.png" alt=""><figcaption><p>Enter the staking token, reward token, and daily reward</p></figcaption></figure>

* **Start time:** rewards only start accruing at this point, and it can be in the future.
* **Pool duration (days):** how many days the pool runs.
* **Staking token:** the ERC-20 address users deposit.
* **Reward token:** the address of the token users earn. The page reads the name and decimals for you.
* **Owner address:** the pool admin, able to edit project details and the lock-up. Defaults to the connected wallet.
* **Daily reward:** how many reward tokens are paid per day; decimals are allowed.

### 3. Optional limits

<figure><img src="../.gitbook/assets/en-ft-staking-limits.png" alt=""><figcaption><p>Set optional limits such as the lock-up and per-address stakes</p></figcaption></figure>

* **Maximum stake:** caps how much each address can stake.
* **Minimum stake:** the least each address can stake.
* **Referral share (%):** the referrer takes a cut of the staking rewards of the wallets they referred.
* **Lock-up (days):** users wait this many days before they can unstake; enter 0 for no lock-up.

The page calculates the total rewards live, so check that it matches the reward token balance in your wallet before submitting.

### 4. Check the fees and create

The bottom of the page shows the deployment service fee. When the parameters are right, click `Confirm staking pool creation`, approve the reward token in your wallet, and pay the deployment fee and gas. If the existing approval is large enough, the approval step is skipped and the pool deploys directly.

<figure><img src="../.gitbook/assets/en-ft-staking-submit.png" alt=""><figcaption><p>Check the deployment service fee, then click Create Token staking</p></figcaption></figure>

## Results and notes

* The pool appears in the [staking list](https://www.gtokentool.com/miningList), where users can search by staking token address and open its staking page.
* The pool page shows participants, total staked, start and end times, total paid out, lock-up, and the staking and reward tokens. Users stake, unstake, and claim rewards there.

<figure><img src="../.gitbook/assets/en-ft-staking-pool-data.png" alt=""><figcaption><p>On-chain data on the pool page</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ft-staking-pool-stake.png" alt=""><figcaption><p>Users stake and claim rewards</p></figcaption></figure>

* In [Pool management](https://www.gtokentool.com/mining/info?chainId=56) the owner can:
  * edit the project name, description, website, Telegram, Twitter, and YouTube, all shown on the staking page;
  * change the lock-up, which is then counted from each user's most recent stake;
  * review on-chain data such as total staked and the reward balance.
* Apart from project details and the lock-up, parameters such as rewards, duration, and limits cannot be changed after creation.

<figure><img src="../.gitbook/assets/en-ft-staking-console.png" alt=""><figcaption><p>Staking Console: pick a pool to edit its project info and lock-up</p></figcaption></figure>

## FAQ

### Q: How are rewards calculated?

**A:** They accrue by the second. The pool pays a fixed daily reward, split by each user's share of the total staked. The claimable amount on the page is a live on-chain snapshot and can be claimed at any time.

### Q: Can the staked tokens be taken?

**A:** No. The pool contract holds them while they are staked and returns them on unstake. The creator funds the reward token, not the staked tokens.

### Q: Can users unstake during the lock-up?

**A:** No. The lock-up counts from the user's most recent stake, and unstaking opens only when it ends. Rewards already earned can still be claimed during the lock-up.

### Q: Can I change the daily reward or duration after creating?

**A:** No. Both live in the contract. The owner can edit project details and the lock-up; changing anything else means creating a new pool.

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
