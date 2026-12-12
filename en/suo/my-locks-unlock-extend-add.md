---
description: See the token locks and LP locks a wallet has created, then unlock them, extend them, or add more.
---

# My lock records: unlock, extend and add more

**[Open the tool](https://www.gtokentool.com/en/lockrecords?chainId=56)** <!-- tool-cta -->

Token locks and LP locks both land in "My lock records". It groups every record you have created by wallet, and the locked amount, unlocked amount, unlock time, and status are all read straight from the on-chain contract.

## Before you start

1. An EVM wallet ([MetaMask setup guide](../fu-zhu-xin-xi/install-metamask.md)).
2. Connect the wallet that created the lock, and switch to the matching network.
3. Lock records are tracked per wallet and per chain. A different wallet or a different network shows nothing.

## Steps

### 1. Open the page and connect your wallet

Open [https://www.gtokentool.com/lockrecords?chainId=56](https://www.gtokentool.com/lockrecords?chainId=56), connect the wallet you locked with, and pick the matching network.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>My lock records: token locks and LP locks listed together</p></figcaption></figure>

The list shows token locks and LP locks side by side, with the record number, type, token or LP address, lock name, locked amount, unlocked amount, unlock time, and status.

If the list is empty, first check that you connected the wallet that created the lock and that the network in the top right matches.

### 2. Search the records

Type the full token address or LP address in the search box and click `Search` to narrow the list to one token or LP. Click `Show all` to bring the full list back.

### 3. Unlock

Once the unlock time arrives, the record becomes unlockable. Click `Unlock` on that row and confirm the transaction in your wallet; the locked tokens or LP go back to the connected wallet.

Before the unlock time there is no unlock button, and the contract doesn't allow unlocking early.

### 4. Extend the lock

<figure><img src="../.gitbook/assets/en-lock-records-extend.png" alt=""><figcaption><p>Click <strong>Extend the lock</strong>, then enter a later unlock time</p></figcaption></figure>


On the right of the record, click `Extend the lock` and pick a time later than the current unlock time. The locked amount stays the same; only the unlock time moves.

### 5. Add more to the lock

On the right of the record, click `Add more tokens` and enter the new total locked amount. The extra tokens need an approval first, then the lock is topped up. The unlock time stays the same; only the locked amount goes up.

The contract only allows increasing the locked amount. Entering less than the current amount is rejected.

## Results and notes

* After a token lock is unlocked, the tokens return to your wallet and can be transferred or traded as usual.
* After an LP lock is unlocked, you get LP tokens back. Removing liquidity still happens on the DEX itself.
* Extending and topping up only ever go up. You can't unlock early or reduce the locked amount.
* Every step costs gas. Record status and amounts are read live from the on-chain contract.

## FAQ

### Q: Why doesn't my locked token show up in the list?

**A:** Check that you connected the wallet that created the lock and that the network is correct. Lock records are tracked per wallet and per chain, so a different wallet or network shows nothing.

### Q: Can I unlock early?

**A:** No. The unlock time is written into the lock contract, and the tokens can't be withdrawn before it.

### Q: Can I sell right after unlocking?

**A:** After a token lock is unlocked, the tokens return to your wallet and can be transferred or traded as usual. After an LP lock is unlocked, you get LP tokens back, and removing liquidity still happens on the DEX itself.

### Q: Can I reduce the locked amount?

**A:** No. The lock contract only supports topping up, never reducing, and extension can only move the unlock time later.

### Q: How do I prove to my community that the liquidity is locked?

**A:** Share the lock contract address or the transaction hash. The unlock time and locked amount can be verified publicly in a block explorer.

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
