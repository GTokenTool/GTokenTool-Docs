---
description: Lock DEX liquidity tokens (LP tokens) to make a public liquidity commitment, then unlock them when the time is up.
---

# Lock liquidity (LP lock)

**[Open the tool](https://www.gtokentool.com/en/lplock?chainId=56)** <!-- tool-cta -->

Locking liquidity means locking the DEX's LP tokens (the liquidity receipt). Once the LP tokens are locked, nobody can pull the pool before the unlock time, which lets a team make a public liquidity commitment to its community.

What you lock is the LP token itself, not the two assets inside the pool. Trading carries on as usual during the lock; the liquidity just can't be withdrawn.

## Before you start

1. An EVM wallet ([MetaMask setup guide](../fu-zhu-xin-xi/install-metamask.md)) with enough native coin in it to pay gas.
2. A liquidity pool you have already created, and the matching LP tokens.
3. An unlock time in the future.

{% hint style="warning" %}
If your token charges a transfer tax, pays dividends (including LP dividends), or caps how much one address can hold, add the lock contract address for the current network to its allowlist or exclusion list first. Otherwise the lock transfer may be taxed, dividends may break, or the lock may fail because the amount exceeds the per-address cap.
{% endhint %}

## Steps

### 1. Connect your wallet and pick a network

Open [https://www.gtokentool.com/lplock?chainId=56](https://www.gtokentool.com/lplock?chainId=56), connect your wallet, and pick a network.

If you came in from the liquidity entry in the token dashboard, the page pre-fills the LP token address for that pool and you can skip to step 3.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Choose Injected when connecting</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-lplock-form.png" alt=""><figcaption><p>Pick the pair and resolve the LP token address</p></figcaption></figure>

### 2. Resolve the LP token address

* **DEX router**: pick the DEX you created the liquidity on, for example PancakeSwap V2.
* **Token address / pair token addresses**: enter the two tokens in the pair. Pick a common base token or paste any token address.
* Click `Resolve LP address` and the page derives the LP token address from that DEX's factory, then shows its name and decimals.

You can also switch to manual mode and enter the LP token contract address directly.

### 3. Fill in the lock settings

* **Lock amount (LP tokens)**: how many LP tokens to lock. It can't exceed your wallet balance.
* **Unlock time**: must be in the future.
* **Lock name**: written into the contract. Optional, for example "Liquidity locked for 2 years".

<figure><img src="../.gitbook/assets/en-lock2-lp-form-2026-12.png" alt=""><figcaption><p>Pick the pair, resolve the LP address, and fill in the lock settings</p></figcaption></figure>

### 4. Submit

The first lock of an LP token needs an approval to the lock contract. If the allowance is already large enough, the approval is skipped.

Click `Lock liquidity` and complete the approval and lock transactions in your wallet. Once they go through, the LP lock appears in [My lock records](https://www.gtokentool.com/lockrecords?chainId=56).

<figure><img src="../.gitbook/assets/en-lock2-lp-submit-2026-12.png" alt=""><figcaption><p>Check everything, click <strong>Submit</strong>, then approve and lock in your wallet</p></figcaption></figure>

## Results and notes

* [My lock records](https://www.gtokentool.com/lockrecords?chainId=56) lists token locks and LP locks together, with the locked amount, unlocked amount, unlock time, and status.
* When the unlock time arrives, click `Unlock` to get the LP tokens back.
* Before then you can `Extend the lock` or `Add more tokens`; the contract can't reduce the locked amount.
* Locking doesn't affect trading. Users can still buy and sell as usual; the pool's liquidity just can't be withdrawn before the unlock.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>The lock shows up in My lock records right after you create it</p></figcaption></figure>

## FAQ

### Q: Am I locking tokens or BNB?

**A:** You're locking LP tokens. An LP token represents your share of the pool, so locking it locks the matching share of liquidity.

### Q: Does locking liquidity affect trading?

**A:** No. Users can buy and sell as usual; the team just can't withdraw the locked portion of liquidity before the unlock.

### Q: Can I unlock early?

**A:** No. The unlock time is written into the contract, and the tokens can't be withdrawn before it.

### Q: Can I change the unlock time?

**A:** You can push it later, never earlier. In My lock records, click **Extend the lock**.

### Q: Why can't the page resolve the LP address?

**A:** Check that you picked the right DEX, that both token addresses are correct, and that liquidity for this pair really was created on that DEX. If resolving keeps failing, enter the LP token address manually.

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
