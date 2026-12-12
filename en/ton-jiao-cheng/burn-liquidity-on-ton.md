---
description: Send LP tokens to the black hole address and permanently destroy that liquidity.
---

# Burn liquidity on TON

**[Open the tool](https://ton.gtokentool.com/fluidity/burn)** <!-- tool-cta -->

The burn liquidity tool sends STON.fi LP tokens from your wallet to the black hole address, taking them out of circulation for good. Once burned, nobody can redeem that LP and the matching liquidity stays locked in the pool permanently. The operation is **irreversible**.

The platform service fee is **2 TON per wallet operation**, with on-chain gas on top. You can connect a wallet, or import a private key or mnemonic and sign locally.

## Before you start

1. A wallet holding LP, or a private key or mnemonic ready to import.
2. Confirmation that you will never need to redeem this LP; it cannot be recovered after the burn.
3. The platform service fee is 2 TON per wallet operation, with on-chain gas on top.
4. Try a small amount of LP first to make sure the operation and the page behave as expected.

## Steps

### 1. Open the burn liquidity page

Open the page: [https://ton.gtokentool.com/fluidity/burn](https://ton.gtokentool.com/fluidity/burn)

At the top of the page you can choose the operation mode:

* **Wallet operation**: use the connected wallet, one signature per step;
* **Private key operation**: import a private key or mnemonic and sign locally.

<figure><img src="../.gitbook/assets/en-ton3-liq-burn-open.png" alt="Burn liquidity"><figcaption><p>The Burn LP page with Wallet Operation selected and My liquidity below</p></figcaption></figure>

### 2. Find the LP position and select it

Connect or import a wallet, then click **Refresh**. **My liquidity** lists the pools the address holds, along with the LP balance and share. Check the pool, then click **Select**.

<figure><img src="../.gitbook/assets/en-ton3-liq-burn-wallet.png" alt="LP positions"><figcaption><p>A wallet imported with Private Key Operation, and My liquidity empty until that wallet holds LP</p></figcaption></figure>

### 3. Enter the burn amount and confirm it is irreversible

Choose 25%, 50%, 75% or 100%, or enter a custom LP amount. The page shows the LP being burned, the value being locked permanently, and a warning that the burn sends the LP to the black hole address with no way back.

<figure><img src="../.gitbook/assets/ton-liq-burn-percent-2026-12.png" alt="Burn amount"><figcaption><p>Red box: choose 100% or enter an amount; the irreversibility warning sits below</p></figcaption></figure>

### 4. Sign the burn

Having checked the pool, the LP amount and the impermanent loss warning, click **Burn LP from N wallets** and confirm the transaction in your wallet. Verify it in a TON explorer afterwards; the LP balance goes down.

<figure><img src="../.gitbook/assets/ton-liq-burn-submit-2026-12.png" alt="Burn button"><figcaption><p>Red box: check the details, then click Burn LP from 1 wallet</p></figcaption></figure>

## Results and notes

* After the transaction succeeds, the LP tokens sit at the black hole address and that liquidity stays in the pool permanently, with no way to redeem it.
* The platform service fee is 2 TON per wallet operation, with on-chain gas on top; several wallets sign separately and are billed separately.
* Burning does not burn the tokens in the pool, only the LP receipts for them. The pool's assets stay where they are, but control of that share is given up for good.
* Burning cannot be undone, so check the pool, the LP amount and the effect on the project before signing.

## FAQ

### Q: Does burning LP burn the tokens in the pool?

**A:** No. The tokens stay in the pool, but the LP receipts for that share are destroyed permanently, so that liquidity can never be redeemed again.

### Q: Can a burn be reversed?

**A:** No. The LP goes to the black hole address and nobody can retrieve it; the operation is irreversible.

### Q: What is the difference between burning and removing liquidity?

**A:** Removing liquidity burns the LP and redeems both assets. Burning liquidity only destroys the LP, locking that liquidity in the pool permanently.

### Q: What does a burn cost?

**A:** A 2 TON platform service fee per wallet operation, with on-chain gas on top, at whatever your wallet confirmation screen shows.

## Connect with GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram group**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow us for updates](https://x.com/gtokentool)
* **Docs**: [Read the GitBook docs](https://docs.gtokentool.com/)
* **Source code**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

> **Risk warning and disclaimer**
>
> GTokenTool reserves the right to change, suspend or cancel this announcement at any time and for any reason at its sole discretion, without prior notice.
>
> The information above is for reference only. GTokenTool makes no recommendation or guarantee regarding any virtual asset, product or promotion on this platform. Virtual asset prices are highly volatile and trading them carries substantial risk. **Invest with caution.**
