---
description: Lock SPL / Token-2022 tokens or LP on Solana until a set date. Creating a lock costs 0.02 SOL; claiming at maturity costs 0.0001 SOL.
---

# Create a lock

**[Open the tool](https://sol.gtokentool.com/en/locks/managementLock)** <!-- tool-cta -->

GTokenTool's **create lock** tool moves a set amount of SPL or Token-2022 tokens (LP included) into a dedicated lock account until the unlock time you set. Nothing can be claimed early; this is a **time lock** and it offers no price protection.

Platform fee: **0.02 SOL per lock** (the page shows `Fee: 0.02 SOL`), plus network fees and the lock account rent. Claiming at maturity in **Lock management** costs another **0.0001 SOL** plus network fees.

{% hint style="info" %}
The docs tree currently has only this one page for locking. This guide covers both **creating a lock** and **Lock management**; the management page is at https://sol.gtokentool.com/en/locks/managementLock
{% endhint %}

## Before you start

1. A Solana wallet ([Phantom install guide](../auxiliary-tutorial/phantom-wallet-setup-guide.md)), on **Solana Mainnet**.
2. The tokens or LP you want to lock in that wallet, plus **0.02 SOL** for the fee, rent, and network fees.
3. A lock name (it gets written to on-chain metadata) and a **future** unlock date and time (shown in your browser's local time).
4. Acceptance that the lock **cannot** be cancelled, shortened, or claimed early before it matures, and that unlocking opens the whole amount **in one go**, not day by day.

## Steps

### A. Create a lock

### 1. Open the create lock page and connect your wallet

Open [https://sol.gtokentool.com/en/locks/createLock](https://sol.gtokentool.com/en/locks/createLock)

In the top right, check that the network is **Solana Mainnet**, then click **Connect**.

<figure><img src="../../.gitbook/assets/en-solliq-lock-create.png" alt="Lock Creation page with no wallet connected"><figcaption><p>Lock Creation: token or LP, lock name, amount and unlock date (fee: 0.02 SOL)</p></figcaption></figure>

### 2. Pick the token or LP

Under **Token or LP**, choose from the list or paste the mint address. Check the available balance before you enter an amount.

### 3. Enter the lock name, the amount, and the unlock date

* **Lock name**: makes it easy to recognize later in Lock management and on-chain records.
* **Amount to lock**: in token units. The **25% / 50% / 75% / 100%** shortcuts work, and it cannot exceed your balance.
* **Unlock date**: pick a date and time in the future; nothing can be claimed before it.

{% hint style="warning" %}
Check the unlock time in your local timezone carefully. A lock cannot be shortened or cancelled; before you proceed, look again at the amount and the asset type (token vs LP).
{% endhint %}

### 4. Sign and deploy

Check the fee line at **Fee: 0.02 SOL**, submit, and pay the service fee, network fee, and rent from your wallet. The tokens/LP move into the lock account. Save the transaction signature.

### B. Lock management (claim at maturity)

### 5. Open Lock management and connect the **same** wallet that created the lock

Open [https://sol.gtokentool.com/en/locks/managementLock](https://sol.gtokentool.com/en/locks/managementLock)

<figure><img src="../../.gitbook/assets/en-solliq-lock-manage.png" alt="Manage Lock page with no wallet connected"><figcaption><p>Manage Lock: your locked positions before connecting (fee: free)</p></figcaption></figure>

Another wallet will not see the same records. Browsing and filtering are **free**; the status is usually locked, claimable, or claimed.

### 6. Find the lock

Search by token or LP address and filter by token lock, LP lock, and status. Check the locked amount and the unlock date; you can only claim once it says claimable. Reaching maturity does not send the assets back to your wallet on its own.

### 7. Claim after maturity

Click claim and confirm in your wallet. The claim transfer costs **0.0001 SOL** plus network fees. The assets go back to the receiving wallet tied to that lock; save the new transaction signature and refresh the list until the status reads claimed.

## Results and notes

* You can lock any SPL / Token-2022 in your wallet, **LP included** (locking LP proves the pool cannot be pulled before maturity).
* Unlocking is a cliff: the whole amount at once, not linear vesting.
* A failed transaction does not charge the creation service fee (subject to the page and the on-chain result).
* If the goal is to give up withdrawal permanently rather than unlock on a schedule, use [burn liquidity](../liquidity-management/burn-liquidity-on-solana.md) instead.

## FAQ

### Q: Can I get the tokens back before maturity?

**A:** No. You also cannot cancel or shorten the lock.

### Q: Does unlocking release the tokens in batches?

**A:** No. The whole amount opens for claiming at once.

### Q: Can I lock LP?

**A:** Yes. LP is locked through the normal SPL flow.

### Q: What does it cost?

**A:** **0.02 SOL** to create, plus rent and network fees; **0.0001 SOL** to claim, plus network fees.

## Connect with GTokenTool

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for the latest updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to modify, change, or cancel this announcement at any time, for any reason, at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee about any virtual asset, product, or promotion on the platform. Virtual asset prices are highly volatile, and trading them carries significant risk. **Invest carefully.**
