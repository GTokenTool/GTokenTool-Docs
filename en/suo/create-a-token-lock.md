---
description: Lock ERC-20 tokens until a date you set, then unlock them to get them back. You can also extend the lock or add more.
---

# Create a token lock

**[Open the tool](https://www.gtokentool.com/en/lockrecords?chainId=56)** <!-- tool-cta -->

A token lock moves a set number of tokens into a lock contract that nobody can withdraw from before the unlock time. Teams use it for allocations, community treasuries, investor allotments, and anything else that needs a public commitment.

Every lock is written on-chain, so your community can check it in a block explorer. Once the unlock time passes, go to [My lock records](https://www.gtokentool.com/lockrecords?chainId=56) and click `Unlock` to get the tokens back.

## Before you start

1. An EVM wallet ([MetaMask setup guide](../fu-zhu-xin-xi/install-metamask.md)) with enough native coin in it to pay gas.
2. The ERC-20 token you want to lock, and a balance large enough to cover the locked amount.
3. An unlock time in the future.

{% hint style="warning" %}
If your token charges a transfer tax, pays dividends (including LP dividends), or caps how much one address can hold, add the lock contract address for the current network to its allowlist or exclusion list first. Otherwise the lock transfer may be taxed, dividends may break, or the lock may fail because the amount exceeds the per-address cap.
{% endhint %}

The page shows the lock contract address for the selected network. The address is different on each network.

## Steps

### 1. Connect your wallet and pick a network

Open [https://www.gtokentool.com/tokenlock?chainId=56](https://www.gtokentool.com/tokenlock?chainId=56), connect your wallet, and pick a network.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Choose Injected when connecting</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-tokenlock-form.png" alt=""><figcaption><p>Fill in the token lock parameters</p></figcaption></figure>

### 2. Fill in the lock details

* **Token address**: the ERC-20 contract you want to lock. Once entered, the page reads the token name, symbol, decimals, and your wallet balance.
* **Lock amount**: how many tokens to lock. It can't exceed your wallet balance; the `Max` button next to it fills in the whole balance.
* **Unlock time**: must be in the future. The tokens can't be unlocked before it.
* **Lock name**: written into the contract. Optional, for example "Team lock", up to 200 characters.

<figure><img src="../.gitbook/assets/en-lock2-token-form-2026-12.png" alt=""><figcaption><p>Enter the token address, lock amount, unlock time, and lock name</p></figcaption></figure>

### 3. Submit

The first lock of a token needs an approval to the lock contract. If the allowance is already large enough, the approval is skipped and the lock goes straight through.

<figure><img src="../.gitbook/assets/en-lock2-token-submit-2026-12.png" alt=""><figcaption><p>Click <strong>Lock tokens</strong> and complete the approval and lock in your wallet</p></figcaption></figure>

Click `Lock tokens` and complete the approval and lock transactions in your wallet. Once they go through, the lock appears in [My lock records](https://www.gtokentool.com/lockrecords?chainId=56).

## Results and notes

* [My lock records](https://www.gtokentool.com/lockrecords?chainId=56) shows how much is still locked, how much is unlockable, how much has been unlocked, and the unlock time.
* When the unlock time arrives, click `Unlock` to get the tokens back.
* Before then you can also:
  * `Extend the lock`: move the unlock time further out;
  * `Add more tokens`: deposit more tokens. The contract only lets you increase the locked amount, never decrease it.

For the full walkthrough, see [My lock records: unlock, extend and add more](my-locks-unlock-extend-add.md).

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>The lock shows up in My lock records right after you create it</p></figcaption></figure>

## FAQ

### Q: Can I unlock early?

**A:** No. The unlock time is written into the lock contract, and nobody can withdraw before it. That is exactly what makes a lock convincing to your community.

### Q: Can I change the unlock time?

**A:** You can push it later, never earlier. In My lock records, click **Extend the lock** and pick a later time.

### Q: Can I lock in several batches?

**A:** Yes. Each lock creates its own record, and you can top up an existing record with **Add more tokens**.

### Q: Is lock data public?

**A:** Yes. The lock contract address, unlock time, and amount all live on-chain, so anyone can verify them in a block explorer.

### Q: Why should I allowlist the token first if it has a tax or dividends?

**A:** Because the lock contract receives tokens like any other address. If the token takes a tax on transfers, pays dividends, or caps holdings per address, the lock may be taxed, pay dividends incorrectly, or fail outright. Add the lock contract to the allowlist or exclusion list, then lock.

### Q: What if I forget the unlock time?

**A:** Connect the wallet you used to lock, open [My lock records](https://www.gtokentool.com/lockrecords?chainId=56), and every record shows its unlock time and current status.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> Risk warning and disclaimer
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
