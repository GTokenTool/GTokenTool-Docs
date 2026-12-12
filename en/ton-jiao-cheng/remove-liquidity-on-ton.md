---
description: Pull liquidity out of a STON.fi pool and redeem both assets in proportion to your LP.
---

# Remove liquidity on TON

**[Open the tool](https://ton.gtokentool.com/fluidity/remove)** <!-- tool-cta -->

The remove liquidity tool pulls liquidity out of a STON.fi pool: pick an LP position your wallet holds, set the percentage to withdraw, and the pool returns base and quote tokens in proportion to your LP. It works with a single wallet, and you can also import several wallets and withdraw in bulk.

The platform service fee is **2 TON per wallet operation**, with on-chain gas on top.

## Before you start

1. A wallet holding LP, or a private key or mnemonic ready to import.
2. The pool and the LP amount you want to withdraw; LP shows up in the token list or on STON.fi.
3. The platform service fee is 2 TON per wallet operation, with on-chain gas on top.
4. A withdrawal returns both assets according to the pool's state when it executes, so the actual amounts can differ slightly from the preview.

## Steps

### 1. Open the remove liquidity page

Open the page: [https://ton.gtokentool.com/fluidity/remove](https://ton.gtokentool.com/fluidity/remove)

At the top of the page you can choose the operation mode:

* **Wallet operation**: use the connected wallet, one signature per step;
* **Private key operation**: import a private key or mnemonic and sign locally, which suits withdrawing from several wallets.

<figure><img src="../.gitbook/assets/en-ton3-liq-remove-open.png" alt="Remove liquidity"><figcaption><p>The Remove liquidity page with Wallet Operation selected and My liquidity below</p></figcaption></figure>

### 2. Find the LP position and select it

Connect or import a wallet, then click **Refresh**. **My liquidity** lists the pools the address holds, along with the LP balance, LP share and value. Check the pool, then click **Select**.

<figure><img src="../.gitbook/assets/en-ton3-liq-remove-wallet.png" alt="LP positions"><figcaption><p>A wallet imported with Private Key Operation, and My liquidity waiting until that wallet holds LP</p></figcaption></figure>

### 3. Set the withdrawal percentage

Choose **25%, 50%, 75% or 100%**, or enter a custom LP amount. The page shows the expected amounts of base and quote tokens coming back.

<figure><img src="../.gitbook/assets/ton-liq-remove-percent-2026-12.png" alt="Withdrawal percentage"><figcaption><p>Red box: choose 100% or enter a custom percentage</p></figcaption></figure>

### 4. Sign and check

Click **Withdraw from N wallets** and confirm the transaction in your wallet. When it finishes, check the balances of both tokens in your wallet and verify the result in a TON explorer.

<figure><img src="../.gitbook/assets/ton-liq-remove-submit-2026-12.png" alt="Withdraw button"><figcaption><p>Red box: check the details, then click Withdraw from 1 wallet</p></figcaption></figure>

## Results and notes

* After you confirm in your wallet, the LP is burned and the pool returns both assets based on its current reserves and your LP share, which means the withdrawal is done.
* The platform service fee is 2 TON per wallet operation, with on-chain gas on top; several wallets sign separately and are billed separately.
* The actual amounts returned depend on the pool's state when the transaction executes and can differ slightly from the preview, impermanent loss included.
* Withdrawals cannot be undone, so check the pool, LP amount and percentage before signing.

## FAQ

### Q: Does a withdrawal return both tokens?

**A:** Yes. Once the LP is burned, the pool returns base and quote tokens based on its current reserves and your LP share; the actual amounts are whatever executes on-chain.

### Q: Is there extra price risk when withdrawing?

**A:** Yes. The pool ratio moves with trading, and you settle at the ratio at that moment, which can include impermanent loss. The preview is only an estimate.

### Q: How do I withdraw from several wallets?

**A:** Switch to **Private key operation**, import the private keys or mnemonics of the wallets, choose the percentage and sign for each one. Each wallet is billed separately.

### Q: What does a withdrawal cost?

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
